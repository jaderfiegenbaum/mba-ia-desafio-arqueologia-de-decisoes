# Decisões arquiteturais da Horalis

Esta pasta reúne as decisões que moldaram a Horalis entre 2019 e 2025. Elas foram reconstruídas depois do fato, a partir do código, do histórico do git e dos rastros em `contexto/` e `docs/`.

**Como ler:**

- **Accepted** é o que vale hoje. **Superseded** é história e não deve guiar mudanças novas.
- **Needs Input** marca o que as fontes não respondem. Não é para completar com suposição: é para perguntar a quem viveu.
- Para ver o sistema atual, comece pelo [HLD](../HLD.md).

## Linha do tempo

| Nº | Decisão | Status | Data |
|---|---|---|---|
| 001 | [PostgreSQL como banco de dados](ADR-001-postgresql-como-banco-de-dados.md) | Accepted | 2019-04-01 |
| 002 | [Monólito em Laravel com telas em Blade](ADR-002-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 003 | [Um schema do PostgreSQL por clínica](ADR-003-um-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 004 | [Fila no Redis com worker dedicado para os lembretes](ADR-004-fila-no-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 |
| 005 | [Interface de canal para o envio de lembretes](ADR-005-interface-de-canal-para-lembretes.md) | Accepted | 2020-03-10 |
| 006 | [Lembretes por SMS com o Twilio](ADR-006-lembretes-por-sms-com-twilio.md) | Accepted | 2020-03-10 |
| 007 | [API REST para o app, com a versão na URL](ADR-007-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 |
| 008 | [Autenticação da API com Laravel Sanctum](ADR-008-autenticacao-da-api-com-sanctum.md) | Accepted | 2021-02-17 |
| 009 | [Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 |
| 010 | [Anexos no S3 com URL temporária](ADR-010-anexos-no-s3-com-url-temporaria.md) | Accepted | 2021-08-10 |
| 011 | [Sessões no Redis](ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 012 | [Criptografia de CPF e notas clínicas na aplicação](ADR-012-criptografia-de-cpf-e-notas-clinicas.md) | Accepted | 2022-05-04 |
| 013 | [Schema único com `tenant_id` e escopo global](ADR-013-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 |
| 014 | [Evento interno na mudança de status do agendamento](ADR-014-evento-na-mudanca-de-status-do-agendamento.md) | Accepted | 2022-10-04 |
| 015 | [WhatsApp como canal principal, com SMS de fallback](ADR-015-whatsapp-como-canal-principal.md) | Accepted | 2023-09-12 |

## Relações entre as decisões

Cada seta sai da ADR que declara a relação. A 014 não tem relação com as outras nas fontes, por isso aparece solta.

```mermaid
flowchart LR
    A001["001 PostgreSQL"]
    A002["002 Monólito Laravel e Blade"]
    A003["003 Schema por clínica"]
    A004["004 Fila no Redis"]
    A005["005 Interface de canal"]
    A006["006 SMS com Twilio"]
    A007["007 API REST v1"]
    A008["008 Sanctum"]
    A009["009 Migração para a AWS"]
    A010["010 Anexos no S3"]
    A011["011 Sessões no Redis"]
    A012["012 Criptografia de campos"]
    A013["013 Schema único com tenant_id"]
    A014["014 Evento de status"]
    A015["015 WhatsApp principal"]

    A003 -->|depends on| A001
    A013 -->|supersedes| A003
    A013 -->|depends on| A012
    A008 -.->|relates to| A013
    A007 -->|depends on| A002
    A008 -->|depends on| A007
    A005 -.->|relates to| A004
    A006 -->|depends on| A005
    A015 -->|amends| A006
    A015 -->|depends on| A005
    A009 -.->|relates to| A001
    A009 -.->|relates to| A004
    A010 -->|depends on| A009
    A010 -.->|relates to| A011
    A011 -->|depends on| A004
    A011 -->|depends on| A009

    classDef superseded stroke-dasharray: 5 5
    class A003 superseded
```

## Candidatos avaliados que não viraram ADR

O critério foi a regra dos 3 Es: a decisão precisa ser **estrutural** (muda a forma do sistema), **evidente** (dá para reconhecer uma escolha com impacto claro) e **estável** (feita para durar). Quem falhou em pelo menos um deles ficou de fora.

| Candidato | Evidência | Por que ficou de fora |
|---|---|---|
| Busca com Scout e Meilisearch (2023) | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564` e `c99efbb`; Slack #geral, 2023-05-09 a 2023-06-07 | **Não é estável.** Nasceu como teste de duas semanas e foi revertido em três. Não sobrou nada no código. O aprendizado fica aqui: era mais um serviço para manter, com ganho pequeno para o volume da época (cerca de 30 mil pacientes na maior clínica). |
| Troca do php-cs-fixer pelo Pint (2023) | `d179407`, `97ab0bf`; Slack #geral, 2023-01-10 | **Não é estrutural.** É ferramenta de formatação. O commit é grande, mas não muda nenhum comportamento. |
| Correção dos lembretes 3 horas adiantados (2022) | `81c9949`; Slack #geral, 2022-11-08 | **Não é estrutural.** É correção de bug. O horário já deveria respeitar o fuso da clínica. |
| Ajuste de `timeout`, `tries` e `backoff` dos jobs (2024) | `83763e2`; Slack #arquitetura, 2024-03-12 | **Não é estrutural.** É calibragem da fila que já existia, e os valores podem mudar de novo. |
| Atualizações de Laravel e PHP (2019 a 2023) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | **Não é estrutural.** É manutenção de versão da mesma stack da ADR-002. |
| Atualizações do Postgres e do Redis | `ea99585`, `3962b4f`, `c83bd4a` | **Não é estrutural.** São versões novas de tecnologias já escolhidas. |
| Lembrete por e-mail síncrono pelo cron (2019) | `2187466`; Slack #arquitetura, 2019-06-03 | **Não é estável.** Já nasceu provisório: "por enquanto síncrono mesmo, são 3 clínicas". Está no contexto da ADR-004. |
| Anexos no disco local (2019) | `33e9bfb`; `docs/ARQUITETURA.md` | **Não é evidente.** Nenhuma fonte mostra uma escolha; o documento só descreve onde os arquivos ficam. Está no contexto da ADR-010. |
| Agendador em contêiner próprio (2021) | `d93c79b`, `cad4e26` | **Não é evidente.** O commit só acrescenta o serviço ao compose de desenvolvimento, sem explicar o motivo. A proximidade com a remoção do crontab sugere ligação com a ADR-009, mas nenhuma fonte confirma. |
| Sentry para erros (2019) | `2bc64ae`, `4e03756`; `docs/postmortems/2022-04-12-deploy-travado.md` | **Não é estrutural.** A captura fica em um ponto do código e pode ser trocada sem mudar o resto. O time contava com ele para detectar erros, mas nenhuma fonte registra a escolha. |
| Remoção do canal de e-mail (2023) | `5b4aca3` | **Não é evidente como decisão nova.** O e-mail já não era o canal desde 2020; o commit só apaga código sem uso. |
| Trava ao marcar horário pela API (2021) | `7be0a67` | **Não é estrutural.** É correção de concorrência em um endpoint. |
| Serviço de disponibilidade da agenda (2025) | `e3b2252`, `8cd4f7d` | **Não é estrutural.** É refatoração interna para reunir uma regra repetida, sem mudar componentes nem contratos. |
| Horário local da clínica nos agendamentos | `9657955`, `3b304c1`, `a00525b`, `81c9949` | **Não é evidente.** O fuso de São Paulo entrou na configuração inicial e a coluna `timezone` veio com a tabela `tenants`, mas nenhuma fonte mostra que gravar o horário sem fuso foi uma escolha. O comportamento está descrito no HLD. |
| Health check, log no `stderr` e migrations na subida do contêiner | `3f8c39d`, `69b2887`, `eff7ee9` | **Não é estrutural.** São ajustes de operação, simples de trocar. |
| MinIO trocado por S3Mock (2025) | `23ac85a` | **Não é estrutural.** Só afeta o ambiente de desenvolvimento. |
