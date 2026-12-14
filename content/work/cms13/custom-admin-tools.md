---
title: Building Custom Admin Tools in CMS 13
tags:
  - optimizely
  - cms
  - csharp
  - admin
---

CMS 13 (and late CMS 12) uses `MenuProvider` as the standard pattern for adding custom tools to the admin interface. The old `GuiPlugin` attribute approach is gone.

## The Three-Layer Pattern

Any custom admin tool follows the same structure:

| Layer | Responsibility |
|---|---|
| `MenuProvider` | Registers the tool in the admin navigation menu |
| Controller | Handles HTTP requests, enforces auth |
| Service | Contains the actual business logic |

## Security Requirements

Always restrict custom admin controllers with the CMS admin policy:

```csharp
[Authorize(Policy = CmsPolicyNames.CmsAdmin)]
```

Add antiforgery tokens on any form submissions to prevent CSRF.

## Checking Asset References

When building tools that touch content (e.g. finding unused assets), you need to check both reference systems — assets can be linked through either:

1. **Typed properties** — `GetReferencesToContent()` for `ContentReference` and `ContentArea` properties
2. **Rich text links** — `SoftLinkRepository.Load()` for links embedded in XhtmlString fields

Missing either one will give you false positives.

## Soft Delete, Not Hard Delete

Always use `MoveToWastebasket()` instead of permanent deletion. Editors will thank you when they need to recover something.

```csharp
_contentRepository.MoveToWastebasket(contentReference, "Unused asset cleanup");
```

## Platform Navigation

Use `Html.CreatePlatformNavigationMenu()` in your views to keep the standard CMS chrome around your tool. It maintains editor context and feels native.

## Example: environment badge in the edit toolbar

A small way to extend the CMS UI without a frontend build, shown on CMS 13.7.1 by Pär Wissmark (2026-12-02): three parts, no extra packages.

| Part | What |
|---|---|
| Endpoint | Controller returning `IHostEnvironment.EnvironmentName` and the version of `typeof(ContentData).Assembly`, guarded by `[Authorize(Policy = CmsPolicyNames.CmsEdit)]` and `[ResponseCache(NoStore = true)]` |
| Registration | `module.config` `clientResources` entries (`epi-resource.head` for CSS, `epi-resource.body` for JS) pointing at files under `wwwroot/ClientResources` |
| UI | JS waits (`MutationObserver`, 5 s timeout) for `#epi-navigation-root > #opti-actions-panel`, then inserts a colour-coded `<span>` before it |

- Use `textContent`, not `innerHTML`, for the label; skip the preview frame (`window.self !== window.top`).
- 🟠 **Placement depends on the toolbar's DOM structure, not an extension point.** A future CMS release may break the selector, so re-check after upgrades.
- Every deployment sharing one ASP.NET Core environment name shows the same label.

## Sources

- [Daniel Ovaska — Creating an Admin Tool for Unused Assets](https://world.optimizely.com/blogs/Daniel-Ovaska/) *(Apr 2026)*
- [Pär Wissmark — Which environment am I in? Adding an environment badge to Optimizely CMS 13](http://parwissmark.wordpress.com/?p=507) *(2026-12-02)*
