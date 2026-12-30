# ADR-015: WhatsApp como canal principal, com SMS de fallback

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira
- **Relações:**
  - amends [ADR-006](ADR-006-lembretes-por-sms-com-twilio.md)
  - depends on [ADR-005](ADR-005-interface-de-canal-para-lembretes.md)

## Contexto e problema

As clínicas pediam WhatsApp desde 2020. O SMS funcionava, mas era caro por mensagem e o paciente lia muito menos que o WhatsApp. Num piloto com 40 clínicas, em julho e agosto de 2023, as faltas caíram de 18% para 11%.

## Opções consideradas

- **Ficar só no SMS.** Descartada: "o SMS é o 18% do piloto", além do custo por mensagem.
- **WhatsApp por um BSP (intermediário autorizado).** O time olhou dois e descartou: cobram por cima do que a Meta já cobra e seriam mais um intermediário guardando dado de paciente.
- **WhatsApp direto pela Cloud API da Meta** (escolhida).

## Decisão

O WhatsApp vira o canal principal em todas as clínicas, direto pela Cloud API da Meta, com um template aprovado. Só recebe quem tem `aceita_whatsapp` marcado no cadastro. Sem o aceite, ou se o envio falhar, o lembrete sai por SMS.

Isso muda o papel do SMS definido na [ADR-006](ADR-006-lembretes-por-sms-com-twilio.md), de canal único para fallback, sem aposentar a integração com o Twilio.

## Consequências

### Positivas

- As faltas caíram de 18% para 11% nas clínicas do piloto.
- A integração ficou simples: uma chamada HTTP por lembrete, sem mexer quase nada no job.

### Negativas

- O envio pelo WhatsApp depende do aceite do paciente e de um template aprovado pela Meta.
- São dois provedores externos em uso: Meta e Twilio.

### Pontos em aberto

- **Needs Input:** como o piloto de julho e agosto rodou? O primeiro commit do canal de WhatsApp é de 2023-09-05, depois do piloto.
- **Needs Input:** quais BSPs foram avaliados e quanto custavam? As fontes não dizem.

## Evidências

- Commits: `174d1ba` (2023-09-05, canal), `e1dc55f` (aceite do paciente), `16d93d2` (2023-09-12, canal principal com fallback), `0e38e8f` (testes).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
