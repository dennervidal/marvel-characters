# Mapeamento de dependências desatualizadas

Data: 2026-12-02. Gerado com `pnpm outdated` após a atualização de segurança.

## Atualizadas (minor/patch, sem breaking changes)

`astro` 7.1.6 → 7.4.13, `@astrojs/cloudflare` 14.1.7 → 14.4.9, `@astrojs/react` 6.0.2 → 7.1.9,
`@astrojs/check`, `react`/`react-dom` 19.3.1, `@tanstack/react-query`, `tailwindcss`/`@tailwindcss/vite` 4.3.5,
`lucide-react`, `wrangler`, `vitest` 4.1.12, `eslint` 10.16, `typescript-eslint`, `prettier` 3.10,
`lint-staged`, `@vitejs/plugin-react` 6.3, `@types/react*`, `@testing-library/*` e plugins de eslint.

## Majors migradas

`motion` 14.14, `vitest` 5.1.2, `jsdom` 31, `@testing-library/jest-dom` 8 e `prettier-plugin-astro` 1.1
(este reformatou alguns `.astro` e docs). Lint, typecheck, testes e build passam.

## Ainda desatualizadas (bloqueadas)

| Pacote        | Atual   | Latest  | Motivo                                                                               |
| ------------- | ------- | ------- | ------------------------------------------------------------------------------------ |
| `typescript`  | 6.0.3   | 7.0.2   | `astro check` recusa TS 7 (suporte só experimental via `@astrojs/ts-content-mapper`) |
| `@types/node` | 24.13.3 | 26.6.11 | Mantido na 24.x para casar com o Node 24 do CI                                       |

## Vulnerabilidades

`pnpm audit` passou de 94 (2 críticas, 35 altas) para 0. O que não foi resolvido só subindo versões
diretas está fixado via `overrides` em `pnpm-workspace.yaml` (vitest/@vitest/mocker (>=4.1.12), brace-expansion@1,
cross-spawn, js-yaml@4, source-map-js, undici@8, ws@8, zod@4). Remova cada override quando a dependência
pai publicar versão corrigida.
