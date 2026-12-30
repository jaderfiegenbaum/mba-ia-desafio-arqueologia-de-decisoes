# ADR-010: Anexos no S3 com URL temporária

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-011](ADR-011-sessoes-no-redis.md)

## Contexto e problema

Os anexos ficavam no disco local do servidor. Quando a segunda instância entrou atrás do balanceador, em agosto de 2021, o upload podia cair numa máquina e o download na outra. A Clínica Movimento relatou que "o anexo sumiu", e o erro 404 aparecia "uma vez sim uma vez não".

## Opções consideradas

- **Voltar para uma instância só.** Feito na hora, como paliativo, até a correção.
- **Anexos no S3 com URL pré-assinada** (escolhida).

**Needs Input:** outras formas de compartilhar arquivos entre as instâncias foram avaliadas? O Rafael já propõe o S3 na conversa, sem comparação.

## Decisão

Guardar os anexos no S3 e fazer o download por URL pré-assinada, que expira em poucos minutos (10, no código). O arquivo nunca fica público: o bucket bloqueia acesso público, usa criptografia, e a role da aplicação só tem put e get nele.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18, com upload e download testados alternando entre elas.

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos com um comando próprio, `anexos:migrar-para-s3`, removido depois do uso.
- O ambiente de desenvolvimento ganhou um serviço a mais para simular o S3: MinIO no início, S3Mock desde 2025.

## Evidências

- Commits: `72295a3` (2021-08-10, disco e serviço local), `1eec607` (upload e URL temporária), `220dd2e` (cópia dos arquivos), `d7a7363` (remove o comando e o disco antigo), `23ac85a` (S3Mock no compose).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
