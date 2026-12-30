# ADR-004: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado

## Contexto e problema

O comando `lembretes:enviar` rodava pelo cron a cada 10 minutos e enviava os e-mails de forma síncrona. Com três clínicas, levava 20 segundos. Em 2020-02-10, levou 14 minutos: a execução seguinte começou antes de a anterior terminar e as duas pegaram os mesmos agendamentos. A Clínica Movimento reclamou de pacientes recebendo o lembrete duas ou três vezes.

## Opções consideradas

- **Só `withoutOverlapping` no agendamento.** Resolve a duplicação, mas não o tempo: a execução seguinte é pulada e os lembretes atrasam. Entrou como complemento.
- **Fila no banco (driver `database`).** Era a mais fácil, por não exigir serviço novo. Descartada porque o worker faria polling e lock na tabela `jobs` o tempo todo, pesando num Postgres já apertado, e porque não estava claro em qual schema a tabela ficaria.
- **Amazon SQS.** Descartada porque a empresa não estava na AWS e não valia abrir conta só para isso. "Se um dia a gente for pra lá a gente revê."
- **Redis com worker em contêiner próprio** (escolhida).

## Decisão

Usar o Redis como fila e um worker dedicado. O comando passa a ser `lembretes:enfileirar`: só seleciona os agendamentos e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default` porque outras coisas viriam a usá-la. Uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes.

## Consequências

### Positivas

- O comando passou a rodar em 3 segundos, e não houve nova reclamação de duplicidade no dia seguinte à entrada no ar.
- No incidente de abril de 2022, os jobs ficaram guardados no Redis e puderam ser reprocessados.

### Negativas

- O sistema ganhou mais dois processos para operar: o Redis e o worker.
- O limite de tempo do job e o do worker precisam ser coerentes. Em março de 2024, o worker encerrava em 60 segundos jobs configurados para 120, o que gerou jobs presos e lembretes repetidos. Os valores foram corrigidos em `83763e2`.

### Pontos em aberto

- **Needs Input:** a empresa foi para a AWS em 2021 ([ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)) e a fila continuou no Redis. Falta saber se a troca pelo SQS chegou a ser reavaliada, como previsto na conversa.

## Evidências

- Commits: `e4cf1d5` (2020-02-12, Redis e worker no compose), `2fb26b9` (job), `d79772d` (novo comando e `withoutOverlapping`), `8142e75` (trava contra duplicidade), `83763e2` (ajuste de tempo e tentativas).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`.
