# ADR-012: Criptografia de CPF e notas clínicas na aplicação

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO)

## Contexto e problema

O time avaliava juntar os dados de todas as clínicas numa base única. A DPO foi consultada e respondeu que a LGPD não proíbe, mas que se perderia a proteção que vinha "de graça" da separação. Ela pediu que CPF e notas clínicas fossem criptografados campo a campo antes da unificação.

## Opções consideradas

- **Ficar só com a criptografia de disco do RDS.** A DPO avisou que não basta: protege contra o roubo do disco ou de um backup, mas não contra quem consulta o banco nem contra uma consulta que traga registros de outra clínica.
- **Unificar primeiro e criptografar depois, ou fazer as duas coisas juntas.** Não recomendado pela DPO.
- **Criptografia em nível de campo, com hash do CPF para a busca** (escolhida).

## Decisão

O Rafael aceitou a orientação em 2022-05-04:

- `cpf` e `notas_clinicas` são gravados com o cast `encrypted` do Laravel;
- a coluna `cpf_hash` guarda um HMAC-SHA256 do CPF, com chave própria (`CPF_HASH_KEY`), porque um valor criptografado não pode ser pesquisado e a recepção busca por CPF o tempo todo;
- os dados existentes são convertidos por um comando.

Essa entrega virou condição para o schema único ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)).

## Consequências

### Positivas

- Quem olha a tabela diretamente não lê CPF nem notas clínicas.
- A busca por CPF continua funcionando, pela comparação do hash.

### Negativas

- O CPF não pode mais ser pesquisado diretamente na coluna, só pelo hash do número completo.
- A aplicação passou a ter mais uma chave para guardar fora do banco.

### Pontos em aberto

- **Needs Input:** a ata de 2022-05-20 ainda pedia confirmar que a conversão tinha rodado em todos os schemas. O resultado não está nas fontes.

## Evidências

- Commits: `1be1d22` (2022-05-10, casts), `98ff77d` (busca por hash), `1896d92` (conversão dos dados existentes), `0b019de` (testes).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (orientação em 05-03, aceite em 05-04), `contexto/atas/2022-05-20-reuniao-tenancy.md`.
