---
title: "Onboarding — Matt"
tags:
  - onboarding
  - optimizely
  - cms
  - jaxon
---

Welcome to Jaxon, Matt. You're joining as a **manager**, so this page skips the coding path in [[work/onboarding|New Developer Onboarding]]. The goal is to know the tech stack, the clients, and how the work runs well enough to **follow a standup, read a ticket, and ask the right questions in a client call**.

| Week | Goal | Where |
|---|---|---|
| 1 | The tech stack and the vocabulary | [[#the-stack-in-one-page\|The stack]] and [[#vocabulary-youll-hear\|Vocabulary]] below |
| 2 | How an upgrade runs, and what makes it slip | [[#how-an-upgrade-runs\|How an upgrade runs]] below |
| 3 | Our clients and what makes each one different | [[#client-tour\|Client tour]] below |

> [!tip] One sentence that explains most of the work
> Every client we have is on **Optimizely CMS 12**, and most of our work is **upgrading them to CMS 13**. OxyChem is the first one done.

---

## The stack in one page

| Layer | What it is | Why it matters to you |
|---|---|---|
| **Optimizely CMS** | The content management system. Editors build and publish pages in a web UI; developers define what can be edited in C# | Our core product. Version 12 → 13 is the main project type |
| **.NET** | Microsoft's framework the CMS runs on. CMS 13 requires **.NET 10** | A client still on an older .NET has a bigger upgrade |
| **DXP** | Optimizely's hosting, on Azure. Three environments: **Integration** → **Preproduction** → **Production** | Developers deploy to Integration; promotions to Preproduction and Production are planned events |
| **Optimizely Graph** | The new search and content-delivery service. **Required on CMS 13** | Replaces Search & Navigation (`EPiServer.Find`), which is usually the biggest piece of an upgrade |
| **Opti ID** | Optimizely's single sign-on for editors and admins | Access requests and editor logins go through it |
| **Commerce** | Optimizely's e-commerce add-on (catalogs, carts, orders) | Only Christie uses it. Doubles the upgrade scope |
| **Visual Builder** | CMS 13's drag-and-drop page editor | A selling point of CMS 13. OxyChem has a proof of concept |
| **Opal** | Optimizely's AI assistant inside the CMS | Clients will ask about it |

For the longer version, read [[work/cms13/what-is-cms13|What is CMS 13?]]. It's written for developers, but the first half is a plain overview.

---

## Vocabulary you'll hear

| Term | Plain meaning |
|---|---|
| **Page type / block type** | A template for a kind of page, or a reusable chunk editors drop onto pages. The count of these is a rough size measure of a site |
| **Content area** | A drop zone on a page where editors place blocks |
| **Publish** | Every save is a draft version; only the published version is public |
| **Scheduled job** | A background task an admin runs or schedules from the CMS, like an import or a cleanup |
| **Find / S&N** | Search & Navigation, the old search service that CMS 13 removes |
| **Integration / Prepro / Prod** | The three DXP environments, in promotion order |
| **Promotion** | Moving a tested build from one DXP environment to the next. A deploy cycle runs 20–40 minutes, so a failed one costs real time. Plan promotions; don't squeeze them in |
| **Content sync** | Copying the database and media from Production down to a lower environment, so testing uses real content |
| **UAT** | User acceptance testing: the client checks the upgraded site before go-live |
| **Add-on** | A third-party or Optimizely package installed into the CMS. One with no CMS 13 version is a blocker |

---

## How an upgrade runs

Every client follows the same four phases. The detail is in [[work/cms13/upgrade-accelerator|CMS 13 Upgrade Accelerator]]; you only need the shape.

| Phase | What happens | What can go wrong |
|---|---|---|
| **1. Discovery** | Audit the code: search usage, add-ons, custom code, .NET version | An add-on with no CMS 13 version turns up late |
| **2. Planning** | Estimate per workstream, agree scope with the client | Search (Find → Graph) is underestimated |
| **3. Execution** | Developers make the code changes, with Claude Code doing much of the mechanical work | Bugs that compile cleanly and only show in testing |
| **4. QA and go-live** | Test on Integration, promote to Preproduction for UAT, then Production | Content or configuration that differs between environments |

> [!warning] What actually makes upgrades slip
> Not the compile errors — those are fast. It's the things that **compile and run without errors but behave wrong**: search returning nothing, a feature quietly switched off, a list that loads empty. That's why the QA phase is long. [[work/cms13/post-upgrade-gotchas|Post-Upgrade Gotchas]] has real examples, and the intro of each section is readable without the code.

For how we size the work, read [[work/cms13/upgrade-estimating|Estimating a CMS 13 Upgrade]]. **Hour figures stay in the assessment documents, not on the wiki**, because the site is public.

---

## Client tour

Read each client page once. For each one, find out what makes it different from a standard upgrade.

| Client | Status | What makes it different | Read |
|---|---|---|---|
| **OxyChem** | 🟢 Live on CMS 13 since 2026-09-18 | **Our reference implementation.** Proof the process works | [[work/clients/oxychem/index\|Overview]], [[work/clients/oxychem/cms13-uat\|UAT]], [[work/clients/oxychem/visual-builder-poc\|Visual Builder POC]] |
| **Oxy (oxy.com)** | Staying on CMS 12 for now | A separate engagement from OxyChem. Spanish (`es-CL`) expansion and automated translation | [[work/clients/oxy/index\|Overview]], [[work/clients/oxy/automated-translation\|Automated translation]] |
| **VHB** | 🔵 Upgrading | Search & Navigation → Graph is the big workstream | [[work/clients/vhb/index\|Overview]] |
| **Cambro** | 🔵 Upgrading | Two search stacks, Find and Elasticsearch | [[work/clients/cambro/index\|Overview]] |
| **Christie** | Assessed 2026-11-19 | The largest: CMS 12 → 13 **plus Commerce 14 → 15**, 67 page types | [[work/clients/christie/index\|Overview]] |

*Statuses as of 2026-12-07.* The client pages hold the current state.

### Where each client's work is tracked

| Client | Board |
|---|---|
| OxyChem | Jira `OX` |
| VHB | Jira `VHBK` |
| Cambro | Jira `CAMI` |
| Oxy (oxy.com) | Azure DevOps `oxycorp/oog-dwp-dwo-episerver` |

---

## Optional: see the CMS hands-on

Not required, but half an hour clicking around an editor makes client conversations easier. Ask Eduardo for an editor login on a client's Integration environment, then create a page, add a block, and publish it. If you'd rather run a sample site locally, the Alloy steps are in the Optimizely docs: <https://docs.developers.optimizely.com/content-management-system/docs>.

[[work/cms13/cms13-demo-guide|CMS 13 Demo Runbook]] shows what we demo to colleagues and clients.

---

## Checklist

- [ ] Accounts set up: Jira, Azure DevOps (for Oxy), DXP portal, 1Password — ask Eduardo
- [ ] Stack and vocabulary tables read
- [ ] [[work/cms13/what-is-cms13|What is CMS 13?]] read
- [ ] How an upgrade runs, plus [[work/cms13/upgrade-estimating|Estimating]] read
- [ ] Every client page read
- [ ] Sat in on a standup and a client call for each active client

## Ask Eduardo, not the wiki

Access, credentials, hour figures, client contacts, and anything where a wiki page seems out of date. **Never put a secret, connection string or internal URL on a page here — the site is public.**
