# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima

## Contexto e problema

O projeto nasceu com o PostgreSQL já configurado. No primeiro commit, o `.env.example` traz `DB_CONNECTION=pgsql` e o `docker-compose.yml` sobe um `postgres:11`. No dia seguinte, a ata do kickoff só registra o fato: "Banco: Postgres (o Rafael já deixou configurado)".

**Needs Input:** por que PostgreSQL? Nenhuma fonte traz o motivo. A ata trata a escolha como feita, e o documento de arquitetura de 2019 só diz que "o banco é PostgreSQL".

## Opções consideradas

- PostgreSQL (escolhida).
- **Needs Input:** outros bancos foram avaliados? Nenhuma alternativa aparece nas fontes.

## Decisão

Usar o PostgreSQL como banco relacional da aplicação. Ele continua sendo o único banco relacional no HEAD, hoje na imagem `postgres:16.15-alpine` do ambiente de desenvolvimento. Em produção, passou a ser um RDS com a ida para a AWS ([ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)).

## Consequências

### Positivas

- O recurso de schemas do PostgreSQL serviu de base para o isolamento por clínica decidido no dia seguinte ([ADR-003](ADR-003-um-schema-por-clinica.md)).

### Negativas

- O banco precisa de atualização periódica de versão: 13 em 2022, 15 em 2023 e 16 em 2024 no compose. Uma atualização do RDS em fevereiro de 2024 previa cerca de 10 minutos de indisponibilidade.
- Em 2022, o limite de conexões do RDS já era "uma preocupação", segundo a ata da reunião de multi-tenancy.

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial com `pgsql`), `ea99585`, `3962b4f` e `c83bd4a` (atualizações de versão).
- Arquivos: `docker-compose.yml`, `.env.example`, `config/database.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção b), `contexto/slack/arquitetura.md` (2024-02-07).
