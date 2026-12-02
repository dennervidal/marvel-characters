# Mapeamento de dependências desatualizadas

Data: 2026-12-02. Gerado com `pnpm outdated` após a atualização de segurança.

## Atualizadas (minor/patch, sem breaking changes)

`astro` 7.1.6 → 7.4.13, `@astrojs/cloudflare` 14.1.7 → 14.4.9, `@astrojs/react` 6.0.2 → 7.1.9,
`@astrojs/check`, `react`/`react-dom` 19.3.1, `@tanstack/react-query`, `tailwindcss`/`@tailwindcss/vite` 4.3.5,
`lucide-react`, `wrangler`, `vitest` 4.1.12, `eslint` 10.16, `typescript-eslint`, `prettier` 3.10,
`lint-staged`, `@vitejs/plugin-react` 6.3, `@types/react*`, `@testing-library/*` e plugins de eslint.

## Ainda desatualizadas (major, adiadas)

| Pacote                      | Atual   | Latest  | Observação                                                                         |
| --------------------------- | ------- | ------- | ---------------------------------------------------------------------------------- |
| `motion`                    | 12.43.0 | 14.14.0 | 2 majors; revisar changelog e animações dos componentes                            |
| `vitest`                    | 4.1.12  | 5.1.2   | Major; validar config (`vitest.config.ts`) e mocks                                 |
| `typescript`                | 6.0.3   | 7.0.2   | Major (compilador nativo); depende de suporte do `astro check` e typescript-eslint |
| `jsdom`                     | 30.0.1  | 31.0.1  | Major; só testes                                                                   |
| `@testing-library/jest-dom` | 7.0.0   | 8.0.0   | Major; só testes                                                                   |
| `@types/node`               | 24.13.3 | 26.6.11 | Manter alinhado ao Node 24 do CI (usar 24.x)                                       |
| `prettier-plugin-astro`     | 0.14.1  | 1.1.2   | Major; pode reformatar arquivos `.astro`                                           |

## Vulnerabilidades

`pnpm audit` passou de 94 (2 críticas, 35 altas) para 0. O que não foi resolvido só subindo versões
diretas está fixado via `overrides` em `pnpm-workspace.yaml` (vitest/@vitest/mocker, brace-expansion@1,
cross-spawn, js-yaml@4, source-map-js, undici@8, ws@8, zod@4). Remova cada override quando a dependência
pai publicar versão corrigida.
