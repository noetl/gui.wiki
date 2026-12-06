# NoETL GUI

`noetl/gui` is the operator-facing browser GUI for the NoETL
runtime. Used for inspecting catalogs, running playbooks,
viewing execution traces, managing credentials, and interacting
with deployed MCP servers from a browser.

This wiki is the developer reference for the GUI. For now, the
in-repo
[`README.md`](https://github.com/noetl/gui/blob/main/README.md)
is the most current reference.

## What the GUI provides

- Catalog browser (currently playbooks only, latest version of
  each path).
- Run dialog driven by the catalog's `ui_schema` (per playbook).
- Live execution view (events, command table, errors).
- Terminal-style prompt component for MCP / agent
  interactions.
- Kubernetes MCP terminal (routes through the kubernetes
  runtime agent, never directly to MCP servers).

## Relation to domain SPAs

The GUI is the **operator** surface — used by engineers and
SREs managing the runtime. Domain SPAs like
[noetl/travel](https://github.com/noetl/travel) are
**end-user** surfaces built on top of the same NoETL primitives.
The two have separate codebases and serve different audiences.
Patterns that emerge in domain SPAs (gateway-only data access,
SSE subscriptions, widget contracts) inform the GUI but are not
shared code.

## Pages

- [Status, release history and architecture overview](Status)
  (current release, how semantic-release works here, tech stack,
  source layout, known gaps).
- [In-repo README](https://github.com/noetl/gui/blob/main/README.md).

## Cross-references

- [noetl wiki](https://github.com/noetl/noetl/wiki) — the
  runtime the GUI talks to.
- [gateway wiki](https://github.com/noetl/gateway/wiki) — the
  authenticated API path for remote clusters.
- [travel wiki](https://github.com/noetl/travel/wiki) — the
  domain-SPA reference; useful as a comparison.
- [Ephemeral Blueprints](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
  — the architecture principle the GUI honors.
