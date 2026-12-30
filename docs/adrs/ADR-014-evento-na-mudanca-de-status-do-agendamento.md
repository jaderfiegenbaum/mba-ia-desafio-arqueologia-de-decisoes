# ADR-014: Evento interno na mudança de status do agendamento

- **Status:** Accepted
- **Data:** 2022-10-04
- **Decisores:** Marcos Teixeira (autor do commit). **Needs Input:** houve discussão com o time?

## Contexto e problema

Antes de outubro de 2022, os controllers do painel e da API gravavam o novo status direto no agendamento. O commit `8aad4ed` passou a disparar um evento a cada mudança, e dois dias depois entrou o primeiro listener, que grava a mudança no log.

**Needs Input:** qual problema motivou a mudança? Não há mensagem, ata nem descrição de commit que explique. O histórico mostra o que foi feito, não o motivo.

## Opções consideradas

- Evento do Laravel com listeners (escolhida).
- **Needs Input:** alguma alternativa foi avaliada? Nada nas fontes.

## Decisão

A mudança de status passa pelo método `alterarStatus()` do model `Agendamento`, que salva e dispara o evento `AgendamentoStatusAlterado` com o status anterior. As reações ficam em listeners registrados no `EventServiceProvider`.

## Consequências

Observadas no código e no histórico, já que nenhum rastro comenta o resultado.

### Positivas

- O painel e a API usam o mesmo caminho para mudar o status.
- Em 2023, a marcação da lista de espera entrou como mais um listener, sem alterar os controllers. Ele grava `avisado_em` e escreve no log.
- Em 2024, o reagendamento pelo app reutilizou o `alterarStatus()` (`09c6423`).

### Negativas

- Os listeners não usam a fila: rodam dentro da própria requisição que mudou o status.

## Evidências

- Commits: `8aad4ed` (2022-10-04, evento), `9c5c3ab` (listener de log), `3f24942` (listener da lista de espera).
- Arquivos: `app/Events/AgendamentoStatusAlterado.php`, `app/Models/Agendamento.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`, `app/Providers/EventServiceProvider.php`.
- Rastros: nenhum encontrado.
