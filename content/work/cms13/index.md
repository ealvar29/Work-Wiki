---
title: Optimizely CMS 13
tags:
  - optimizely
  - cms
  - dotnet
---

Optimizely CMS 13 is the latest major version of the Optimizely Content Management System (formerly Episerver). It targets .NET 10 and introduces significant architectural changes over CMS 12.

> [!warning] Check a page's date before trusting it — this section spans June to November 2026
> **2026-09-18 is the line that matters.** That is when [[work/clients/oxychem/index|OxyChem]] went live on CMS 13. Pages written before it are pre-production theory; pages after it are field evidence. Several pages below are still on the theory side and are known to be wrong or overtaken:
>
> | Page | Last updated | Known problem |
> |---|---|---|
> | [[cms13-demo-guide\|Demo Runbook]] | 2026-07-29 | States **"Opti ID is mandatory"** — **disputed.** `EPiServer.Cms.UI.AspNetIdentity` **13.4.1** still ships `AddCmsAspNetIdentity` on net10.0 (CAMI-791, assembly-verified). Graph-mandatory is correct; Opti-ID-mandatory is not established. |
> | [[cms12-to-cms13-case-study\|CMS 12 → 13 Case Study]] | 2026-06-23 | Pre-go-live. Cited as READ FIRST by client spikes; verify anything load-bearing. |
> | [[upgrading-from-cms12\|Upgrading from CMS 12]] | 2026-06-23 | Pre-go-live. |
> | [[upgrade-checklist\|Upgrade Checklist]] | 2026-07-29 | Pre-go-live. |
> | [[search-to-graph\|Search → Graph Migration]] | 2026-08-14 | Pre-go-live, but OxyChem's Find→Graph is now **complete** — reconcile against what shipped. |
>
> ✅ Re-verified **2026-11-03**: [[dotnet-compatibility|.NET Compatibility]] (its .NET 8 recommendation was **withdrawn**), [[work/clients/oxy/index|oxy.com]].
>
> 🟠 **Open gap (2026-11-05):** VHBK-499 cites an OxyChem **"C15 to C37 agent-editability conversion pattern"** — it is **referenced but not documented anywhere in this wiki**. Don't cite it as a known pattern until someone writes it up.
>
> **Three clones of this wiki exist on disk.** Only `Work-Wiki` is real. A `work/cms13` folder with ~11 pages instead of ~43 is a stale copy — check the page count before reading.

## Key Changes from CMS 12

- Built on **.NET 10**
- **Optimizely Graph** replaces Search & Navigation (mandatory)
- **Visual Builder** is the new default editing experience
- **Applications model** replaces SiteDefinition
- **Opti ID** for SSO, MFA, and DAM integration
- **REST API v1** — production-stable, backward-compatible management API

## Start Here

- [[cms13-refresher|CMS 13 Refresher — Crash Course]] — the from-scratch confidence-builder: mental model, what changed, how upgrades run, deployment gotchas, and a self-test
- [[cms13-flashcards|CMS 13 Flashcards]] — click-to-flip active-recall cards for daily bite-size study
- [[cms13-demo-guide|CMS 13 Demo Runbook]] — presenter's script for a live demo: CMS 12→13 talk track + click-by-click sequence (Visual Builder, Blueprints, Opal, Graph) with timeboxes and fallbacks
- [[world-tour-2026-briefing|CMS 13 World Tour 2026 — Team Briefing]] — distilled takeaways from the May 2026 accreditation event: upgrade path, new features, gotchas, deployment models
- [[upgrade-accelerator|CMS 13 Upgrade Accelerator]] — phase-by-phase workflow, client readiness checklist, Claude branch setup, go/no-go criteria
- [[world-tour-2026|CMS 13 World Tour 2026 Notes]] — full technical accreditation notes: Visual Builder, Opal, Graph, OCP, DAM, upgrade path, breaking changes

## Platform Fundamentals

- [[what-is-cms13|What is CMS 13?]]
- [[dotnet-compatibility|.NET Compatibility]]
- [[visual-builder|Visual Builder]] — and for adopting the authoring model on an upgraded MVC site, the worked example: [[work/clients/oxychem/visual-builder-poc|OxyChem Visual Builder POC]]
- [[astro-visual-builder|Visual Builder with Astro (no Next.js)]] — what a framework-neutral front end has to rebuild, plus a Next.js → Astro strangler experiment
- [[applications-model|Applications Model]] — replaces SiteDefinition

## Upgrading

- [[upgrading-from-cms12|Upgrading from CMS 12]]
- [[upgrade-checklist|Upgrade Checklist]] — consolidated step-by-step
- [[upgrade-estimating|Estimating a CMS 13 Upgrade]] — relative sizing across Cambro, OxyChem and Christie, the grep signals that drive hours, a workstream template, and the hidden costs that compile cleanly
- [[upgrade-test-plan|Integration Test Plan]] — the "is it done?" acceptance gate: smoke gate + 12 test areas with Jaxon/client owner split, severity classes, and a sign-off record to run on Integration before promoting
- [[breaking-changes|Breaking Changes]] — full catalog
- [[ivalidate-breaking-change|Breaking Change: IValidate\<T\>]] — validators no longer auto-discovered, must register via `AddCmsValidator<T>()`
- [[validator-registration-audit|Validator Registration Audit]] — the field version of that fix: finding every validator, which `*Validator.cs` files do NOT belong in `AddCmsValidator<T>()`, why you triage severity before switching them all on, and the null-deref that sat undetected in dark code
- [[post-upgrade-gotchas|Post-Upgrade Gotchas]] — 14 real gotchas from the field: namespace cascades, Find extensions, Geta scanner crash + stale-DB-job crash, cookie policy, AutoMapper null ref, Graph SDK package rename + dual DI registration, and more
- [[path-scoped-guards|Breaking Change: Path-Scoped Guards Go Dead]] — the editor moved `/EPiServer` → `/ui/cms`, so any guard scoped on that literal still compiles, still registers and **never fires again**. No compiler error, no log line. Already live on one of our CMS 13 production sites; includes the audit procedure and the scope-on-routing-state fix
- [[extension-migration|Migrating a CMS Extension]] — upgrading reusable packages and add-ons to CMS 13
- [[forms-cms13|Optimizely Forms on CMS 13]] — custom element blocks must emit `ElementName`, not the Guid, or forms fail silently; **`EPiServer.Forms.Samples 5.0.0` shipped 2026-10-20**, so reCAPTCHA, hCaptcha, date and address elements are back (delete any GUID-reclaim stubs before installing); reclaiming orphaned element content by ContentTypeGUID
- [[multisite-plugin-cms13|Multi-Site Plugin v2]] — display name → normalized app identity breaking change
- [[cms12-to-cms13-case-study|CMS 12 → 13 Case Study]] — real-world walkthrough, Find→Graph patterns, NuGet pitfalls
- [[ai-assisted-upgrade|AI-Assisted Upgrades]] — using Claude Code to speed up migration; see also [[upgrade-assistant-mcp|Upgrade Assistant MCP]] in Jaxon Tools
- [[agent-quickstart|AI Agent Quickstart]] — one-stop brief for AI agents starting a CMS 12 → 13 upgrade: phases, ordered steps, gotcha list, vendor-blocked items, verification checklist
- [[cms13-technical-qa|CMS 13 Technical Q&A]] — upgrade paths, Graph, DAM, Opal, Commerce 15, frontend options

## APIs & Development

- [[graph-vs-search-navigation|Graph vs Search & Navigation]] — how Graph works as a system + architectural comparison to retired S&N (start here for the concepts)
- [[graph-sdk|Graph C# SDK]] — replaces Search & Navigation fluent API
- [[search-to-graph|Search & Navigation → Graph Migration]]
- [[cms-rest-api|CMS REST API v1]]
- [[custom-property-editors|Custom Property Editors]] — ES6 modules, no Dojo required
- [[dam-integration|DAM Integration]] — Embedded DAM via External Sources/Graph, asset picker, direct-CDN delivery, video, first-time media migration
- [[responsive-images|Responsive Images]] — why `ImageDescriptor` is the WRONG tool: it re-encodes every variant as PNG and letterbox-pads it. Decompiled proof, the dead-`ScaleMethod` trap, and what to use instead (check your CDN first — it may already be on)
- [[custom-admin-tools|Building Custom Admin Tools]]
- [[removing-unused-properties|Removing Unused Properties]]

## Operations

- [[translations|Translations & Localization]]
- [[opti-id-admin-center|Opti ID & the Admin Center]] — adding projects/instances, granting access, roles, and the Super-Admin invitation deadlock; note the PaaS Portal isn't on Opti ID yet
- [[debugging-dxp|Debugging in DXP]]
- [[optimizely-opal|Optimizely Opal — Install & Troubleshooting]] — the in-editor AI assistant: 2-package install, config, Admin Center connection, the CSP `wss://` gotcha, Graph-indexing dependency, and a field-tested troubleshooting table
- [[cms13-mcp-server|CMS 13 MCP Server]] — `AddCmsMcpServer`, client-secret vs Opti ID auth, the `paas_cms_*` tool list, merge-patch write semantics and the gotchas that cost a day
- [[mark-agent-platform|Mark (Agent Platform) — Opticon 2026 & Mark Desktop]] — Opal → Mark rename and name map, what NY (Sept 1) and London (Oct 13) announced, and Mark Desktop: install, per-user Opti ID enablement, local file/shell tools, and the auto-granting Workspaces caveat
- [[ai-assistant|AI Assistant v4]]
- [[geo-analytics|GEO Analytics]] — AI crawler traffic dashboard; track which AI agents index your site and whether crawls become referrals (PaaS only)

## Quick Reference

- [[cms12-to-cms13-cheatsheet|CMS 12 → 13 Code Cheatsheet]] — before/after patterns, package renames, namespace changes

## Reference

- [[cms13-resources|Resources & Links]]

## Sources to Watch

| Source | URL | What to look for |
|---|---|---|
| Optimizely World | world.optimizely.com | Community Q&A, upgrade guides |
| Optimizely Blog | optimizely.com/blog | Official announcements |
| Official Docs | docs.developers.optimizely.com | API reference, breaking changes |
| LinkedIn | linkedin.com | Posts from Optimizely MVPs and partners |
| GitHub | github.com/episerver | Source code, changelogs, issues |
