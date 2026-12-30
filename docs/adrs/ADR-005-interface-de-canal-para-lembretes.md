# ADR-005: Interface de canal para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima
- **Relações:**
  - relates to [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

O job de lembrete enviava e-mail diretamente. O time decidiu adotar o SMS ([ADR-006](ADR-006-lembretes-por-sms-com-twilio.md)), e a Helena avisou que o WhatsApp viria um dia: "deixa preparado".

## Opções consideradas

- **O job chamar o Twilio diretamente.** Descartada pelo Rafael na conversa, por causa do WhatsApp que viria depois.
- **Uma interface `CanalLembrete`, com uma implementação por canal** (escolhida).

Para a escolha do canal, a Juliana perguntou se cada clínica configuraria o seu. Ficou "por enquanto simples": um canal para todos, definido no `.env`.

## Decisão

O job depende da interface `CanalLembrete`, com o método `enviar($paciente, $mensagem)` e, no código, também `nome()`. O e-mail vira uma implementação dela, o SMS outra, e um canal novo é "só mais uma".

## Consequências

### Positivas

- O WhatsApp entrou em 2023 como mais uma implementação: "quase não mexemos no job". Nas palavras da Juliana, "a interface de 2020 se pagou".

### Negativas

- O canal é igual para todas as clínicas, sem configuração por clínica. Isso foi aceito como simplificação e continua assim no HEAD, onde a ordem dos canais está fixa em `config/lembretes.php`.
- A interface precisou crescer em 2023: ganhou o método `aceita()` para permitir a cadeia com fallback ([ADR-015](ADR-015-whatsapp-como-canal-principal.md)).

## Evidências

- Commits: `850b301` (2020-03-10, interface e canal de e-mail), `16d93d2` (método `aceita()` e cadeia de canais).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/FabricaDeCanais.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12).
