# Account Provisioning for a Carrier's Telephony Platform

> I built this service twice: this case covers the first version (Node.js + TypeScript). I later refactored it into Java + Spring Boot with the same API and 0 behavior differences: see [vonex-account-provisioning-java](https://github.com/paulolebtag/vonex-account-provisioning-java).

**Vonex Telecom · 2026 · In production since December 2026**
Product owner · Process analyst · Product designer · Developer (with Claude Code)

> This is a case study. The code lives in private repositories owned by Vonex Telecom. This repository documents my contribution with numbers, process and screenshots, with no source code.

## Summary

Every new customer account at Vonex Telecom had to be typed by hand, screen by screen, into the carrier's telephony platform: about **160 records per customer**. I took the project from the first interview to production. I ran discovery with the implementation team, wrote the functional vision and the technical decision document that leadership used to choose the approach, mapped the manual process from screen recordings, and designed and built the system with Claude Code. It is **one validated form** on top of the platform's **SOAP API**, with an **audit ledger** and a **read-back of every write**. Batch writing then cut setup time by about **90%**.

## The problem

- Each new billing account was set up **100% by hand** on each telephony platform, retyping the same fields on every cluster.
- One example measured from a recording: a single SIP account meant **15 records across 11 screens**, about **12 minutes** of hands-on work on one platform.
- A full customer setup is **~160 records** (around 10 account records plus ~151 tariffs).
- The platform has **no real transaction**. A failure halfway left a half-created account, and the old integration already left records incomplete, so analysts had to check and fix everything.

## How I mapped it

- **Discovery:** interviews with the implementation team, a functional vision, and a technical decision document comparing **API vs. RPA**. Leadership chose "API first" based on it.
- **Video-to-process mapping:** I mapped the manual setup **frame by frame from screen recordings**, then a second round of **17 new videos covering 63 activities**. I built Claude Code skills and agents to do this mapping at scale.
- **One spec per flow:** every flow became a document with a flowchart, the field mapping and open questions for the business team. The backlog closed at **63 of 63** activities.
- **Flows covered:** outbound SIP (11 variations), toll-free (0800) and 40XX, across **5 platform clusters** served by the same API.

## What I built

- **One form instead of ~160 manual entries.** The analyst picks a flow and a platform, fills the form once, and the system does the rest. The UI is built on the company's design system (React 19 + Vite).
- **Validate before writing.** *Simulate* and *Check* only read: they match every field against the platform's tables, block duplicates and validate each step before anything is written. The rule I designed for: **refusing is acceptable; writing wrong is not.**
- **SOAP integration.** A custom SOAP/XML client reads each platform's table structure live and writes record by record.
- **Audit ledger + read-back.** Every step is logged in PostgreSQL and only turns "ok" after the record is **read back and matches** what was sent. A lost response becomes "ambiguous" and is looked up before retrying, so nothing is written twice.
- **Resume and Undo.** A failed setup can resume without duplicates, or be undone where permissions allow.
- **Batch writes.** After measuring the first production run, I added configurable batch writing for tariffs. It re-reads before resending, keeps one audit line per record, and can fall back to one-by-one through configuration.
- **Production by configuration.** Each platform is a config entry (environment, write and undo permissions). The production user has no delete permission, and the UI asks for confirmation in red before writing to production.
- **Sign-in and audit history.** Login with the company's existing credentials, an allow-list of users, and an audit history grouped by setup.
- **Quality.** Offline tests against a **fake platform loaded with real staging metadata**, plus adversarial review: **208 tests, 0 failures**. Merges to `main` run the tests and deploy through CI.

## Results

| Result | Number |
|---|---|
| Customer setup time | **~90% less** |
| Writing 151 tariffs (staging, two platforms) | **129 s → 13.7 s** (−89%) · **142 s → 13.2 s** (−91%) |
| Checking 151 tariffs before writing | **3 min 8 s → ~1.5 s** |
| Records per customer handled by one form | **~160** |
| Process mapped | **17 videos, 63 activities**, 63/63 delivered |
| Flows in the form | **11 SIP variations + 0800 + 40XX** on **5 platforms** |
| Automated tests | **208, 0 failures** |

## Evidence from the private repositories

Counts taken from the GitHub API on 2026-12-19.

| Repository (private) | My commits | My pull requests | Period |
|---|---|---|---|
| Provisioning service (Node.js + TypeScript + React) | **76 of 78** | **21** (19 merged) | Oct 19 – Dec 17, 2026 |
| Java refactor of the same service (Spring Boot), [see the case](https://github.com/paulolebtag/vonex-account-provisioning-java) | **68 of 70** (38 code + 30 merges) | **32** (32 merged) | Dec 14 – Dec 18, 2026 |
| CI runs on `main` (GitHub Actions) | 71 runs (67 passed) · 68 runs (67 passed) | | |

A few representative pull requests (translated from Portuguese):

- Production per platform, own login and audit history
- Audit history grouped by setup, with a drill-down of its records
- Sign-in with the company's existing credentials and an allow-list of users
- Writes tariffs in batches (several rows per call)
- Tariffs: the whole group in one call (auto mode)
- Settings tab, environment tabs in Flows, and a detailed view of each setup
- Collapsible side menu that opens over the content on hover
- Flows: filter by platform and a deploy log
- Golden master for the Java migration: catalog, compatibility and standard tables
- Java refactor: staging check of 18 flows with real writes, 0 differences

## Screenshots from the private repository

Taken from GitHub while signed in. The organization name, internal platform names and other people are masked (▇▇▇).

**My pull requests in the private repository**

![My pull requests in the private repository](images/pull-requests.png)

**CI runs (GitHub Actions) for each merge**

![CI runs (GitHub Actions) for each merge](images/ci-runs.png)

## Stack

TypeScript · Node.js 24 · React 19 · Vite · SOAP/XML · PostgreSQL · Docker · Kubernetes · Argo CD · GitHub Actions · Java + Spring Boot (refactor) · Claude Code (agents and skills for process mapping, building and review)

---

Code is private and owned by Vonex Telecom; this repository documents my contribution. — Paulo Lebtag · [paulo.lebtag.com](https://paulo.lebtag.com) · [linkedin.com/in/paulolebtag](https://linkedin.com/in/paulolebtag)
