---
title: "Onboarding — Matt"
tags:
  - onboarding
  - optimizely
  - cms
  - jaxon
---

Welcome to Jaxon, Matt. This is your path from **"new to Optimizely"** to **"can pick up a CMS 13 upgrade ticket on any of our clients"**. It's built on the general [[work/onboarding|New Developer Onboarding]] page, with an extra Week 0 for Optimizely basics and a tour of every client.

| Week | Goal | Where |
|---|---|---|
| 0 | How Optimizely CMS works at all | This page, then the official docs |
| 1 | What CMS 13 changed | [[work/onboarding#week-1--platform-and-vocabulary\|General onboarding, Week 1]] |
| 2 | How we run an upgrade | [[work/onboarding#week-2--how-an-upgrade-actually-runs\|General onboarding, Week 2]] |
| 3 | Our clients and what makes each one different | [[#week-3--client-tour\|Client tour]] below |

> [!tip] Every client codebase you'll open still starts on CMS 12
> Most of our work is moving them to CMS 13. So the basics come first, then what CMS 13 changes, because you'll be reading CMS 12 code and writing CMS 13 code.

---

## Week 0 — Optimizely CMS basics

The wiki doesn't cover these, because it assumes you already know them. Use the official sources:

- **Optimizely developer docs, CMS section:** <https://docs.developers.optimizely.com/content-management-system/docs>
- **Optimizely Academy** (free courses): <https://academy.optimizely.com>

### Build the Alloy sample site

Alloy is Optimizely's sample site. Building one is the fastest way to see every concept below in real code. Run this from a folder **outside any git repo**, such as `C:\dev`:

```bash
dotnet new install EPiServer.Templates
dotnet new epi-alloy-mvc --name AlloyPlayground -o AlloyPlayground
```

`-o` matters. Without it, the template writes into the current folder and tries to overwrite whatever `.gitignore` and `README.md` are already there.

The template generates a **CMS 13** site (`EPiServer.CMS` 13.5.0 on `net10.0`), so you'll be learning the basics on the new version. It uses SQL Server Express LocalDB and local ASP.NET Identity logins, so you don't need an Opti ID account. Follow the generated `README.md` for the database step. When you can log in at `/ui/cms`, create a page, and see it render, Week 0 is done.

*Verified 2026-12-07 against `EPiServer.Templates` 2.1.0. Re-check what a newer template targets with `grep -E "TargetFramework|EPiServer.CMS\"" AlloyPlayground/AlloyPlayground.csproj`.*

> [!note] The client code you'll read is CMS 12
> The basics below are the same in both versions. The differences are in the namespaces, the startup code, and the `/episerver/cms` → `/ui/cms` editor URL — which is exactly what Weeks 1 and 2 cover.

### The concepts to learn

| Concept | What it is | Where you'll see it in client code |
|---|---|---|
| **Content type** | A C# class that defines an editable thing: a page (`PageData`), a block (`BlockData`), or a file (`MediaData`) | `Models/Pages/*.cs`, `Models/Blocks/*.cs` |
| **Property** | A field on a content type that editors fill in, like `XhtmlString` for rich text or `ContentArea` for a drop zone | `public virtual string Heading { get; set; }` |
| **`ContentReference`** | The ID that points at a piece of content | Passed around everywhere |
| **`IContentLoader`** | Read content by reference (cached) | Controllers, view components, services |
| **`IContentRepository`** | Read and also save, publish, or delete content | Scheduled jobs, import code |
| **Block and `ContentArea`** | Reusable chunks of content that editors drop into an area on a page | Most page layouts |
| **Rendering** | A controller or view component per content type picks the Razor view | `Controllers/`, `Views/` |
| **Versions and publishing** | Every save is a version. Only the published one is public | Editor UI |
| **Languages** | The same content in several languages, with fallback rules | Oxy (Spanish), translations work |
| **Scheduled job** | A background task an admin runs or schedules from the CMS | `ScheduledJobs/*.cs` |
| **Startup and initialization** | Dependency injection setup in `Startup.cs`, plus `IInitializableModule` hooks | Where most upgrade breakages surface |
| **DXP** | Optimizely's Azure hosting: Integration → Preproduction → Production | Every client |

### Check yourself

You're ready for Week 1 when you can answer these without looking:

1. What's the difference between a page type and a block type?
2. When would you use `IContentRepository` instead of `IContentLoader`?
3. An editor saved a change but the public site doesn't show it. What are two likely reasons?
4. What are the three DXP environments, and which one do developers deploy to directly?

---

## Week 1 and Week 2

Follow [[work/onboarding|New Developer Onboarding]] from Week 1. It's in reading order. The [[work/cms13/cms13-flashcards|CMS 13 Flashcards]] are worth ten minutes a day starting now.

---

## Week 3 — Client tour

You'll work across all of them, so read every client page once. For each one, find out what makes it different from a standard upgrade.

| Client | Status | What makes it different | Read |
|---|---|---|---|
| **OxyChem** | 🟢 Live on CMS 13 since 2026-09-18 | **Our reference implementation.** When unsure how to do something on CMS 13, look at how OxyChem did it | [[work/clients/oxychem/index\|Overview]], [[work/clients/oxychem/cms13-uat\|UAT]], [[work/clients/oxychem/visual-builder-poc\|Visual Builder POC]] |
| **Oxy (oxy.com)** | Staying on CMS 12 for now | A separate engagement from OxyChem. Spanish (`es-CL`) expansion and automated translation | [[work/clients/oxy/index\|Overview]], [[work/clients/oxy/automated-translation\|Automated translation]] |
| **VHB** | 🔵 Upgrading | Search & Navigation (`EPiServer.Find`) → Graph is the big workstream | [[work/clients/vhb/index\|Overview]], [[work/cms13/search-to-graph\|Search → Graph]] |
| **Cambro** | 🔵 Upgrading | Two search stacks, Find and NEST/Elasticsearch | [[work/clients/cambro/index\|Overview]] |
| **Christie** | Assessed 2026-11-19 | The most complex one: CMS 12 → 13 **plus Commerce 14 → 15**, 67 page types | [[work/clients/christie/index\|Overview]], [[work/cms13/upgrade-estimating\|Estimating]] |

*Statuses as of 2026-12-07.* The client pages hold the current state.

---

## Checklist

- [ ] Accounts set up: repos, Jira, Azure DevOps (for Oxy), DXP portal, 1Password — ask Eduardo
- [ ] Alloy site running locally
- [ ] Week 0 self-check answered
- [ ] Weeks 1 and 2 of [[work/onboarding|New Developer Onboarding]] read
- [ ] Every client page read
- [ ] Claude Code installed, and [[work/cms13/ai-assisted-upgrade|AI-Assisted Upgrades]] read
- [ ] First ticket picked up with Eduardo
- [ ] First fix or addition made to this wiki

## Ask Eduardo, not the wiki

Access, credentials, which ticket comes first, and anything where a wiki page and the code disagree. **Never put a secret, connection string or internal URL on a page here — the site is public.**
