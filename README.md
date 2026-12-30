# Pi from Basics to Practice - Code Listings

## 📖 Buy the Book · 购买本书

This repository is the companion code for the book. All editions & purchase links: **[https://author.xiangru.uk/books/pi](https://author.xiangru.uk/books/pi)**

- Kindle（繁體中文）: https://www.amazon.com/dp/B0HNN6NKXX

English | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## About This Book

"Pi from Basics to Practice" is a tutorial book on terminal AI coding agents, written against the frozen Pi 1.0.2 release and aimed at engineering practice: using Pi (the pi CLI), an MIT-licensed, model-agnostic tool, as its vehicle, it follows the complete ladder of "use the tool → modify the tool → embed the tool" — from installation and a first run to TypeScript extension development and packages distribution, then to embedding in your own systems and CI via CLI / JSON event stream / RPC / SDK, and finally to a project practice finale on two real Next.js 15 full-stack repositories at frozen tags. The main text covers only stable concepts (agent loop, session tree, extension model, SDK contract); changeable installation commands and UI details are gathered in the appendix with a note that they are "as of the frozen Pi version."

The book has 36 chapters in six volumes: Volume 1, Getting Started — Driving a Terminal Agent for the First Time (mental model and model selection); Volume 2, Daily Use — Making Pi Your Main Tool (interaction, prompts, and sessions: three skills plus two rounds of hands-on practice); Volume 3, Customization — From Use to Modification (building your own extension packages and distributing them); Volume 4, Automation — From Command Line to Embedded (two programmatic channels, scripting and embedding, plus the unattended security boundary); Volume 5, Project Practice I — Full-Stack Slices of a SaaS Identity Platform (contract-first six-layer slices: contract → data → server → frontend → tests → deployment); Volume 6, Project Practice II — Tackling a Lab Management System (feature slices, cross-repository collaboration, defect resolution, performance observation, closing with a two-repository retrospective and workflow). The 17 hands-on chapters account for 47% of the book. You do not necessarily need to have used Pi: a foundation in any programming language and familiarity with the command line are enough to start; developers already using other AI coding tools can jump in via the comparison of the three tool categories in Chapter 1.

## What Makes This Book Different

**First, an open, model-agnostic main line that keeps you out of vendor lock-in.** Pi is MIT-licensed and can be explained at the source-code level; subscriptions, API keys, and local models all work, with 15+ model providers to switch between freely, so the manuscript is not driven by any single vendor's product release cadence.

**Second, the full "use → modify → embed" ladder in one pass.** From daily use to TypeScript extension development and packages distribution, then to embedding into production and CI pipelines through four channels — CLI, JSON event stream, RPC, and SDK — with no stopping at "knowing how to use it."

**Third, two real case repositories run through the book — the destination is not a toy demo.** The 17 chapters in the second half carry out contract-first slices, deployment, and cross-repository problem-solving on two Next.js 15 full-stack repositories at frozen tags; every chapter's deliverable lands on verifiable ports and build tests, and you can clone and run.

**Fourth, security is taught as discipline, with two defense lines in dedicated chapters.** Pi runs with host privileges and provides no sandbox — Chapter 10 establishes the interactive trust mechanism and dangerous-command interception, and Chapter 19 establishes the least-privilege boundary for unattended operation, training three disciplines from day one: trust confirmation, dangerous-command interception, and least-privilege automation.

**Fifth, general principles as a safety net — your study is not wasted if you switch tools.** The opening gives a selection comparison for terminal agents (the boundaries among agents, completion tools, and chat assistants), so even if you ultimately choose something other than Pi, you take away a complete engineering methodology for terminal AI.

**Sixth, every chapter is deliverable-oriented, with traceable frozen-version details.** The standard for finishing is not "having read it" but achieving each end-of-chapter deliverable item by item; the book is anchored to the frozen Pi 1.0.2 release and the frozen tags of both repositories, and each chapter's code and commands note their source repository and version baseline — runnable, testable, traceable.

## Case Repositories

| Repository | Description |
| :--- | :--- |
| lab-management-system-nextjs @ v0.3.87-20261004 | Lab management system built on Next.js 15 + TypeScript (dev port 5201), the Volume 6 end-to-end project: feature slices, schema change chains, appointment module linked with resource management, cross-repository collaboration, complex defect resolution, slow-query performance observation, and engineering consolidation |
| saas-identity-platform-nextjs @ v0.7.70-20261004 | SaaS multi-tenant multi-app identity platform built on Next.js 15 / App Router + TypeScript (port 5101), the Volume 5 end-to-end project: contract-first six-layer full-stack slices — openapi contract changes and client generation, drizzle data layer, server endpoints, react-query frontend integration, testing and cross-review defense line, deployment and smoke verification |

> The companion case repositories are real, stand-alone runnable projects, each released with a frozen tag and anchored to the book's chapters; clone, check out the matching tag, and follow along chapter by chapter. Repository URLs are published in the book's companion resources.

## About the Code Listings

All code listings in this book are collected in this directory, corresponding to the "代码清单 N-M" (Listing N-M) caption blocks in the manuscript.

### Environment

```bash
# Install Pi itself (Node.js >= 22.19; all hands-on verification in the book is anchored to Pi 1.0.2, and Chapter 2 includes a dedicated platform-adaptation section)
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi --version
# Three ways to connect a model: subscription / API key / local model (see Chapter 4 for 15+ provider integrations and selection)
# Environment requirements for the case volumes (Chapters 20-36): Node.js, Git, PostgreSQL
node --version
git --version
psql --version
# Clone the two case repositories and check out the frozen tags (repository URLs are published in the book's companion resources)
cd saas-identity-platform-nextjs
git checkout v0.7.70-20261004
npm ci
npm run dev
# Open http://localhost:5101 in the browser (lab-management-system-nextjs uses 5201)
```

### Directory Structure

```
src/
├── 代码清单1-* … 代码清单33-*   # Chapters 1-33, 49 listing files in total (named 「代码清单N-M_ 描述.扩展名」, i.e. ListingN-M_description.ext)
└── extracted_code_manifest.json   # Index of all listings (title/lang/chapter_file/line/extracted_file/source)
```
