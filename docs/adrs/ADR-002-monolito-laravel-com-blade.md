# ADR-002: Monólito em Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima, Juliana Prado, Helena Duarte

## Contexto e problema

O MVP tinha três meses de prazo, tratado como inegociável porque a primeira mensalidade das clínicas parceiras começava a contar em julho. O time de desenvolvimento eram duas pessoas, e as telas previstas eram formulários e listagens.

## Opções consideradas

- **Monólito PHP com Laravel e telas em Blade** (escolhida).
- **Back-end em Node com uma SPA em React.** Descartada: ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado.

## Decisão

Construir um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado. Os motivos registrados na ata são o domínio do time em PHP e Laravel, o prazo, que não permitia aprender stack nova nem manter dois projetos, e a simplicidade das telas.

O esqueleto em Laravel 5.8 é de 2019-04-01, um dia antes da reunião. No mesmo dia, outro commit tirou o Vue que vinha no projeto ("vamos de blade puro"). A data desta ADR é a da ata, onde a escolha e a alternativa foram registradas.

## Consequências

### Positivas

- O MVP entrou no ar para as três clínicas parceiras em 2019-07-01, dentro do prazo.
- Não há front-end separado nem build de JavaScript para manter.

### Negativas

- Quando o app do paciente foi planejado, em 2021, não havia API: "hoje tudo é Blade, né?". Ela precisou ser criada ([ADR-007](ADR-007-api-rest-versionada-na-url.md)).

### Pontos em aberto

- **Needs Input:** o documento de 2019 previa "separar a agenda num microsserviço em 2020, quando o número de clínicas justificar". Isso não aconteceu: no HEAD, a agenda segue no monólito. Falta saber se a ideia foi avaliada e descartada ou só esquecida.

## Evidências

- Commits: `c5c258b` (projeto inicial), `92b00f0` (remove o front-end do esqueleto), `5a498bb` (layout base em Blade).
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2), `docs/ARQUITETURA.md` (visão geral e próximos passos), `contexto/slack/arquitetura.md` (2019-07-01 e 2021-02-17).
