---
title: "New Developer Onboarding"
tags:
  - onboarding
  - optimizely
  - cms
  - jaxon
---

Your first two weeks as an Optimizely developer at Jaxon Digital. Most of the work right now is **upgrading clients from CMS 12 to CMS 13**, so this path gets you to the point where you can pick up an upgrade ticket.

> [!warning] Check a page's date before you trust it
> This wiki is a working notebook covering June to December 2026. **OxyChem went live on CMS 13 on 2026-09-18.** Pages written before that date are theory written before go-live, and some of them are known to be out of date. The banner on [[work/cms13/index|the CMS 13 index]] lists which ones. If a page and the compiler disagree, believe the compiler, then tell Eduardo so the page gets fixed.

---

## Week 1 — Platform and vocabulary

Read these in order. Each one assumes you've read the one before.

| # | Page | What you get from it |
|---|---|---|
| 1 | [[work/cms13/cms13-refresher\|CMS 13 Refresher]] | The mental model: **.NET 10 + Optimizely Graph** are mandatory, everything else is optional |
| 2 | [[work/cms13/what-is-cms13\|What is CMS 13?]] | The platform stack and what each product is for |
| 3 | [[work/cms13/applications-model\|Applications Model]] | `SiteDefinition` → Application, the change that touches the most code |
| 4 | [[work/cms13/graph-vs-search-navigation\|Graph vs Search & Navigation]] | Why `EPiServer.Find` is gone and how Graph works instead |
| 5 | [[work/cms13/breaking-changes\|Breaking Changes]] | Skim it. You'll come back to it as a reference |
| 6 | [[work/cms13/cms13-flashcards\|CMS 13 Flashcards]] | Ten minutes a day to make it stick |

## Week 2 — How an upgrade actually runs

| # | Page | What you get from it |
|---|---|---|
| 1 | [[work/cms13/upgrade-accelerator\|CMS 13 Upgrade Accelerator]] | The phase-by-phase workflow we use on every client |
| 2 | [[work/cms13/cms12-to-cms13-cheatsheet\|CMS 12 → 13 Cheatsheet]] | Before/after code for the common swaps. Keep it open while you work |
| 3 | [[work/cms13/post-upgrade-gotchas\|Post-Upgrade Gotchas]] | Real failures from client upgrades, most of which compile cleanly |
| 4 | [[work/cms13/path-scoped-guards\|Path-Scoped Guards Go Dead]] | A good example of the most dangerous kind of bug: no error and no log line |
| 5 | [[work/cms13/deploying-to-dxp\|Deploying to DXP]] | How code gets to Integration, Preproduction and Production |
| 6 | [[work/cms13/debugging-dxp\|Debugging in DXP]] | You can't attach a debugger, so here's what to use instead |
| 7 | [[work/cms13/upgrade-test-plan\|Integration Test Plan]] | What "done" means before we promote |

## Tools we use

- **Claude Code** for upgrade work. Read [[work/cms13/ai-assisted-upgrade|AI-Assisted Upgrades]] first, then [[work/tools/index|Jaxon Tools]] for the Upgrade Assistant MCP and the Client CLAUDE.md Generator.
- [[work/gotchas/index|CMS Gotchas]] covers platform and pipeline breakages that aren't tied to an upgrade.

## Certification

The Optimizely CMS PaaS Core (Developer) exam is the target. Start with the [[work/certification/foundations-study-guide|Foundations Study Guide]].

## Ask Eduardo, not the wiki

The wiki doesn't hold these things, on purpose:

- Access to repos, Jira and Azure DevOps boards, the DXP portal, and 1Password vaults
- Which client and ticket you start on
- Credentials of any kind. **Never put a secret, connection string or internal URL on a page here.**

## Contributing back

When you hit something the wiki gets wrong or doesn't cover, write it up. The rules are in the repo's `CLAUDE.md`. The one that matters most: **any claim about versions, availability or a vendor roadmap carries the date you checked it.**
