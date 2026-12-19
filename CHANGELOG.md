# Changelog

## 0.4.0

### Kernel code names (kernel 2.x)

- Breaking (0.4.0): follows the kernel's glossary code names (byte5ai/idaria#2978). `compat.core` is `>=2.6.0 <3.0`, so this version installs only on idaria kernel 2.x; a 1.x kernel refuses it. Builds against `@idaria/plugin-api` 2.6.0 (exact devDependency), the API of the first kernel release with those names. The toolkit type `LocalSubAgentTool` is `LocalHelperTool`. Needs `@idaria/integration-odoo` >= 0.11.0, the first release for kernel 2.x. Tools and behaviour are unchanged.

### Texts use the glossary words

- README, manifest comments and code comments use the words of the binding glossary of 2026-12-08 (`docs/terminology.md` in byte5ai/idaria): administrator, personality, helper, secrets, kernel. The description of `odoo_accounting_execute` says "once per chat". The packaging script names the idaria Hub. The former persona is called the former identity and instructions. Manifest keys are unchanged; the code rename is in the entry above.

## 0.3.3

### Tool description follows the accounting scope of integration-odoo 0.9.0

- `res.partner` no longer lists `credit`, `debit` and `total_invoiced`: the accounting scope does not read totals Odoo computes over every journal item. Sums per partner come from `read_group` on `account.move` or `account.move.line` grouped by `partner_id`.
- `account.analytic.line` notes that timesheet lines naming an employee are not part of the accounting scope.
- No code or `compat.core` change.

## 0.3.2

### Privacy Shield gets the toolkit's PII declaration (#13)

- Every toolkit tool is registered with its `piiFields` (`ctx.tools.register(spec, handler, { piiFields })`, spec 2042 §5.10). `odoo_accounting_execute` thereby declares the person label of `partner_id`, `user_id` and `invoice_user_id`; the Privacy Shield masks a declared column whatever its classifier or an operator's non-personal entry says (ADR 0091).
- `odoo_accounting_query_graph` carries no declaration from the toolkit; nothing changes for it.

### Build against the SDK packages from npm (ADR 0405)

- `@idaria/plugin-api` is an exact devDependency from npm (`1.121.0`); the `file:../odoo-bot/...` link and the `tsconfig` `paths` into a core checkout are gone, so the repo builds, tests and packs on its own.
- `compat.core` is now `>=1.121.0 <2.0`: the lower bound equals the plugin-api devDependency, and `npm run package` fails when they drift apart (ADR 0405 §8). The ZIP's `package.json` carries no `devDependencies` (ADR 0405 §7).
- `@idaria/orchestrator` and `@idaria/verifier` are no longer peer dependencies (no source file imports them; ADR 0405 decision 2), and `@idaria/verifier` is no longer a dev dependency. The `query_graph` tool still comes from `@idaria/integration-odoo` through the `odoo.agentToolkit.accounting` service.
- **Rollout:** this release installs only on idaria core v0.276.0 or newer (the first release with plugin-api 1.121.0).

## 0.3.1

- Drop the unused `knowledgeGraph@1` from `requires:` (least privilege, ADR-0044, #7). The plugin never resolved it; it reaches the graph only through the `odoo.agentToolkit.accounting` service. Activation order is unchanged: `depends_on` and `requires: odoo.agentToolkit.accounting@^1` still place it after `@idaria/integration-odoo`.

## 0.3.0

<!-- rebrand-keep:start -->
### Product rename omadia -> idaria

- The plugin id is now `@idaria/agent-odoo-accounting` (was `@omadia/agent-odoo-accounting`). Hard cut, no alias for the old id.
- `depends_on` names `@idaria/integration-odoo` (was `@omadia/integration-odoo`, needs >= 0.8.0); `playbook.combines_with` (`@idaria/agent-odoo-hr`), the agent-template capabilities and the peer/dev dependencies (`@idaria/plugin-api`, `orchestrator`, `verifier`) follow.
<!-- rebrand-keep:end -->
- Unchanged: tools, permissions, behaviour. The plugin persists nothing.

## 0.2.0

- Capability plugin instead of a sub-agent (spec 2042 §5.10, ADR-0014,
  byte5ai/idaria#2053): `identity.kind` is now `tool` (no own credentials; it
  rides on `@idaria/integration-odoo`). The plugin id is unchanged.
- `activate` registers every tool of the `odoo.agentToolkit.accounting`
  service with `ctx.tools.register` and returns `{ close }`; it no longer
  returns a `toolkit` for a sub-agent.
- **Tool names changed**: `query_graph` is now `odoo_accounting_query_graph`
  and `odoo_execute` is now `odoo_accounting_execute`. As native tools the
  names are instance-wide, and the HR plugin has the same two names (it
  becomes `odoo_hr_*`). References to the old names inside the descriptions
  are rewritten.
- The persona is gone: the `skills/` prompt partials (`playbook`,
  `runtime-note`) are removed. Allowed models and fields, query recipes,
  analytic-distribution handling and the answer rules moved into the tool
  descriptions and `playbook.when_to_use`; the persona is now two inactive
  `agent_templates` (`accounting-assistant`, `accounting-assistant-de`).
- `capabilities[].side_effects`: `read` for both tools (the toolkit only
  allows search, search_read, read, search_count, read_group, fields_get).
- Removed `llm:` preferences and `permissions.memory`. `description` is
  `en`/`de`. The ZIP no longer carries `skills/`.
- `compat.core` is `>=1.78.0 <2.0` (kind `tool`, `agent_templates`).
- Tests: `npm test` (`test/capabilityPlugin.test.ts`), new in this repo.
- No model access and no network of its own: the plugin makes no `fetch` and
  uses no SDK; all Odoo traffic runs in the integration.
- Publish only after the S3a kernel (byte5ai/idaria#2140) runs on Fly.

## 0.1.4

- Declare `odoo.agentToolkit.accounting@^1` under `requires:` (idaria#839). It
  is resolved via `ctx.services.get` in activate() with an unconditional throw
  when absent, and `@idaria/integration-odoo` (>=0.2.1) now declares it under
  `provides:`, so the edge resolves and orders the provider first. This agent
  consumes only the toolkit (not `odoo.client`), so its row has a single name.
  Retires the `@idaria/agent-odoo-accounting` row in
  `STANDALONE_LEGACY_SERVICE_GRANTS_2026_08_20`.
