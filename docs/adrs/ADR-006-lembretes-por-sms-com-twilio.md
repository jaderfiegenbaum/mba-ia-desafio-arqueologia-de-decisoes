# ADR-006: Lembretes por SMS com o Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte
- **Relações:**
  - amended by [ADR-015](ADR-015-whatsapp-como-canal-principal.md)
  - depends on [ADR-005](ADR-005-interface-de-canal-para-lembretes.md)

## Contexto e problema

Os lembretes saíam só por e-mail. A Helena conversou com seis clínicas e ouviu de todas que o paciente não lê e-mail. A Odonto Vila Mariana mediu as faltas: 22% em fevereiro de 2020.

## Opções consideradas

- **Continuar só com e-mail, mudando texto e horário.** Descartada: o paciente não abre o e-mail, então o horário não é o problema.
- **WhatsApp.** Muitas clínicas pediam, mas a Juliana avaliou que o WhatsApp oficial era "bem burocrático" naquele momento e que o SMS dava para fazer rápido.
- **SMS com um provedor externo, o Twilio** (escolhida).

**Needs Input:** outros provedores de SMS foram comparados? O Rafael só conta que olhou o Twilio, "API simples e tem número brasileiro". A planilha de custos citada na conversa não está no material exportado.

## Decisão

Enviar os lembretes por SMS pelo Twilio, com um canal único para todas as clínicas.

Desde 2023, o SMS deixou de ser o canal principal e virou o fallback do WhatsApp ([ADR-015](ADR-015-whatsapp-como-canal-principal.md)). A integração com o Twilio continua em uso.

## Consequências

### Positivas

- A integração foi rápida: decidida em 2020-03-10, estava em produção nas três clínicas parceiras em 2020-03-16.

### Negativas

- O SMS é caro por mensagem e lido muito menos que o WhatsApp, segundo o Rafael em 2023.
- O envio depende de um serviço externo. Em março de 2024, uma instabilidade no Twilio contribuiu para jobs presos e lembretes repetidos.

## Evidências

- Commits: `8aad430` (2020-03-12, canal de SMS), `ecca671` (SMS como canal padrão), `16d93d2` (passa a fallback).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16 e 2024-03-12), `contexto/slack/geral.md` (2023-09-12).
