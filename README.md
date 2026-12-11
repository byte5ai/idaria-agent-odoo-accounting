<div align="center">

# @idaria/agent-odoo-accounting

### Read-only Odoo Accounting tools for idaria — invoices, payments, open items, journals, chart of accounts.

An **Odoo Accounting** capability plugin (kind `tool`) for [idaria](https://github.com/byte5ai/idaria),
built on [`@idaria/integration-odoo`](https://github.com/byte5ai/idaria-integration-odoo).

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/built%20with-TypeScript-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

</div>

---

## How it works

A capability plugin of kind `tool` (spec 2042 §5.10): it owns no secrets
and no personality. `src/plugin.ts` takes the scope-locked accounting toolkit that
`@idaria/integration-odoo` publishes as the `odoo.agentToolkit.accounting`
service and registers each tool with `ctx.tools.register`
(`src/registerTools.ts`), together with the tool's `piiFields`, so the Privacy
Shield masks the fields the toolkit declares; the kernel offers the tools to
the agents the administrator granted this plugin to. The knowledge that used to be the playbook skill
(allowed models and fields, query recipes, analytic distribution, answer
rules) now sits in the tool descriptions (`src/toolDocs.ts`) and in
`playbook.when_to_use`. The former personality ships as two inactive agent
templates (English and German) in `manifest.yaml`; an administrator turns one into
an agent in the Agent Builder.

Tools (both `side_effects: read`):

| Tool | Was | Does |
|------|-----|------|
| `odoo_accounting_query_graph` | `query_graph` | pre-synced partners, journals, accounts, currencies, departments |
| `odoo_accounting_execute` | `odoo_execute` | read-only `execute_kw` in the accounting scope |

The old names were private to the helper. As native tools they are
instance-wide and the HR plugin has the same two, so each scope has its own
prefix. Needs an idaria kernel with plugin-api >= 1.121.0, the SDK version the
build uses (ADR 0405 §8; kind `tool` and `agent_templates` alone would need
kernel >= 1.78.0).

## Build, typecheck

```bash
npm ci
npm run typecheck   # tsc --noEmit
npm run build        # tsc
npm test             # node:test (compiled to .test-build/)
npm run package      # out/<id>-<version>.zip
```

`@idaria/plugin-api` is a **peer dependency**, provided by the idaria host at
runtime. The build takes its types from npm: it is an exact devDependency
(ADR 0405), so no idaria kernel checkout is needed. `compat.core` in
`manifest.yaml` starts at that exact version; `npm run package` refuses to
build a ZIP when the two differ (ADR 0405 §8).

## Manifest

See [`manifest.yaml`](manifest.yaml) for the full plugin manifest.

## License

MIT © byte5 GmbH — see [LICENSE](LICENSE).
