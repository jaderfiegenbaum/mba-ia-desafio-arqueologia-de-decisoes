# ADR-008: Autenticação da API com Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-007](ADR-007-api-rest-versionada-na-url.md)
  - relates to [ADR-013](ADR-013-schema-unico-com-tenant-id.md)

## Contexto e problema

A API precisava autenticar o paciente no app e permitir derrubar o acesso, por exemplo quando o paciente perde o celular ou a clínica o bloqueia.

## Opções consideradas

- **JWT com `tymon/jwt-auth`.** Proposta inicial da Beatriz, que já tinha usado a biblioteca. Descartada porque um token sem estado é difícil de revogar.
- **JWT com blacklist no cache ou token curto com refresh.** Descartada: seria reinventar a sessão em cima do JWT.
- **Laravel Sanctum** (escolhida).

## Decisão

Usar o Sanctum, com token opaco guardado no banco e um token por dispositivo. Revogar é apagar a linha. No código, cada login cria um token novo com o nome do dispositivo, sem apagar o anterior.

No desenho original, a tabela `personal_access_tokens` ficava no schema de cada clínica. O app enviava o slug da clínica no login e no header `X-Clinica`, e o middleware ajustava o `search_path` antes do Sanctum. Com o schema único ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)), a clínica passou a vir do dono do token, e o middleware do header foi removido em `9356b12`. O slug continua obrigatório só no login.

## Consequências

### Positivas

- A revogação é simples: basta apagar o token.
- O pacote é oficial do Laravel, "menos uma dependência de terceiro".

### Negativas

- Como o token fica no banco, foi preciso resolver de qual clínica ele era antes de autenticar. Daí o header `X-Clinica`, que existiu até 2022.

### Pontos em aberto

- **Needs Input:** os tokens não expiram (`'expiration' => null` em `config/sanctum.php`). As fontes não dizem se isso foi decidido ou se é só o padrão do pacote.

## Evidências

- Commits: `4381c6b` (instala o Sanctum), `e75f608` (login por token), `9356b12` (clínica pelo dono do token).
- Arquivos: `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `config/sanctum.php`, `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (removido).
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
