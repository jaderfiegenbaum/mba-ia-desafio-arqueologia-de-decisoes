# Arqueologia de decisões da Horalis

Este repositório reconstrói as decisões de arquitetura da Horalis, um SaaS de agendamento para clínicas no ar desde 2019, e descreve o sistema como ele está hoje. A base foi o código, o histórico do git e os rastros em `contexto/` e `docs/`.

A regra do trabalho foi não inventar: o que as fontes não respondem está marcado como **Needs Input**.

[Enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md)

## Onde está cada parte

Ordem sugerida de leitura:

1. [docs/adrs/README.md](docs/adrs/README.md): linha do tempo, relações entre as decisões e o que ficou de fora.
2. [ADR-003](docs/adrs/ADR-003-um-schema-por-clinica.md), [ADR-012](docs/adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md) e [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md): a principal mudança da história do sistema, inclusive com fontes que discordam sobre o motivo.
3. As demais ADRs, em [docs/adrs/](docs/adrs/).
4. [docs/HLD.md](docs/HLD.md): o sistema de hoje e seus riscos.
5. [docs/c4/](docs/c4/): diagramas de [contexto](docs/c4/horalis-c1.puml), [containers](docs/c4/horalis-c2.puml) e [componentes](docs/c4/horalis-c3.puml).

## Ferramentas

| Ferramenta | Papel |
|---|---|
| Claude Code, na extensão do VS Code, com o modelo Claude Opus 5.6 | Leu as fontes, propôs as decisões, escreveu os documentos e aplicou as correções |
| Um segundo agente do Claude Code | Conferiu os textos prontos contra as fontes, sem ter visto o raciocínio de quem escreveu |
| Script em Python, escrito pelo Claude Code | Conferiu hashes, caminhos, datas, links, numeração e relações. Não faz parte da entrega |
| PlantUML 1.2026.10 | Compilou os diagramas C4 |
| Docker Compose | Subiu uma cópia da aplicação para confirmar o que o código dizia |

Os plugins do curso não foram usados.


## Como o trabalho foi organizado

1. **Títulos dos commits e `contexto/LEIA-ME.md`**, para ter uma primeira noção da história.
2. **Rastros por inteiro:** documento de 2019, atas, e-mail, Slack e postmortem. É deles que saem os motivos.
3. **Código no HEAD:** rotas, controllers, models, jobs, configuração e migrations.
4. **Diffs dos commits importantes**, para confirmar datas e o que mudou em cada um.
5. **Aplicação rodando em uma cópia isolada:** os 60 testes passaram, e o banco tinha só o schema `public`.
6. **Escrita**, nesta ordem: ADRs, índice, HLD, C4.
7. **Conferência** por script e pelo segundo agente, seguida das correções.
8. **Este README.**

Para escolher o que virava ADR, o critério foi a regra dos 3 Es. Para o motivo de cada decisão, a fonte escrita na época valeu mais do que a lembrança posterior.

## Prompts usados

Prompt da conferência a partir dos critérios do enunciado (trecho):

```text
Para cada afirmação de fato (data, número, citação entre aspas, nome, motivo,
alternativa, consequência, comportamento do código), abra a fonte e confirme.
Desconfie principalmente de:
1. motivo ou alternativa que soa razoável, mas não está em nenhuma fonte;
2. citação entre aspas que não bate palavra por palavra;
3. fato atribuído ao commit, à pessoa ou à data errada;
4. algo no HLD ou no C4 que já não existe no HEAD, ou algo do HEAD que ficou de fora;
5. relação entre ADRs que as fontes não sustentam, ou que está faltando;
6. pergunta marcada como Needs Input que as fontes respondem, e lacuna que deveria
   estar marcada e não está;
7. opinião ou risco novo dentro de uma ADR (deveria estar no HLD).
```

Prompt para questionar as escolhas mais discutíveis:

```text
Questione estas escolhas de docs/adrs/ usando só o código, o histórico do git,
contexto/, docs/ARQUITETURA.md e docs/postmortems/:
1. O evento de status (ADR-014) merece ser ADR, se nenhuma fonte explica o motivo?
2. O WhatsApp (ADR-015) emenda ou substitui a decisão do SMS (ADR-006)?
3. A interface de canal (ADR-005) e o SMS (ADR-006) são duas decisões ou uma?
4. A data da ida para a AWS (ADR-009) deve ser a do anúncio ou a do primeiro commit?
5. O Sentry e o agendador em contêiner próprio devem continuar entre os descartados?

Para cada uma, defenda primeiro a posição contrária à que está escrita, com a
evidência mais forte que encontrar (hash ou arquivo e data). Depois diga qual
posição as fontes sustentam melhor e o que mudaria no texto. Se as fontes não
resolverem, diga isso em vez de escolher.
```

As cinco escolhas foram mantidas, mas o resultado corrigiu justificativas no índice, na ADR-009 e na ADR-014. A principal correção é o erro 5, abaixo.

## Erros da IA encontrados no caminho

### 1. A primeira lista de decisões estava incompleta

- **O erro:** só com os títulos dos commits, a IA listou sete temas prováveis para ADR. Ficaram de fora o PostgreSQL, o monólito em Laravel, a migração para a AWS e o evento de mudança de status.
- **O que denunciou:** a ata de 2019-04-02, a mensagem do Slack de 2021-06-07 e o diff do commit `8aad4ed`.
- **A correção:** a lista foi refeita depois da leitura completa das fontes. As quatro viraram as ADRs 001, 002, 009 e 014. Em três delas, o motivo não está em lugar nenhum e ficou como Needs Input.

### 2. Citações alteradas

- **O erro:** a ADR-006 trazia, entre aspas, que o WhatsApp era "bem burocrática" e que o Twilio tinha "API simples e número brasileiro". A primeira frase ainda era atribuída ao time todo.
- **O que denunciou:** `contexto/slack/arquitetura.md`, 2020-03-10. A Juliana escreveu "bem burocrático", e o Rafael, "API simples e tem número brasileiro".
- **A correção:** as duas foram copiadas como estão na fonte, e a primeira passou a ser atribuída à Juliana.

### 3. Uma regra que o código não segue

- **O erro:** o HLD dizia que painel e app seguiam as mesmas regras de agendamento. Soava natural, porque os dois usam a classe `Disponibilidade`.
- **O que denunciou:** a comparação dos dois `AgendamentoController`. A API recusa horário fora da agenda do profissional ou no passado; o painel aceita.
- **A correção:** a frase saiu do objetivo técnico, e a diferença entrou nos riscos do HLD.

### 4. Causa afirmada além da fonte

- **O erro:** a ADR-013 afirmava que a conta de infraestrutura caiu por causa do schema único.
- **O que denunciou:** no Slack de 2023-10-17, o Thiago só diz que a conta "caiu bastante depois disso". A relação de causa era uma previsão da ata.
- **A correção:** o texto agora separa o que foi observado do que estava previsto.

### 5. Ligação sem fonte

- **O erro:** o índice e a ADR-009 tratavam o agendador em contêiner próprio como parte da ida para a AWS.
- **O que denunciou:** o commit `d93c79b` só altera o `docker-compose.yml`, que é o ambiente de desenvolvimento, e não explica o motivo. Nenhum rastro descreve o agendador em produção.
- **A correção:** a frase saiu das consequências da ADR-009, e a dúvida virou Needs Input.
