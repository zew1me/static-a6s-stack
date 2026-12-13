### Framework and library add-ons

Use these only when the project uses the matching framework or library. Biome remains the default TypeScript linter and formatter. Add ESLint for plugin rules you need and scope it to the relevant files; don’t duplicate checks Biome already runs. Where a framework ships a checker that understands its templates or components, use it for that framework’s code rather than assuming plain `tsc` covers it.

#### Frameworks

| Framework | Tool | When it helps |
|---|---|---|
| React | [`eslint-plugin-react-hooks`](https://react.dev/reference/eslint-plugin-react-hooks) | Check the Rules of Hooks, effect dependencies, and React Compiler compatibility. |
| Next.js | [`@next/eslint-plugin-next`](https://nextjs.org/docs/app/api-reference/config/eslint) | Catch Next.js-specific misuse and performance pitfalls. The `eslint-config-next` presets can enable these rules. |
| Vue | [`eslint-plugin-vue`](https://eslint.vuejs.org/) | Check Vue component semantics and templates. |
| Vue | [`vue-tsc`](https://github.com/vuejs/language-tools/tree/master/packages/tsc) | Type-check Vue single-file components, including templates. |
| Angular | [`angular-eslint`](https://github.com/angular-eslint/angular-eslint) | Lint Angular components and templates. |
| Svelte | [`svelte-check`](https://github.com/sveltejs/language-tools/tree/master/packages/svelte-check) | Check Svelte component types, compiler diagnostics, and accessibility warnings. |
| NestJS | [`@darraghor/eslint-plugin-nestjs-typed`](https://github.com/darraghoriordan/eslint-plugin-nestjs-typed) | Check dependency injection and NestJS API conventions. |
| Django | [`pylint-django`](https://github.com/pylint-dev/pylint-django) | Add Django-aware inference and checks when the project needs Pylint for framework analysis. |
| Django | [djLint](https://djlint.com/) | Lint and format Django templates separately from Python source. |
| Rails | [Brakeman](https://brakemanscanner.org/) | Run Rails-aware static security checks. |
| Rails | [`rubocop-rails`](https://github.com/rubocop/rubocop-rails) | Check Rails conventions and anti-patterns in RuboCop. |
| Laravel | [Larastan](https://github.com/larastan/larastan) | Add Laravel-aware analysis to PHPStan. |
| Symfony | [`phpstan-symfony`](https://github.com/phpstan/phpstan-symfony) | Add Symfony-aware types and framework checks to PHPStan. |

#### Libraries and test tooling

| Library or tool | Analyzer | When it helps |
|---|---|---|
| TanStack Query | [`@tanstack/eslint-plugin-query`](https://tanstack.com/query/latest/docs/eslint/eslint-plugin-query) | Check query dependencies and stable query client usage. |
| NgRx | [`@ngrx/eslint-plugin`](https://ngrx.io/guide/eslint-plugin) | Check NgRx state, effects, and reactive conventions. |
| RxJS | [`eslint-plugin-rxjs`](https://github.com/cartant/eslint-plugin-rxjs) | Check observable and subscription patterns on compatible setups. The published package targets ESLint 8; don’t downgrade a newer project just to adopt it. |
| Playwright | [`eslint-plugin-playwright`](https://github.com/mskelton/eslint-plugin-playwright) | Check Playwright tests for issues such as missing awaits and brittle waits. |
| Testing Library | [`eslint-plugin-testing-library`](https://github.com/testing-library/eslint-plugin-testing-library) | Check test queries, async usage, and user-focused testing conventions. |
| Jest | [`eslint-plugin-jest`](https://github.com/jest-community/eslint-plugin-jest) | Check Jest tests and assertions when the project already uses Jest. |
| pytest | [Ruff `PT` rules](https://docs.astral.sh/ruff/rules/#flake8-pytest-style-pt) | Enable pytest-specific rules in Ruff; no extra linter is needed. |
| Tailwind CSS | [`eslint-plugin-tailwindcss`](https://github.com/francoismassart/eslint-plugin-tailwindcss) | Check utility class conventions. Pick a plugin version compatible with the project’s Tailwind and ESLint versions. |
