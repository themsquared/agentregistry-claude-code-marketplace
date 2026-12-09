# AgentRegistry as a private Claude Code plugin marketplace

**Problem:** `claude plugin marketplace add <url>` needs a `marketplace.json` document. Today that
means hand-maintaining one, or standing up a publish step that exports one from wherever your
plugins actually live.

**What shipped:** [agentregistry v0.5.0](https://github.com/agentregistry-dev/agentregistry/releases/tag/v0.5.0)
(2026-12-08) added a read-only `GET /plugin-marketplace/marketplace.json` endpoint
([PR #602](https://github.com/agentregistry-dev/agentregistry/pull/602)) that re-exposes
AgentRegistry's own `Plugin` resources, already resolved to a pinned git commit, in the exact shape
`claude plugin marketplace add` expects. Register a Plugin once with AgentRegistry and it shows up
in the marketplace document automatically, no separate export step.

**This repo:** stands up AgentRegistry, registers one `Plugin` resource (this repo's own
[`demo-plugin/`](./demo-plugin), a trivial one-command plugin, so the demo is self-contained), and
walks through what the marketplace.json endpoint returns before and after. ~10 minutes.

## Prerequisites

- Docker Desktop (Compose v2+)
- `curl`

No AgentRegistry CLI (`arctl`) is required for this demo; everything here goes through
AgentRegistry's HTTP API directly.

## 1. Start AgentRegistry v0.5.0 with the compat endpoint enabled

The compat endpoint ships **off by default** (`AGENT_REGISTRY_PLUGIN_MARKETPLACE_COMPAT_ENABLED`),
since it flattens every namespace into one unscoped catalogue. The override file below turns it on
for this local demo only.

```bash
VERSION=v0.5.0 docker compose -f compose/docker-compose.yml -f compose/docker-compose.override.yml up -d --wait
```

Open http://localhost:12121 for the AgentRegistry UI once it reports healthy.

## 2. Check the marketplace endpoint with no plugins registered yet

```bash
curl -s http://localhost:12121/plugin-marketplace/marketplace.json
```

```json
{"$schema":"https://json.schemastore.org/claude-code-marketplace.json","name":"agentregistry","owner":{"name":"agentregistry"},"plugins":[]}
```

Valid document, empty catalogue — matches the documented behavior ("silently skips" anything not
yet resolved, so the response is never partial or broken).

## 3. Register this repo's own demo plugin

AgentRegistry has no dedicated `POST /v0/plugins` endpoint; every `v1alpha1` resource, Plugin
included, goes through the generic declarative apply endpoint, `POST /v0/apply`, the same one
`arctl apply -f` calls under the hood. Point its `source.git.repository` at this repo (once pushed)
and a `subfolder` at `demo-plugin/`:

```bash
curl -s -X POST "http://localhost:12121/v0/apply" \
  -H "Content-Type: application/yaml" \
  --data-binary @- <<'EOF'
apiVersion: ar.dev/v1alpha1
kind: Plugin
metadata:
  name: hello-from-agentregistry
  namespace: default
spec:
  description: Minimal demo plugin served by AgentRegistry's Claude Code marketplace.json compatibility endpoint.
  source:
    type: git
    git:
      repository:
        url: https://github.com/themsquared/agentregistry-claude-code-marketplace
        branch: main
        subfolder: demo-plugin
EOF
```

(The OpenAPI schema vendored into v0.5.0 lists the bare `v1alpha1` form; the live server wants the
group-qualified `ar.dev/v1alpha1`. First attempt with the schema's own spelling failed with `decode:
document 0: v1alpha1: unsupported apiVersion "v1alpha1" (want "ar.dev/v1alpha1")` — worth knowing if
you're reading the OpenAPI doc instead of copying this.)

AgentRegistry's Plugin controller clones the repo, scans `demo-plugin/.claude-plugin/plugin.json`,
and resolves the ref to a concrete commit SHA (that's the "already resolved to a pinned git commit"
part — Claude Code gets a commit pin, not a floating branch name).

Give the controller a few seconds, then confirm the resource moved to `Ready`:

```bash
curl -s "http://localhost:12121/v0/plugins/hello-from-agentregistry" | python3 -m json.tool
```

## 4. Check the marketplace endpoint again

```bash
curl -s http://localhost:12121/plugin-marketplace/marketplace.json | python3 -m json.tool
```

Now the catalogue has one entry, sourced from the resolved Plugin, with a commit SHA pin rather
than a branch name. This is the real, live output from this demo:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-marketplace.json",
  "name": "agentregistry",
  "owner": {"name": "agentregistry"},
  "plugins": [
    {
      "name": "default.hello-from-agentregistry",
      "source": {
        "source": "git-subdir",
        "url": "https://github.com/themsquared/agentregistry-claude-code-marketplace",
        "path": "demo-plugin",
        "sha": "a76a570a162b306ad775ab1e7a34a16090fe858b"
      },
      "description": "Minimal demo plugin served by AgentRegistry's Claude Code marketplace.json compatibility endpoint (agentregistry v0.5.0).",
      "version": "0.1.0"
    }
  ]
}
```

Two things worth flagging that the docs don't spell out: the plugin `name` comes back
namespace-prefixed (`default.hello-from-agentregistry`, not the bare resource name), and a
subfolder source serializes as `"source": "git-subdir"` with a separate `path` field, not the plain
`"url"` form the docs example shows for a repo-root plugin.

## 5. Point Claude Code at it

```bash
claude plugin marketplace add http://localhost:12121/plugin-marketplace/marketplace.json
```

**Unverified:** this exact command was not run in this session (adding a marketplace is a
standing-configuration change, outside what an unattended demo run should do to a real Claude Code
install). It's the documented usage from AgentRegistry's own
[`docs/plugin-marketplace-compatibility.md`](https://github.com/agentregistry-dev/agentregistry/blob/v0.5.0/docs/plugin-marketplace-compatibility.md)
and from [Claude Code's plugin-marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces)
(`claude plugin marketplace add <url-or-path>`). Everything through step 4 above — the endpoint
existing, returning a schema-valid document, and picking up a registered Plugin with a resolved
commit pin — was run and captured live against a real AgentRegistry v0.5.0 container.

## Architecture notes

- The endpoint is additive and read-only. The native `v1alpha1` Plugin API is unchanged and stays
  the source of truth; this is a translation layer on top (`pkg/pluginmarketplace`).
- Phase 1 only covers the `url`/git-subdir source forms. An OCI-sourced Plugin resolves fine inside
  AgentRegistry but has no representation in `marketplace.json`'s schema, so it's silently dropped
  from this specific document (not from AgentRegistry itself).
- **No scoping in OSS.** The handler supports a per-kind `ListFilter` hook for RBAC/tenancy, the
  same hook the native Plugin read path uses, but OSS doesn't wire it. Every Plugin in every
  namespace comes back in one flat, unauthenticated document. Enable this only where a full,
  unscoped catalogue is acceptable to expose — the project's own docs call out "a public OSS
  registry, or behind a trusted gateway."
- Codex and Cursor need a real git-cloneable marketplace source rather than a bare URL, so they're
  explicitly out of scope for this endpoint (per the project's phase-1 roadmap doc).

## What this does and doesn't prove

This demo confirms the endpoint exists, is schema-shaped correctly, and reflects a registered
Plugin's resolved state. It does not confirm Claude Code's own `plugin marketplace add` parses
AgentRegistry's output without complaint end-to-end — that step is marked unverified above and is
worth running yourself before relying on it.

## Repo topics

`agentregistry`, `claude-code`, `mcp`, `ai-agents`, `plugin-marketplace`
