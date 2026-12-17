# Rosetta

> One codebase, every framework.

Rosetta is the template every framework-agnostic library in this family starts from.
A Rosetta library is plain TypeScript with no dependency on Angular, React or any other
framework, published to npm as dual ESM + CommonJS with full type definitions, so it
works the same in Angular, React, Vue, Svelte, Node.js or a plain `<script type="module">`.

## Create a new library

1. On GitHub, click **Use this template** and create the new repository.
2. In `package.json`, set `name`, `description`, `keywords` and the repository URLs,
   and remove `"private": true`.
3. Replace the example in `src/` with your code, keeping every public export in `src/index.ts`.
4. Run `pnpm install` and `pnpm verify`.

## Requirements

- Node.js 26 LTS for development (see `.nvmrc`); published packages support Node.js 22+.
- pnpm 10, through Corepack: `corepack enable`.

## Scripts

| Script               | What it does                                                      |
| -------------------- | ----------------------------------------------------------------- |
| `pnpm build`         | Builds `dist/` with tsdown: ESM, CJS, `.d.ts` and source maps     |
| `pnpm test`          | Runs the Vitest suite                                             |
| `pnpm test:coverage` | Runs tests with V8 coverage; fails below 90%                      |
| `pnpm lint`          | ESLint with typescript-eslint `strictTypeChecked`                 |
| `pnpm format`        | Formats every file with Prettier                                  |
| `pnpm typecheck`     | Type-checks the library and the config files                      |
| `pnpm check:package` | Checks the published package with publint and Are The Types Wrong |
| `pnpm verify`        | Everything above, in the order CI runs it                         |

## Rules for library code

- No framework imports and no Node.js built-ins in `src/`: ESLint blocks both.
- No side effects at import time (`"sideEffects": false`), so bundlers can tree-shake.
- Every exported function has an explicit return type and a TSDoc comment.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org), enforced by commitlint.

## Using a Rosetta library from a framework

The example in `src/emitter.ts` is a typed event emitter. Frameworks adapt it in a few lines:

```ts
// React
const count = useSyncExternalStore(
  (notify) => emitter.on('changed', notify),
  () => store.count,
);
```

```ts
// Angular
const saved$ = new Observable<{ id: string }>((subscriber) =>
  emitter.on('saved', (payload) => subscriber.next(payload)),
);
```

## License

[MIT](./LICENSE)
