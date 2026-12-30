# ADR-007: API REST para o app, com a versão na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira
- **Relações:**
  - depends on [ADR-002](ADR-002-monolito-laravel-com-blade.md)

## Contexto e problema

O app do paciente precisava ver horários livres, marcar, listar e cancelar agendamentos. O sistema só tinha telas em Blade. Além disso, não dá para forçar a atualização de um app de loja: alguns pacientes ficariam meses com a versão antiga, e o contrato não poderia quebrar.

## Opções consideradas

- **REST com a versão na URL, `/api/v1`** (escolhida).
- **Versão no header.** O Marcos perguntou se não seria mais "correto". Descartada porque na URL é mais fácil de enxergar no log e de rotear, e no app basta mudar a URL base.
- **GraphQL.** Aparece como plano no `docs/ARQUITETURA.md` de 2019 ("consumindo uma API GraphQL"). Não aparece na conversa de 2021.

**Needs Input:** por que o plano do GraphQL foi abandonado? O REST já chega como proposta em 2021, sem comentário sobre o plano anterior.

## Decisão

Criar a API REST dentro do mesmo monólito, em `routes/api.php`, sob o prefixo `/api/v1`. Se o contrato mudar muito, nasce uma `/api/v2` e a v1 continua no ar até os usuários atualizarem.

## Consequências

### Positivas

- O contrato se manteve: em agosto de 2023, o app 3.0 continuava na `/api/v1`, sem precisar de v2.

### Negativas

- Uma mudança grande obriga a manter duas versões no ar ao mesmo tempo, custo aceito na própria proposta.

## Evidências

- Commits: `e75f608` (prefixo `v1` e login), `c1f87bc` (horários), `5d1b376` (agendamentos), `b267361` (cancelamento).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2023-08-01), `docs/ARQUITETURA.md` (próximos passos).
