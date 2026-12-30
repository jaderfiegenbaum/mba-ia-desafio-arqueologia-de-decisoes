# HLD da Horalis

Retrato da Horalis no commit `683762f`, o último do repositório base. O que está aqui foi conferido no código. O que só aparece em rastros, principalmente sobre a produção, está identificado como tal.

As decisões por trás de cada parte estão nas [ADRs](adrs/README.md). Os diagramas estão em [c4/](c4/).

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. O sistema precisa:

- manter a agenda de cada clínica sem conflito de horário por profissional;
- isolar os dados de uma clínica dos das outras no mesmo banco;
- proteger dados sensíveis dos pacientes;
- atender a equipe pelo painel e o paciente pelo app;
- enviar lembretes de consulta sem travar o uso do sistema.

Em fevereiro de 2025 eram 900 clínicas ativas, segundo o Slack.

## 2. Arquitetura geral

É um monólito em PHP 8.2 com Laravel 10 e telas em Blade ([ADR-002](adrs/ADR-002-monolito-laravel-com-blade.md)). A mesma imagem roda em três processos: aplicação web, worker e agendador.

```mermaid
flowchart LR
    equipe["Equipe da clínica"] -->|HTTP| nginx
    app_paciente["App do paciente"] -->|"JSON sobre HTTP"| nginx
    nginx -->|FastCGI| app["app (Laravel)"]
    app -->|SQL| postgres[("PostgreSQL")]
    app -->|RESP| redis[("Redis")]
    app -->|"API S3"| s3[("S3")]
    scheduler -->|SQL| postgres
    scheduler -->|"RESP: enfileira"| redis
    worker -->|"RESP: consome"| redis
    worker -->|SQL| postgres
    worker -->|HTTPS| whatsapp["WhatsApp Cloud API"]
    worker -->|HTTPS| twilio["Twilio"]
    app -.->|HTTPS| sentry["Sentry"]
    worker -.->|HTTPS| sentry
    scheduler -.->|HTTPS| sentry
```

### Desenvolvimento e produção

O repositório só descreve o ambiente de desenvolvimento, no `docker-compose.yml`. A coluna de produção vem dos rastros, e o mais recente que cita cada item está indicado.

| Papel | Desenvolvimento (no código) | Produção (nos rastros) |
|---|---|---|
| Aplicação | contêineres `nginx` e `app` | duas instâncias atrás de um balanceador (2022) |
| Fila | contêiner `worker` | um contêiner de worker (2022) |
| Agendador | contêiner `scheduler` | não descrito |
| Banco | `postgres:16.15-alpine` | RDS (2024) |
| Redis | `redis:7.2.16-alpine` | ElastiCache (2022) |
| Arquivos | `adobe/s3mock:4.7.0` | bucket S3 privado (2021) |

A ida para a AWS está na [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md).

## 3. Componentes

### Contêineres

| Contêiner | Responsabilidade |
|---|---|
| `nginx` | Recebe HTTP, entrega os arquivos de `public/` e repassa o PHP ao `app` por FastCGI |
| `app` | PHP-FPM com o painel e a API |
| `worker` | `queue:work` nas filas `notificacoes` e `default`; envia os lembretes ([ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md)) |
| `scheduler` | `schedule:work`; roda `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | Banco relacional ([ADR-001](adrs/ADR-001-postgresql-como-banco-de-dados.md)) |
| `redis` | Fila, sessões ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)), cache e travas |
| `s3` | Anexos dos agendamentos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)) |

### Partes da aplicação

| Parte | Onde | O que faz |
|---|---|---|
| Painel | `app/Http/Controllers/`, `resources/views/` | Login, agenda, agendamentos, anexos, pacientes, profissionais e lista de espera |
| API v1 | `app/Http/Controllers/Api/V1/` | Login, horários livres e agendamentos do paciente |
| Tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Descobre a clínica da requisição e filtra as consultas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)) |
| Agenda | `app/Agenda/Disponibilidade.php` | Horários livres, conflitos, bloqueios e feriados definidos em `config/feriados.php` |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Upload e URL temporária |
| Lembretes | `app/Lembretes/`, `app/Jobs/`, `app/Console/Commands/EnfileirarLembretes.php` | Seleção, fila e envio por canal ([ADR-005](adrs/ADR-005-interface-de-canal-para-lembretes.md)) |
| Criptografia | `app/Criptografia/HashCpf.php` | Hash do CPF para busca ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md)) |
| Eventos | `app/Events/`, `app/Listeners/` | Reações à mudança de status ([ADR-014](adrs/ADR-014-evento-na-mudanca-de-status-do-agendamento.md)) |
| Relatório | `app/Console/Commands/RelatorioFaltas.php` | Taxa de faltas por profissional, pelo terminal |

## 4. Fluxo de requisição

### Painel

1. O `nginx` repassa a requisição ao `app`.
2. O middleware `auth` valida a sessão, guardada no Redis.
3. O middleware `tenant` busca a clínica do usuário e a guarda no `TenantContext`.
4. O controller consulta os models, já filtrados pelo `tenant_id`.
5. A resposta é uma página em Blade.

### Marcação pelo app

1. O app envia `POST /api/v1/agendamentos` com o token no header `Authorization`.
2. O Sanctum encontra o paciente dono do token, e o middleware define a clínica a partir dele.
3. Numa transação, o registro do profissional é travado para evitar duas marcações simultâneas.
4. Horário ocupado responde 409. Horário fora da agenda responde 422.
5. Sem conflito, o agendamento é criado e a resposta é 201. Se veio `reagendar_de`, o agendamento anterior é cancelado na mesma transação.

### Lembrete

1. A cada 10 minutos, o `scheduler` percorre as clínicas e busca agendamentos ativos das próximas 24 horas, no fuso de cada clínica.
2. Para cada um, uma trava de uma hora no Redis evita repetição e um job entra na fila `notificacoes`.
3. O `worker` tenta o WhatsApp, se o paciente aceitou receber. Sem aceite, ou se falhar, tenta o SMS ([ADR-015](adrs/ADR-015-whatsapp-como-canal-principal.md), [ADR-006](adrs/ADR-006-lembretes-por-sms-com-twilio.md)).
4. Com o envio feito, grava `lembrete_enviado_em`. Se todos os canais falharem, o job é repetido até completar 3 tentativas.

### Anexo

1. A recepção envia o arquivo pelo painel, e o `app` grava no S3.
2. No download, o `app` confere o acesso e redireciona para uma URL temporária de 10 minutos.
3. O navegador baixa o arquivo direto do S3.

## 5. Modelo de dados

Todas as tabelas ficam no schema `public`.

```mermaid
erDiagram
    tenants ||--o{ users : tem
    tenants ||--o{ pacientes : tem
    tenants ||--o{ profissionais : tem
    tenants ||--o{ servicos : tem
    profissionais ||--o{ disponibilidades : atende
    profissionais |o--o{ bloqueios : bloqueia
    pacientes ||--o{ agendamentos : marca
    profissionais ||--o{ agendamentos : realiza
    servicos ||--o{ agendamentos : define
    agendamentos ||--o{ anexos : possui
    pacientes ||--o{ lista_espera : aguarda
    profissionais |o--o{ lista_espera : desejado
    servicos |o--o{ lista_espera : desejado
    pacientes ||--o{ personal_access_tokens : autentica
```

- **`tenant_id`** existe em `users` e em todas as tabelas da clínica, inclusive as que o diagrama não liga a `tenants` para não poluir.
- **`tenants`** guarda nome, slug e fuso da clínica.
- **`agendamentos`** guarda início, fim, status, convênio, link de teleconsulta, notas clínicas e a data de envio do lembrete. Os status são agendado, confirmado, cancelado, faltou e realizado.
- **`pacientes`** guarda o CPF criptografado, o `cpf_hash`, a senha do app e o aceite do WhatsApp. O e-mail é único por clínica.
- **`bloqueios`** sem profissional valem para a clínica inteira.
- **`failed_jobs`** guarda os jobs que esgotaram as tentativas.

Os horários dos agendamentos são gravados no horário local da clínica, sem fuso.

## 6. Interfaces públicas

### API do app

REST em JSON, versionada na URL ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)), com token do Sanctum ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)).

| Método e rota | Uso | Token |
|---|---|---|
| `POST /api/v1/auth/token` | Login com e-mail, senha e slug da clínica | Não |
| `GET /api/v1/horarios` | Horários livres por profissional, serviço e data | Sim |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, 20 por página | Sim |
| `POST /api/v1/agendamentos` | Marca ou, com `reagendar_de`, reagenda | Sim |
| `DELETE /api/v1/agendamentos/{id}` | Cancela | Sim |

### Painel

Páginas em `/login`, `/agenda`, `/agendamentos/novo`, `/pacientes`, `/profissionais` e `/lista-espera`, todas definidas em `routes/web.php`.

### Operação

- `GET /health` responde `{"status":"ok"}`.
- Comandos: `lembretes:enfileirar`, `relatorios:faltas` e `pacientes:criptografar`.

### Serviços externos usados

- **WhatsApp Cloud API:** `graph.facebook.com`, mensagem por template.
- **Twilio:** `api.twilio.com`, SMS.
- **Sentry:** captura de erros.

WhatsApp e SMS têm um driver `log`, que é o padrão quando a variável de ambiente não existe. Nesse modo, nada é enviado: a mensagem só vai para o log.

## 7. Escalabilidade

- **Aplicação:** não guarda sessão nem anexo em disco, então pode ter várias instâncias.
- **Lembretes:** o envio fica fora da requisição web. O volume pode ser dividido entre mais workers.
- **Banco:** as migrations rodam uma vez só, qualquer que seja o número de clínicas. Todas as clínicas dividem as mesmas tabelas, com índice em `tenant_id`.
- **API:** limite de 60 requisições por minuto por usuário ou, sem login, por IP.
- **Seleção de lembretes:** percorre as clínicas uma a uma, então o tempo cresce com o número delas.

## 8. Segurança

- **Isolamento:** escopo global por `tenant_id`, com testes que cruzam duas clínicas no painel e na API ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).
- **Dados sensíveis:** CPF e notas clínicas criptografados pela aplicação. A busca por CPF usa HMAC-SHA256 com chave própria ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md)).
- **Painel:** login por e-mail e senha, sessão e proteção CSRF.
- **API:** token opaco guardado no banco. Cada login cria um token novo, com o nome do dispositivo.
- **Senhas:** gravadas com hash, tanto da equipe quanto dos pacientes.
- **Anexos:** só `pdf`, `jpg`, `jpeg`, `png` e `txt`, até 10 MB, com link temporário.

## 9. Observabilidade

- **Erros:** o Sentry recebe as exceções não tratadas. Só funciona com `SENTRY_LARAVEL_DSN` preenchido, e vem vazio no `.env.example`.
- **Logs:** saem no `stderr` do contêiner. Registram mudanças de status, falhas de envio por canal e horários liberados para a lista de espera. Com o driver `log`, registram também o telefone e a mensagem do lembrete.
- **Jobs com falha:** ficam na tabela `failed_jobs`.
- **Saúde:** `/health` só confirma que a aplicação responde. Não testa banco, Redis nem S3.
- **Métricas:** não há coleta de métricas da aplicação no repositório.

## 10. Riscos

### Segurança e isolamento

| Risco | Onde aparece |
|---|---|
| **O filtro por clínica só age com a clínica definida.** Fora de uma requisição, no worker e nos comandos, as consultas enxergam todas as clínicas se o código não filtrar. | `app/Tenancy/TenantScope.php` |
| **`tenant_id` aceita nulo em sete tabelas**, o que permite gravar um registro sem dono. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` |
| **O proxy confiável sumiu.** O `$proxies = '*'`, criado para rodar atrás do balanceador (`69b2887`), saiu no upgrade do Laravel 10 (`40d1dc9`). Se a produção ainda usa balanceador, o IP do cliente e o HTTPS podem ser lidos errado, o que afeta também o limite por IP no login da API. | `app/Http/Middleware/TrustProxies.php` |
| **Os papéis não limitam o acesso.** Admin, recepção e profissional existem no cadastro, mas nenhuma rota os verifica. | `app/Models/User.php`, `routes/web.php` |
| **O token do app não expira**, e a API não tem rota para revogá-lo. | `config/sanctum.php`, `routes/api.php` |
| **O login do painel não limita tentativas.** O limite de requisições só vale para a API. | `app/Http/Kernel.php`, `routes/web.php` |
| **Não há troca de chaves prevista.** Perder a `APP_KEY` torna CPF e notas ilegíveis; trocar a `CPF_HASH_KEY` quebra a busca por CPF. | `config/app.php` |

### Funcionamento

| Risco | Onde aparece |
|---|---|
| **A lista de espera não avisa ninguém.** Quando abre um horário, o sistema marca `avisado_em` e grava um log, mas não envia mensagem. Também não há rota para incluir alguém na lista. | `app/Listeners/AvisarListaEspera.php`, `routes/web.php` |
| **O painel pode marcar dois pacientes no mesmo horário.** Acontece se duas pessoas salvarem juntas, porque só a API usa transação com trava, ou se alguém reativar um agendamento cancelado cujo horário já foi ocupado. | `app/Http/Controllers/AgendamentoController.php`, `app/Models/Agendamento.php` |
| **Painel e API seguem regras diferentes.** A API recusa horário fora da agenda do profissional ou no passado. O painel aceita os dois. | `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php` |
| **Os feriados móveis pararam em 2020.** Carnaval, Sexta-feira Santa e Corpus Christi não bloqueiam a agenda desde 2021. | `config/feriados.php` |
| **Lembrete dado como enviado sem ter saído.** Se a produção ficar sem a variável do driver, o envio só vai para o log e o agendamento é marcado mesmo assim. | `config/lembretes.php`, `app/Lembretes/Canais/LogCanal.php` |
| **Um lembrete pode sair repetido** se o processo cair depois do envio e antes de gravar `lembrete_enviado_em`. | `app/Jobs/EnviarLembreteAgendamento.php` |
| **Faltam cadastros no sistema.** Não há rota nem comando para criar clínica, usuário da equipe, profissional, serviço, disponibilidade ou bloqueio. O comando que criava clínicas saiu na mudança de tenancy (`827b1b7`) e não teve substituto. | `routes/web.php`, `app/Console/Commands/` |
| **A busca por nome não ignora acentos nem erros de digitação**, queixa das clínicas grandes em 2023. | `app/Http/Controllers/PacienteController.php` |

### Operação e documentação

| Risco | Onde aparece |
|---|---|
| **O Redis concentra fila, sessões, cache e travas.** Uma queda afeta tudo isso ao mesmo tempo. | `.env.example`, `config/` |
| **A subida do `app` roda migrations e seed com `--force`.** O seed só age em banco sem clínicas. O repositório não mostra se a produção usa essa mesma entrada. | `docker/entrypoint.sh`, `database/seeders/DatabaseSeeder.php` |
| **A infraestrutura de produção não está no repositório.** Pipeline, balanceador e número atual de instâncias só aparecem em rastros antigos. | `docs/postmortems/2022-04-12-deploy-travado.md` |
| **O `docs/ARQUITETURA.md` é de 2019 e está desatualizado**, mas se apresenta como leitura inicial para gente nova. Isso atinge também agentes de IA. | `docs/ARQUITETURA.md` |
| **Há menção a push no app sem código correspondente.** O Slack cita um PR em novembro de 2021, e o repositório não tem nada sobre isso. | `contexto/slack/arquitetura.md` |
