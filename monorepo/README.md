# monorepo template

Bun + Turborepo + oxlint/oxfmt monorepo starter.

## Stack

- **Runtime / pkg mgr:** [Bun](https://bun.sh) 1.3.x
- **Task runner:** [Turborepo](https://turbo.build/repo)
- **Lint:** [oxlint](https://oxc.rs/docs/guide/usage/linter.html) (with `oxlint-tsgolint` for type-aware rules)
- **Format:** [oxfmt](https://github.com/oxc-project/oxfmt)
- **TypeScript:** shared base config in `packages/config/tsconfig.base.json`

## Bootstrap a new project from this template

```bash
# 1. copy this directory
cp -R monorepo my-project && cd my-project

# 2. rename the package + scope
#    edits package.json (name) and packages/config/package.json (@monorepo → @<new-name>)
sed -i '' 's/@monorepo/@my-project/g; s/"monorepo"/"my-project"/g' \
  package.json packages/config/package.json

# 3. install
bun install

# 4. verify
bun run check
```

## Layout

```
.
├── apps/                 # applications (create as needed)
├── packages/
│   └── config/           # @monorepo/config — shared tsconfig base
├── package.json          # root workspaces + scripts
├── turbo.json            # task pipeline
├── tsconfig.json         # root tsconfig (extends packages/config base)
├── .oxlintrc.json
└── .oxfmtrc.json
```

## Adding a package

```bash
mkdir -p packages/my-pkg/src
cat > packages/my-pkg/package.json <<'JSON'
{
  "name": "@monorepo/my-pkg",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "tsc -p .",
    "check:types": "tsc -p . --noEmit"
  },
  "devDependencies": {
    "@monorepo/config": "workspace:*"
  }
}
JSON
cat > packages/my-pkg/tsconfig.json <<'JSON'
{
  "extends": "@monorepo/config/tsconfig.base.json",
  "include": ["src/**/*"]
}
JSON
bun install
```

## Scripts

| Command               | What it does                                    |
| --------------------- | ----------------------------------------------- |
| `bun run check`       | Lint + format check + typecheck across the repo |
| `bun run check:fix`   | Auto-fix lint and format                        |
| `bun run check:types` | Typecheck only                                  |
| `bun run test`        | Run tests across packages                       |
| `bun run dev`         | Run dev tasks (persistent, no cache)            |
| `bun run build`       | Build all packages                              |

`lint` and `fmt` are root-level Turbo tasks (`//#lint`, `//#fmt`). `check:types`, `test`, `dev`, `build` fan out to packages.
