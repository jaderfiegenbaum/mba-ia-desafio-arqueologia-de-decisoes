# ADR-003: Um schema do PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima, Juliana Prado, Helena Duarte
- **Relações:**
  - superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guardaria dados de saúde, que a LGPD trata como sensíveis. O advogado da empresa recomendou isolar os dados de cada clínica "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

- **Um schema por clínica no mesmo banco** (escolhida).
- **Banco único com coluna `clinica_id` em cada tabela.** Descartada pelo risco de vazamento: bastaria uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Cada clínica ganha um schema `clinica_<slug>` com as mesmas tabelas. O schema `public` fica com o que é comum. A aplicação identifica a clínica pelo usuário logado e troca o `search_path` a cada requisição.

### Diferença entre as fontes

O `docs/ARQUITETURA.md` diz que o isolamento por schema "foi a orientação do advogado". Pela ata, ele recomendou isolamento forte, e a escolha de usar schemas foi da reunião. Esta ADR segue a ata, escrita no dia da decisão e que registra também a alternativa descartada. As duas fontes concordam no motivo: LGPD e risco de vazamento.

## Consequências

### Positivas

- Uma consulta esquecida não enxerga outra clínica.

### Negativas

- Foi preciso criar ferramentas próprias: `tenants:migrate`, para rodar as migrations em todos os schemas, e `tenants:criar`, para clínicas novas.
- O tempo de migration cresce com o número de clínicas. Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas.
- Durante o deploy, clínicas migradas e não migradas convivem com o mesmo código. Nesse incidente, as que ainda não tinham a coluna nova receberam erro 500.

O incidente levou à revisão do modelo e à substituição por um schema único.

## Evidências

- Commits: `3b304c1` (primeiro passo), `7a4da6a` (migrations separadas e troca do `search_path`), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `827b1b7` (remoção em 2022-06-28).
- Arquivos, já removidos do HEAD: `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`.
