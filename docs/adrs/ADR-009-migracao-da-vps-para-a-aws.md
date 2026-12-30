# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (quem anunciou). **Needs Input:** quem mais participou?
- **Relações:**
  - relates to [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)
  - relates to [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

Até 2021, a produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor. Em 2021-06-07, o Rafael avisou no Slack que a migração para a AWS tinha terminado na sexta anterior.

**Needs Input:** por que sair da VPS? O registro chega depois do fato. Há sinais de aperto na VPS em 2020 (disco em 85%, Postgres carregado à tarde), mas nenhuma fonte liga esses sinais à mudança. Por isso eles não entram aqui como motivo.

**Needs Input:** quando foi decidido? A data desta ADR é a do primeiro registro explícito. A migração terminou em 2021-06-04, então a decisão é anterior, sem data conhecida. O commit `69b2887`, de 2021-05-11, já ajusta a aplicação para rodar atrás de um load balancer. Ele não cita a AWS; que seja preparação para a mudança é inferência.

## Opções consideradas

- AWS com serviços gerenciados (escolhida).
- **Needs Input:** outros provedores, ou uma VPS maior, foram considerados? Nada nas fontes.

## Decisão

Mover a produção para a AWS: PostgreSQL no RDS, Redis no ElastiCache, e a aplicação e o worker rodando lá. A VPS seria desligada no dia 30.

## Consequências

### Positivas

- Foi possível colocar uma segunda instância da aplicação atrás de um balanceador, em agosto de 2021.
- O disco do banco ficou criptografado em repouso, como cita o e-mail da DPO de 2022.

### Negativas

- Com duas instâncias, o que dependia do disco local parou de funcionar: anexos davam 404 e usuários perdiam a sessão. As correções estão na [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) e na [ADR-011](ADR-011-sessoes-no-redis.md).
- O script de deploy e o crontab da VPS deixaram de servir e foram removidos.

### Pontos em aberto

- **Needs Input:** como o agendador roda em produção desde a saída da VPS? O commit `d93c79b`, uma semana depois da remoção do crontab, cria um contêiner próprio no compose de desenvolvimento, mas nenhuma fonte descreve a produção.

## Evidências

- Commits: `69b2887` (load balancer), `cad4e26` (2021-06-08, remove o deploy da VPS), `d93c79b` (agendador em contêiner próprio), `3f8c39d` (health check).
- Arquivos: `docker-compose.yml`, `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` (removido), `scripts/crontab` (removido).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2020-05-06, 2021-06-07 e 2021-08-10), `contexto/emails/2022-05-03-dpo-criptografia.md`, `docs/ARQUITETURA.md` (infraestrutura antiga).
