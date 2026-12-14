---
title: "CMS 13 MCP Server — Setup, Tools and Gotchas"
tags:
  - optimizely
  - cms
  - mcp
  - ai
  - opal
  - visual-builder
---

CMS 13 PaaS can run an **MCP server inside your own CMS app**. Any MCP client (Claude Code, Cursor, your own agent, Mark) can then create content types, build Visual Builder pages, publish and work with blueprints through the same `paas_cms_*` tools Mark uses in chat. It is the same package family as [[optimizely-opal|Opal]], and the tool names are the ones in [[mark-agent-platform|Mark (Agent Platform)]].

*Facts below are from Michał Mitas's post of 2026-12-11, tested on CMS 13.6 with `Optimizely.Cms.Opal.Tools` 13.4.1 on PaaS (.NET 10). Not yet re-verified by us.* SaaS CMS has its own hosted MCP server, set up differently; this page is PaaS only.

## Setup

Package: `Optimizely.Cms.Opal.Tools` **13.2.0 or later**, .NET 10. The transport is stateless Streamable HTTP on an endpoint you choose, usually `/mcp`.

```csharp
services.AddCmsMcpServer()
        .WithClientSecretAuthentication();

app.UseEndpoints(endpoints =>
{
    endpoints.MapContent();
    endpoints.MapMcp("/mcp").RequireClientSecretAuthorization();
});
```

## Authentication: pick deliberately

| Method | Runs as | Use for |
|---|---|---|
| Client secret | **Full administrator** (`CmsAdmins`) | Local development on a trusted network only |
| Opti ID | Each user, with their own CMS permissions | Production and multi-user environments |

- Client secret lives in `Optimizely:Cms:Mcp:Secret`. Keep it in user-secrets, never `appsettings.json`. The client sends it **as-is in the `Authorization` header, with no `Bearer` prefix**.
- Opti ID mode arrived in 13.4.0 as a separate package, `Optimizely.Cms.Mcp.Tools.OptimizelyIdentity`. It needs a SQL Server database (the package creates its own tables). Dynamic Client Registration is not supported, so some clients need a pre-registered client ID.
- The secret is static, shared and never expires. The author registers the server only when `env.IsDevelopment()` is true and the secret is set.

## Connect Claude Code

`.mcp.json` in the repo root:

```json
{
  "mcpServers": {
    "optimizely-cms": {
      "type": "http",
      "url": "https://localhost:5000/mcp",
      "headers": { "Authorization": "${OPTIMIZELY_CMS_MCP_SECRET}" }
    }
  }
}
```

Smoke test without any client: `POST {"jsonrpc":"2.0","id":1,"method":"tools/list"}` to `/mcp` with `Authorization: <secret>` and `Accept: application/json, text/event-stream`. **20 tools back means it works.** Node-based clients may reject the ASP.NET dev certificate; set `NODE_EXTRA_CA_CERTS`.

## Tools (prefix `paas_cms_`)

| Area | Tools |
|---|---|
| Content model (admin only) | `list_content_types`, `get_content_type_details`, `create_content_type`, `update_content_type`, `delete_content_type`, `list_property_groups`, `create_property_group` |
| Content | `get_content_data`, `update_content_item`, `publish_content_item`, `delete_content_item`, `create_content_variation`, `get_content_preview_url` |
| Media | `upload_media` |
| Visual Builder styles | `list_display_templates`, `get_display_template`, `create_display_template`, `update_display_template` |
| Blueprints | `list_blueprints`, `get_blueprint` |

The docs list 21 tools; `save_blueprint` was missing from `tools/list` in 13.4.1 with client-secret auth (Mark can still use it in chat).

## How writes behave

- `update_content_item` both creates (no key) and updates (key plus version). Version `0` means "make a draft of the published version".
- Updates are **JSON Merge Patch**: only the properties you send change, `null` clears.
- Each property comes back as `written`, `unverified` or `notPersisted`. One `notPersisted` makes `success` false.
- A Visual Builder page is one nested structure (section, row, column, component) with `displayTemplateKey` and `displaySettings`. Blocks can be created inline in the same call.
- Removing existing nodes from a composition is refused unless you pass `allowNodeRemoval`.
- **Content areas merge inline items by key; lists and link collections are replaced whole.** Omit the key and you get a duplicate.

## Gotchas

| Trap | Detail |
|---|---|
| `properties` and `composition` are JSON **strings** | The schema description says "object". Hand-written clients must stringify |
| Reference format | `cms://content/<guid without hyphens>`; links are `{text, url, title, target}` |
| Rich text | One line of HTML, no `\n` between tags |
| `upload_media` | Public URLs only, **no redirects**, no local files |
| No search, no list-children | Content is read by key only. Capture keys from create responses |
| No application or hostname tools | Site setup stays in code or admin UI |
| Fresh database | Root has only `Everyone: Read`. Give `CmsAdmins` and `CmsEditors` rights; blueprints were invisible until the blueprint container got the same rights as Root |
| Required properties | Validated on create, so send them in the create call |
| Local sign-in | Opti ID works locally only on `https://localhost:5000` (or ports 5096, 6921, 7595) |

## Governance

Everything an agent writes is a normal CMS version, so drafts, approval workflows and the waste basket apply. The author's starting rule for production: **the agent creates drafts, a human publishes.** Treat content-model tools (create or delete a content type) under a stricter policy than page edits, and expose `/mcp` only where needed.

## Sources

- [Michał Mitas — CMS 13 MCP Server: Why It's a Real Game Changer](https://www.michalmitas.com/blog/optimizely/cms13/cms13-mcp-game-changer) *(2026-12-11)*
