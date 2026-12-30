# ADR-011: Sessões no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca
- **Relações:**
  - depends on [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)

## Contexto e problema

A sessão do painel ficava em arquivo, em `storage/framework/sessions`. Com duas instâncias atrás do balanceador, o usuário que trocava de máquina perdia a sessão: "gente sendo deslogada do nada".

## Opções consideradas

- **Voltar para uma instância só.** Feito como paliativo no mesmo dia.
- **Sessão no Redis** (escolhida).

**Needs Input:** outras saídas, como sessão no banco ou afinidade de sessão no balanceador, foram avaliadas? Não aparecem na conversa.

## Decisão

Usar `SESSION_DRIVER=redis`, aproveitando o Redis que já existia para a fila e que, em produção, estava no ElastiCache.

## Consequências

### Positivas

- A mudança foi só de configuração, sobre uma conexão que já existia.
- As duas instâncias voltaram ao balanceador em 2021-08-18.

### Negativas

- O mesmo Redis passou a atender fila e sessões, como descreve o postmortem de 2022. O commit também mudou o cache padrão de arquivo para Redis, o que não foi comentado no Slack.

## Evidências

- Commit: `4e96d46` (2021-08-17, sessão e cache no Redis).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-18), `docs/postmortems/2022-04-12-deploy-travado.md` (contexto da infraestrutura).
