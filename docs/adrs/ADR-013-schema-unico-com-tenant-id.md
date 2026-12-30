# ADR-013: Schema único com `tenant_id` e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-um-schema-por-clinica.md)
  - depends on [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md)
  - relates to [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md)

## Contexto e problema

Em 2022-04-12, um deploy com uma coluna nova levou cerca de 5h30 para migrar 380 schemas, um a um. O código novo já estava no ar, e as clínicas ainda não migradas receberam erro 500. A reunião de maio cumpriu a ação do postmortem de reavaliar o modelo, que tinha dois problemas:

1. o tempo de migration cresce com o número de clínicas, com previsão de passar de 600 até o fim de 2023;
2. durante o deploy, parte das clínicas fica no schema novo e parte no antigo.

## Opções consideradas

- **Manter um schema por clínica, com migrations em paralelo.** Descartada: o protótipo baixava para perto de 50 minutos, mas o tempo continuaria crescendo e o estado misto continuaria existindo.
- **Um banco por clínica.** Descartada: seriam 380 bancos para migrar, com custo e conexões mais difíceis de gerir.
- **Schema único com Row Level Security do Postgres.** Descartada por dois motivos: com o pool de conexões, uma requisição poderia herdar a clínica da anterior, e ninguém do time dominava o recurso. O Rafael registrou que a ideia pode ser revisitada.
- **Schema único com `tenant_id` e escopo global na aplicação** (escolhida).

## Decisão

As tabelas das clínicas ficam no schema `public` com a coluna `tenant_id`. A trait `BelongsToTenant` filtra as consultas pela clínica atual e preenche a coluna na criação. O middleware `IdentificarTenant` descobre a clínica pelo usuário logado ou pelo dono do token. O `tenants:migrate` deixa de existir.

A unificação só começaria depois da criptografia da [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md). A migração em produção foi concluída na janela de sábado, 2022-06-25, com as contagens batendo em todas as tabelas.

### Divergência sobre o motivo

- **Ata de 2022-05-20 e postmortem:** o motivo é o deploy. A ata diz que uma instância menor de RDS seria um "efeito colateral bem-vindo" e que "**não foi motivo da escolha**".
- **Slack #geral, 2023-10-17:** a Helena escreve que "a unificação do banco foi pra economizar no RDS", e o Thiago responde que "a conta caiu bastante depois disso".

Esta ADR adota a ata. Ela foi escrita no dia da decisão, por quem participou, e trata justamente dessa confusão. A mensagem é de 17 meses depois, de quem não estava na reunião, para preparar um slide. A resposta do Thiago confirma que a conta caiu, não que esse tenha sido o motivo.

## Consequências

### Positivas

- A migration roda uma vez só, qualquer que seja o número de clínicas, e o deploy deixa de ter estado misto.
- A conta de infraestrutura "caiu bastante depois disso", segundo o Thiago em 2023. A ata previa essa queda como efeito colateral.

### Negativas

- A separação física deixa de existir. Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. As mitigações combinadas foram testes de isolamento e revisão obrigatória desses usos.
- Os tokens do app não foram copiados para o schema único, e os pacientes precisariam entrar de novo, como avisava o próprio comando de cópia (`f60eb60`).
- A reescrita do comando de lembretes trouxe um erro de fuso: os lembretes saíam 3 horas adiantados, o que só foi notado e corrigido em 2022-11-08.

### Diferença entre o combinado e o código

A ata previa que os jobs carregassem o `tenant_id` no payload. No código, o `EnviarLembreteAgendamento` recebe só o id do agendamento. **Needs Input:** falta saber por que isso mudou.

## Evidências

- Commits: `396964c` (escopo global), `e75b0d0` (middleware), `08fab1a` (tabelas com `tenant_id`), `f60eb60` (cópia dos dados), `f61f605` (testes de isolamento), `827b1b7` (2022-06-28, remove o schema por clínica), `81c9949` (correção do fuso).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/arquitetura.md` (2022-06-27), `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
