# The AI Agent Factory v2 — Claude and ChatGPT 2.0 — first half (part A)

50 pages, extracted 2026-12-18 from the official full-text feed (llms-full.txt). Each page begins with PAGE: and URL:.



================================================================
PAGE: Claude and ChatGPT 2.0
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/overview
================================================================

# Claude and ChatGPT 2.0 (/claude-and-chatgpt-2/overview)

---
type: Document
title: "Claude and ChatGPT 2.0"
description: "The first page of the book: what this section gives you, first for your own work and then as a foundation for Forward Deployed Engineer work, what an AI Worker is, what \"2.0\" means here, and the sections that follow."
status: stable
order: 0.1
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-11T14:40:41Z
chapter: "F00"
part: Front
expert_status: required
objectives: []
word_budget: null
prerequisites: []
build_step: null
artifact: null
field_guides: []
delta_entries: []
concepts: [ "What changed" ]
last_verified: 2026-11-12
review_by: 2026-12-12
sources:
  - id: name
    title: "Video walkthrough of the new Claude desktop app (YouTube, verified 2026-11-05)"
    resource: https://www.youtube.com/watch?v=tM0dwXhOv2o
  - id: cases
    title: "A Century of Cases: Harvard Marks 100th Birthday of the Case Method (Poets&Quants, verified 2026-11-11)"
    resource: https://poetsandquants.com/2022/04/13/a-century-of-cases-harvard-marks-100th-birthday-of-the-case-method/
  - id: finance-agents
    title: "Agents for financial services (Anthropic, May 5, 2026, verified 2026-11-12)"
    resource: https://www.anthropic.com/news/finance-agents
  - id: anthropic-services
    title: "Building a new enterprise AI services company with Blackstone, Hellman & Friedman, and Goldman Sachs (Anthropic, May 4, 2026, verified 2026-11-12)"
    resource: https://www.anthropic.com/news/enterprise-ai-services-company
  - id: openai-deployco
    title: "OpenAI launches the OpenAI Deployment Company (OpenAI, May 11, 2026, verified 2026-11-12)"
    resource: https://openai.com/index/openai-launches-the-deployment-company/
  - id: health
    title: "Introducing OpenAI for Healthcare (OpenAI, January 8, 2026, verified 2026-11-12)"
    resource: https://openai.com/index/openai-for-healthcare/
  - id: research
    title: "Introducing GPT-Rosalind for life sciences research (OpenAI, April 16, 2026, verified 2026-11-12)"
    resource: https://openai.com/index/introducing-gpt-rosalind/
  - id: security
    title: "OpenAI unveils Codex Security to automate code security reviews (Axios, March 6, 2026, verified 2026-11-12)"
    resource: https://www.axios.com/2026/03/06/openai-codex-security-ai-cyber
generated:
  at: 2026-12-11T14:40:41Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*Work better with AI every day, and build the foundation to do this work for clients.*

Welcome to *The AI Agent Factory*. Until now, most people asked an AI a question and read its answer. Now you can hand it a whole job. This book teaches you to do that well.

Handing an AI system a whole job, inside limits you set, is the first step toward an **AI Worker**. You hand it over the way you would hand a job to a skilled coworker. It does the work, and you check what comes back. An AI Worker goes one step further: it holds a role, and does that work again and again. Many people call all of this an AI agent, and the title of this book does too. The [Preface](../preface.md) explains the names.

Here is an example of a whole job: *"Read these 40 invoices, find the ones that do not match the bank statement, and write me a one-page summary."* A limit might be: the AI may read the files, but it may not send any email.

This first section of the book is called *Claude and ChatGPT 2.0*. The "2.0" is this book's nickname for that change, from asking questions to handing over whole jobs. It is not an official product name.[^name]

We start with the new [Claude](https://claude.com/download) and [ChatGPT](https://chatgpt.com/download/) desktop apps, the programs you install on your computer. For both, this book uses the desktop app, not the website or the phone app. We put this section first for a reason: we want you using these apps on real work from your first day. The later parts of the book explain how and why AI Workers work, and teach you to build your own.

## What this section gives you

This section gives you two things.

- **First, for yourself.** You learn to use AI well in your everyday work, as a **knowledge worker**: a person who works with information, such as an accountant, an analyst or a manager.
- **Then, for clients.** You build the foundation to set up this way of working for other people, as a **Forward Deployed Engineer (FDE)**. An FDE goes into a company, finds a real business problem, and builds an AI Worker to solve it, inside clear limits. [From Skills to Income](../from-skills-to-income/overview.md) shows this route and the others.

By the end, you can hand an AI a whole job, set its limits, and check what comes back.

It is one foundation with two uses. The skill is the same. What changes is who the work is for, and how much a mistake costs.

### How do you learn it?

This section ends with four cases. A **case** is the story of one person doing a real job: a goal, some limits, and a decision to make. You decide what you would do. Then you try it in a **lab**, a guided exercise you do yourself, and see whether your decision works. The other pages in this section teach you the features. The cases teach you **judgment**: deciding well when no rule gives you the answer. So do not skip them. Business schools have taught through cases for more than a hundred years, because judgment grows with practice.[^cases]

All four cases follow one person, Nisha. She is an accountant, not an FDE. But in each case her job gets bigger and a mistake costs more. That is the road toward FDE work.

![One foundation, two uses. Nisha's four cases as four steps, climbing from her own work to a client's monthly job, and you do each step with her. Case 1, for herself: two AI tools for her own work. Case 2, for her first client: an AI Worker does a client's job overnight. Case 3, for her firm's clients: three people share one AI Worker. Case 4, for a client, every month: one setup for a client's monthly job. A bracket under the steps marks Case 1 as like your own work and Cases 2 to 4 as like work for clients. Under it, an arrow runs from knowledge work toward FDE work, labelled a mistake costs more at each step. A band at the foot says the skill stays the same: hand over the job, set limits, check the work.](img/one-foundation-two-uses.png)

### What do you need?

A Mac or Windows computer, and free Claude and ChatGPT accounts. You need no programming. The programming comes later in the book. Some of the labs work best on a paid plan. Those labs also give you steps for a free account.

### Why now?

Anthropic makes Claude, and OpenAI makes ChatGPT. Each has started a company whose engineers set up AI for clients,[^anthropic-services] and OpenAI calls its engineers Forward Deployed Engineers.[^openai-deployco] Both also build AI tools for finance,[^finance-agents] health care,[^health] research[^research] and security.[^security] What would it look like in your field?

## In this section

Read these in order. Two of them are optional. For a map of the whole book, see [How to Use This Book](../how-to-use-this-book.md).

- [The New Way of Working](new-way-of-working/overview.md): what has changed, one job from start to finish, and what stays your responsibility. It ends with a practice lab you can do on a free account.
- [Tour of the Apps](tour/overview.md): each feature of both apps, side by side. It is optional. Skim it now, or come back when a page uses a feature.
- [Behind the Screen](behind-the-screen/overview.md): what happens while an AI Worker does a job, and what keeps the job safe.
- [Build Something](build-something/overview.md): how to make documents, slides, sheets and other finished pieces of work in both apps, and where Claude saves them. Do it before the cases.
- [The Architecture](architecture/overview.md): how the apps are built, the evidence behind them, and what a business must add. It is optional and more technical.
- [Case 1: Nisha's AI Team](case-1-nishas-ai-team/overview.md): a case study of an accountant who manages two AI tools to plan a book in one evening, with a lab that takes her method further.
- [Case 2: Nisha's First Client](case-2-nishas-first-client/overview.md): a case study of her first paid job, run with an AI Worker that works overnight, with a lab where you build the same worker.
- [Case 3: Nisha's Firm](case-3-nishas-firm/overview.md): a case study of her firm of three, with one AI Worker in the firm's team chat that all of them can ask, and a lab where you test who can make it send a file to a client.
- [Case 4: Nisha's Month-End](case-4-nishas-month-end/overview.md): a case study of a monthly report that took two days by hand. The firm joins the features it already uses into one setup, with a lab where you build it, and the final assessment for this whole section.

**Practise this section in a bootcamp.** Steps 3 to 9 of [Put AI Workers to Work: The CCAO-F Bootcamp](https://github.com/panaversity/learn-ai-at-work) do this section's work again for a different company. Steps 3 to 5 follow The New Way of Working, Build Something and Behind the Screen, and steps 6 to 9 follow Cases 1 to 4. Steps 1 and 2 come first: they practise Chapters 0.1 and 0.2, so you know why an AI can sound right and be wrong before you hand it a whole job. [Why a bootcamp?](../how-to-use-this-book.md#practise-in-a-bootcamp)

[^name]: The name comes from a video walkthrough of the new Claude desktop app, which quotes one of the engineers who worked on Claude Code calling it "basically a Claude 2.0" (https://www.youtube.com/watch?v=tM0dwXhOv2o). Applying it to both apps is this book's own choice.

[^cases]: Harvard Business School began teaching with cases in the early 1920s. Its MBA students now read more than 500 cases in their two years (https://poetsandquants.com/2022/04/13/a-century-of-cases-harvard-marks-100th-birthday-of-the-case-method/).

[^finance-agents]: Anthropic says: "We're releasing ten ready-to-run agent templates for the most time-consuming work in financial services." Each one "ships as a plugin in Claude Cowork and Claude Code, and as a cookbook for Claude Managed Agents". One is a "Month-end closer", which "runs the close checklist, prepares journal entries, and produces close reports". Agents for financial services, May 5, 2026 (https://www.anthropic.com/news/finance-agents).

[^anthropic-services]: Anthropic says the new company "will work with mid-sized companies across sectors" and that "Applied AI engineers from Anthropic will work alongside the firm's engineering team". Building a new enterprise AI services company with Blackstone, Hellman & Friedman, and Goldman Sachs, May 4, 2026 (https://www.anthropic.com/news/enterprise-ai-services-company).

[^openai-deployco]: OpenAI says the company will "embed engineers specialized in frontier AI deployment, known as Forward Deployed Engineers, or FDEs, into organizations". OpenAI launches the OpenAI Deployment Company, May 11, 2026 (https://openai.com/index/openai-launches-the-deployment-company/).

[^health]: OpenAI announced OpenAI for Healthcare, for hospitals and other care providers, on January 8, 2026 (https://openai.com/index/openai-for-healthcare/). Anthropic announced Claude for Healthcare a few days later (https://www.fiercehealthcare.com/ai-and-machine-learning/jpm26-anthropic-launches-claude-healthcare-targeting-health-systems-payers).

[^research]: Anthropic announced Claude for Life Sciences on October 20, 2025 (https://www.anthropic.com/news/claude-for-life-sciences). OpenAI announced GPT-Rosalind, a model for biology and drug research, on April 16, 2026 (https://openai.com/index/introducing-gpt-rosalind/).

[^security]: Anthropic introduced Claude Code Security in February 2026, and OpenAI introduced Codex Security on March 6, 2026. Both look for weak points in software and suggest fixes. OpenAI unveils Codex Security to automate code security reviews, Axios, March 6, 2026 (https://www.axios.com/2026/03/06/openai-codex-security-ai-cyber).





================================================================
PAGE: The New Way of Working
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/overview
================================================================

# The New Way of Working (/claude-and-chatgpt-2/new-way-of-working/overview)

---
type: Document
title: "The New Way of Working"
description: "What the rebuilt Claude and ChatGPT apps make possible, what working with them now looks like, how to begin, and what stays your responsibility."
status: stable
order: 0.105
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00"
part: Front
expert_status: required
objectives: []
word_budget: null
prerequisites: []
build_step: null
artifact: null
field_guides: []
delta_entries: []
concepts: [ "What changed", "Where work happens", "One job", "The two apps", "Team method", "Your responsibility", "Set up the apps", "No Claude plan", "Pull requests" ]
last_verified: 2026-11-05
review_by: 2026-12-05
sources:
  - id: apps
    title: "Claude Cowork and chat are one Claude (Anthropic, verified 2026-11-05)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: openai-ambitious-work
    title: "ChatGPT is now a partner for your most ambitious work (OpenAI, verified 2026-11-05)"
    resource: https://openai.com/index/chatgpt-for-your-most-ambitious-work
  - id: openai-use-chatgpt
    title: "Use ChatGPT: Chat, Work and Codex (OpenAI, verified 2026-11-05)"
    resource: https://learn.chatgpt.com/docs/use-chatgpt
  - id: panaversity-less-prompting
    title: "Less Prompting, Better Briefs: Outcome, Verification and Standing Context for Frontier AI Workers (Panaversity, November 3, 2026), from which the payment-run example (simplified here for beginners) and the four rules are adapted"
    resource: "Panaversity research paper, November 3, 2026"
  - id: claude-and-chatgpt-2-tour
    title: "Tour of the Apps, for every product detail and its source"
    resource: "../tour/overview.md"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*What the new AI Desktop Apps make possible*

## What has changed

In 2026 Anthropic and OpenAI, the companies behind Claude and ChatGPT, rebuilt their apps so that the AI inside them can do whole jobs. You describe the result you want. The app does the job step by step, on its own. It reads your files, uses a web browser and your other apps, and does its math with small programs, which is more reliable than doing it in its head. Some jobs keep running after you close your laptop. Then it hands back finished work, such as a document, a spreadsheet or a presentation, for you to check.[^apps],[^openai-ambitious-work],[^openai-use-chatgpt]

The AI itself, called the **model**, also improved. But that is not the main change, so the most useful skill is no longer asking good questions. It is handing over work well and checking it well.

## What should we call these apps?

This book calls them **AI Worker platforms**. You will often hear them called **agentic AI platforms**. *Agentic* means the AI can act on its own, step by step, toward a goal you set. A *platform* is the software that the work runs on. That name puts the focus on the AI. But the apps also give the AI a computer to work on, your files and apps to work with, settings that limit what it may do, and ways for you to follow and check its work. So this book uses a more exact name. An AI Worker platform is a workplace for AI Workers. You hand out the work there, and you check it.

[^apps]: As verified on November 5, 2026. What each app can do depends on the plan and, for some features, on the desktop app being open. The tour gives the detail and the sources. Claude Cowork and chat are one Claude, Anthropic.
[^openai-ambitious-work]: ChatGPT is now a partner for your most ambitious work, OpenAI.
[^openai-use-chatgpt]: Use ChatGPT: Chat, Work and Codex, OpenAI.





================================================================
PAGE: One job, start to finish
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/one-job
================================================================

# One job, start to finish (/claude-and-chatgpt-2/new-way-of-working/one-job)

---
type: Document
title: "One job, start to finish"
description: "Brightline's Friday payment run handed over in one brief: the brief's four parts, what comes back, what you check, and what permissions do."
status: stable
order: 0.11
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00"
part: Front
expert_status: required
concepts: [ "One job" ]
last_verified: 2026-11-05
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

You will follow one small company through this book: Brightline Wholesale Supply, a company in Columbus, Ohio, that buys goods in large amounts and sells them to stores. Its accounting team pays the bills, called **invoices**, that its suppliers send. Every Friday the team decides which invoices to pay that week. This weekly set of payments is called the **payment run**. The invoices are kept in a folder named Invoices. The team follows a written **payment policy**: its rules for which bills to pay. The team also has a **checking program** that adds up this week's invoices to the cent. This week, the folder holds 15 unpaid invoices.

## What does the brief say?

Here is that job, handed over in one message. The message is called a **brief**. Most guides call this a prompt. So do Anthropic's certification exams, which [Certification and Portfolio Roadmaps](../../certification-and-portfolio-roadmaps.md) describes. In the brief, "pay" means pay this week, "hold" means wait, and "ask" means a person must decide. Dave, the controller, is the manager who approves the run.

> Prepare this Friday's payment run from the Invoices folder, for Dave, our controller, who approves it. Done when every invoice due in the next seven days is marked pay, hold or ask, and your invoice total matches the checking program's total. Follow version 3 of our payment policy, because version 2 is retired. Return a spreadsheet with one row per invoice, showing the decision and the policy rule you used. Mark these invoices "ask": invoices from a new supplier, invoices large enough to need Dave's approval, and invoices with changed bank details. Thieves often send fake new bank details to steal payments. Only suggest. Never approve or send a payment. Show what you checked, what the checks found and anything you could not verify.

This short brief has four parts, in this order. Every good brief in this book has them, and Chapter 5 teaches each one.

| Part | What it says | In this brief |
| --- | --- | --- |
| **Outcome** | What you want back, ending with a sentence that starts "Done when" | This Friday's payment run. Done when every invoice due in the next seven days is marked pay, hold or ask, and the total matches the checking program's total |
| **Context** | Who it is for, and what to work from | Dave, the controller. The Invoices folder, version 3 of the payment policy (version 2 is retired), and the checking program's total |
| **Format** | What shape the result takes, and what could not be checked | A spreadsheet with one row per invoice: the decision and the policy rule used, plus a note on what was checked and anything it could not verify |
| **Constraints** | The rules the result must follow, and how far the worker may go without you | Mark risky invoices "ask", with the reason. Only suggest, and never pay |

Chapter 5 calls the **"Done when"** sentence the brief's **success criteria**. It is a test the worker can apply to its own work, so it knows when to stop. But you still check the total yourself, with a program you trust, like the checking program.

## What comes back, and what do you do next?

What comes back is not just an answer. It is finished work: a spreadsheet of decisions, a short note on the checks the worker ran and what they found, and a list of invoices marked "ask" for a person to decide.

Next, you look at the checking program's result yourself. You do not just trust what the worker says about it. You, or Dave for the large ones, decide the "ask" invoices. Then a different person, the payment officer, makes the payments. This person uses a payment system that blocks the AI Worker.

## What decides what the worker can do?

The brief tells the worker what it should do. **Permissions** decide what it is able to do. They are the settings and systems that allow some actions and block others, such as sending a payment.

![One job, start to finish: you start it, the AI works, you check the result. Five steps. 1, You brief: outcome with its "Done when" sentence, context, format, constraints. 2, The AI works: reads files, uses apps and a browser, calculates with code, and asks when it needs help. 3, The AI returns a decision spreadsheet, the results of its checks, and "ask" items for review. 4, You check: compare totals with the checking program, review the decisions, and resolve the "ask" items. 5, A person pays: the authorized person sends payments, and the payment system blocks the AI Worker. Steps 1 and 4 are your part, steps 2 and 3 are the AI Worker's part, and step 5 belongs to the payment officer. A band says: the brief defines what the worker should do, and enforced permissions limit what it can do. At the foot: you can guide the worker while it runs, and you check the evidence before approving the result.](img/one-job.png)

You can also watch and add instructions while the worker is busy, and it may stop to ask you a question or to wait for your OK.





================================================================
PAGE: Where the work happens
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/where-the-work-happens
================================================================

# Where the work happens (/claude-and-chatgpt-2/new-way-of-working/where-the-work-happens)

---
type: Document
title: "Where the work happens"
description: "Where Claude or ChatGPT runs a job on the company's computers, what is kept when it ends, and how Claude reaches your own folders."
status: stable
order: 0.12
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00"
part: Front
expert_status: required
concepts: [ "Where work happens" ]
last_verified: 2026-11-20
sources:
  - id: sandbox-claude
    title: "Claude Cowork architecture overview (Anthropic, verified 2026-11-05)"
    resource: https://support.claude.com/en/articles/14479288-claude-cowork-architecture-overview
  - id: sandbox-openai
    title: "ChatGPT Work cloud security (OpenAI, verified 2026-11-05)"
    resource: https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security
  - id: anthropic-claude-code-cloud
    title: "Use Claude Code in the cloud (Anthropic, verified 2026-11-05)"
    resource: https://code.claude.com/docs/en/claude-code-on-the-web.md
  - id: cowork-web
    title: "Use Claude Cowork on web, desktop, and mobile (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
  - id: cowork-team
    title: "Use Claude Cowork on Team and Enterprise plans (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/13455879
  - id: cowork-safely
    title: "Use Claude Cowork safely (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/13364135-use-cowork-safely
  - id: network-access
    title: "Network access for shell commands (Anthropic, verified 2026-11-20)"
    resource: https://claude.com/docs/cowork/guide/network-access
  - id: one-claude
    title: "Claude Cowork and chat are one Claude (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: cowork-cloud
    title: "What to expect with Claude Cowork in the cloud (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/15811196-what-to-expect-with-claude-cowork-in-the-cloud
  - id: two-desks-inspection
    title: "Panaversity's inspection of a Claude conversation linked to a Mac, November 16, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

When a job runs on Anthropic's or OpenAI's computers, it does not use your laptop. It uses a separate, isolated computer on the company's servers, set up just for your work. Usually this is a virtual machine: a complete computer simulated in software. Think of it as a borrowed desk in someone else's office: you can work there, but it is not your own.

> **The rule to keep:** anything you want to keep must come back to you as a saved file. Do not expect it to stay on the borrowed computer.

- **Claude** gives each cloud work session (one stretch of work on Anthropic's computers) its own new, temporary computer. Nobody else uses it. When the session ends, that computer is deleted. (In the Code tab, a session left idle is paused first, and its computer is taken back later.) Your conversation and the files Claude saved to your account are kept. Anything else left on that computer is gone. It is a clean desk every time.[^sandbox-claude],[^anthropic-claude-code-cloud],[^cowork-safely]
- **ChatGPT** also runs this work on separate, protected computers. It may reuse the same computer from one task to the next, or replace it but keep the saved work, so it can pick up unfinished work later.[^sandbox-openai]

![Where cloud work happens: temporary workspaces, saved results, controlled access to your files. Left, Claude, a separate workspace for each cloud session: session 1 and session 2 each get a temporary workspace, and the conversation and files saved to your account are kept. Each temporary workspace is removed when its session ends. Right, ChatGPT, a cloud workspace may be reused: task 1 and task 2 go to a workspace that may be reused or replaced, and eligible saved state can support continued work. A new task does not always mean a new workspace. A band says cloud workspaces are isolated computing environments, not dedicated physical computers. Two boxes: files only on your laptop need your computer online, an approved connection and permission, while copies uploaded to the cloud can stay available after you close your laptop. At the foot: save important results to your account or download them, and do not rely on temporary workspace files.](img/where-work-happens.png)

The borrowed computer cannot reach your laptop by itself. Files you attach or upload are copied to the company's servers, so the work can use them after you close your laptop.

## What this means for you

- **Closing your laptop.** Tasks in the cloud keep running. Some steps need your computer: your folders, your browser, apps on your screen and tools installed there. These need the desktop app open. While it is closed, the task cannot reach them.[^cowork-cloud],[^one-claude]
- **Privacy.** Claude reaches only the folders you connect in the desktop app ([Set up the apps](set-up-the-apps.md#optional-give-it-a-folder-and-let-it-use-a-browser) shows how), but a file it opens there is processed on Anthropic's servers, not only on your computer. So connect only the folder a job needs, and only if your company's rules let you share what is in it. Anthropic advises extra care with sensitive files, such as financial documents, passwords and personal records. For a weekly payment run, for example, connect that week's invoice folder, not your whole drive. Keep backups of anything important.[^cowork-safely]
- **Checking what you connected.** Settings lists your connected folders under **Trusted folders**.[^one-claude]

## Where Claude's work runs, and how it reaches your folders

This part is detail to look up: which plan runs a task where, and what Panaversity saw on one Mac. On a first read, you can go on to [The two apps](the-two-apps.md), and come back when you connect a folder.

Which computer runs a task in a Claude conversation depends on your plan. Claude's paid plans for one person are Pro, Max and Ultra, and its plans for companies are Team and Enterprise.

- **Pro, Max and Ultra plans.** Since October 6, 2026, every new task runs in the cloud, on the borrowed desk. There is no setting to change this.[^cowork-web]
- **Team and Enterprise plans.** A task can run in the cloud or on your own computer. On your computer, Claude's code runs in an isolated virtual machine. A setting for the whole organization decides. Cloud is on by default for Team plans and off by default for Enterprise plans.[^cowork-team]
- **Tasks started on your computer before October 6.** On Pro, Max and Ultra, these stay on your computer until they are done. Each one shows a banner saying it runs only on this computer.[^cowork-web]

Your folders always stay on your computer. A cloud task reaches the ones you connected, also when it is a scheduled task. When it needs a file in the cloud, Claude fetches a copy of just that file.[^cowork-web] Anthropic does not say how the task's edits reach your folder.

### What Panaversity saw on a Mac

On November 16, 2026, Panaversity watched Claude work on one Mac with one connected folder. Claude used two desks: the borrowed desk in the cloud, and a small virtual machine that the desktop app ran on the Mac. Read this as what was seen that day, not as a promise: Anthropic's pages now describe a desk on your own computer only for the cases in the list above, so your app may have only the cloud desk.[^two-desks-inspection]

![A diagram titled "Two workspaces: one in the cloud, one on your computer". At the top, a gold box says you ask in one conversation. Two arrows lead down to two panels, with a note: Claude chooses the desk for each job, and you can also tell it which one to use. A second note, above the right panel, dates the desk on your computer: since October 6, 2026, Anthropic describes it only for Team and Enterprise local sessions, and for tasks started before then. New Pro, Max and Ultra tasks run in the cloud. Left, the cloud desk, a fresh Linux computer on the company's servers: it researches, builds Word, Excel and PDF files, runs code and looks at images and PDF pages. It keeps working if you close your laptop. It reaches only allowed websites, never your home or office network. It is removed when the session ends. Right, the desk on your computer, a Linux VM the desktop app runs on your Mac or PC: it sees only the folders you connect, and changes land in your real folder. It works only while the desktop app is open and the computer is awake. It asks before it deletes any file. It renames, sorts, searches and edits in place. Between the panels, an arrow labeled Stage carries a copy up from your computer to the cloud desk, and an arrow labeled Commit brings the result back. At the foot: the two desks share no disk, so keep what matters in a connected folder, a file Claude hands you, or an artifact.](img/two-workspaces.png)

*The two desks Panaversity saw on one Mac on November 16, 2026.*

### How a file crossed between the two desks

A file crossed between the two desks only on purpose: Claude copied it up, worked on it, and wrote the result back. If the file had changed in the meantime, the write was refused, so a person's own edit was not overwritten.[^two-desks-inspection]

Whatever your plan, naming the folder and the job in your request removes the guesswork. For example: *"In my connected Invoices folder, rename every PDF to the client's name and the date."*

### Two safety rules for your folders

- **Deleting needs your yes.** Claude asks before it permanently deletes a file, except when it uses your screen through computer use.[^cowork-safely],[^one-claude]
- **A limited internet, for tasks on your computer.** When a task runs on your computer, your settings decide which websites its commands can reach. Unless you allow all websites, it can download from the usual sites that store software and code, such as GitHub, but it cannot upload to them. You upload from your own computer.[^network-access]

[^sandbox-claude]: As verified on November 5, 2026, Anthropic says each cloud session gets its own sandbox, "created when the session starts and destroyed when it ends", that sandboxes do not share anything, and that a Code tab cloud session left idle has its computer taken back and gets a fresh one when reopened. Anthropic does not say whether each new task inside the same conversation starts a new session. As verified on November 16, 2026, the same page says that on your computer "code execution runs in an isolated virtual machine (VM)", kept apart by Apple Virtualization on macOS or Hyper-V on Windows, that "local file access is limited to folders the member has connected on the desktop", and that "if the desktop app is offline, a session in the cloud can't reach the device". By November 20, 2026, this address redirected to a page that needs a sign-in, so these readings could not be checked again. Claude Cowork architecture overview, Anthropic.
[^anthropic-claude-code-cloud]: Use Claude Code in the cloud, Anthropic.
[^cowork-web]: As verified on November 20, 2026, Anthropic says "On October 6, 2026, new Cowork tasks on Pro, Max, and Ultra plans run in the cloud", and "There's no setting to choose where a task runs on Pro, Max, and Ultra plans." Tasks already started on your computer "stay there, and you can keep working on them until they're done", and "Each one shows a banner saying it runs only on this computer." It says "Your folders stay on your computer", that "Claude reaches only the folders you've connected", through the desktop app and only while it is open, and that a cloud session "can read and write files in folders you've connected on your computer" if it was started on the desktop or is a scheduled task. It says "Claude fetches a copy of just that file" when a task needs one in the cloud. The page does not mention a virtual machine on your computer, and it does not say how a task's edits reach your folder. Use Claude Cowork on web, desktop, and mobile, Anthropic.
[^cowork-team]: As verified on November 20, 2026, Anthropic says sessions on Team and Enterprise plans "can run in two places". On your computer, "Claude's work runs on the user's computer, with code in an isolated virtual machine." In the cloud, it runs on Anthropic's infrastructure. An organization-wide setting, "Run Cowork in the cloud", is on by default for Team plans and off by default for Enterprise plans. Use Claude Cowork on Team and Enterprise plans, Anthropic.
[^cowork-safely]: As verified on November 16, 2026, Anthropic says Claude "reaches your files, browser, and apps through the Claude Desktop app", and that Cowork "requires your explicit permission before permanently deleting any files". As verified on November 17, 2026, the same page says a cloud session's work, "including any local files it opens through the desktop app, is processed on Anthropic's servers", and advises you to avoid granting access to sensitive files and to keep backups. As verified on November 20, 2026, it says "Each session gets its own environment, which is removed when the session ends." Use Claude Cowork safely, Anthropic.
[^one-claude]: As verified on November 17, 2026, Anthropic says Claude reaches your local files, the built-in browser and computer use "only while Claude Desktop is open", and that connected folders are listed under Trusted folders in Settings. As verified on November 20, 2026, it says "More involved tasks keep running in the cloud even if you close your laptop", and "Tasks that use files or apps on your computer need Claude Desktop open." As verified on November 23, 2026, it says "By default, Claude asks before permanently deleting files, but that protection doesn't cover computer use." Claude Cowork and chat are one Claude, Anthropic.
[^cowork-cloud]: As verified on November 17, 2026, Anthropic says local MCP servers need the desktop app running, even for cloud sessions. As verified on November 20, 2026, it says that with the desktop app closed, "sessions in the cloud keep running but can't reach your computer". What to expect with Claude Cowork in the cloud, Anthropic.
[^network-access]: As verified on November 16, 2026, Anthropic says that on `github.com`, `git clone`, `git fetch` and `git pull` work while `git push` is blocked, unless the domain allowlist is set to all domains. As verified on November 20, 2026, the page covers tasks on your computer only: "When a Cowork task runs on your computer, Claude runs its shell commands in a virtual machine (VM)." Network access for shell commands, Anthropic.
[^two-desks-inspection]: Observed on November 16, 2026, in a Claude conversation linked to a Mac with one connected folder. The method and the limits seen are in the [appendix](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md), which does not name the plan. Anthropic does not publish these details, and they can change.
[^sandbox-openai]: As verified on November 5, 2026, OpenAI says Work's cloud tasks run in "VM-backed sandboxes" and that Work "can reuse an environment across tasks or replace it while preserving eligible state", which "doesn't mean every task receives a new container". ChatGPT Work cloud security, OpenAI.





================================================================
PAGE: Work in a project: one coordinator, many threads
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/work-in-a-project
================================================================

# Work in a project: one coordinator, many threads (/claude-and-chatgpt-2/new-way-of-working/work-in-a-project)

---
type: Document
title: "Work in a project: one coordinator, many threads"
description: "How a Claude project runs work: you brief one conversation, the Project coordinator, and it starts a thread for each job, keeps track of them and brings their results back to you."
status: stable
order: 0.125
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-11T05:36:18Z
chapter: "F00"
part: Front
expert_status: required
concepts: [ "Work in a project" ]
last_verified: 2026-12-11
sources:
  - id: projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-12-11)"
    resource: https://code.claude.com/docs/en/claude-projects.md
  - id: projects-help
    title: "What are projects? (Claude Help Center, verified 2026-12-11)"
    resource: https://support.claude.com/en/articles/9517075-what-are-projects
  - id: projects-redesigned
    title: "Projects redesigned: from folder to conversation (Anthropic, 17 September 2026, verified 2026-12-11)"
    resource: https://claude.com/resources/articles/projects-redesigned
  - id: projects-waitlist
    title: "Projects waitlist (Anthropic, verified 2026-12-11)"
    resource: https://claude.com/form/projects
generated:
  at: 2026-12-11T05:36:18Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Most of the work in this book is done in a **Claude project**. You don't open a new chat for every job, and you don't manage the jobs yourself. You talk to one conversation, and Claude hands the work out, keeps track of it and brings the results back to you. Learning to work this way comes first, because every later job builds on it.

## What is in a project?

A project has four parts:[^projects]

| Part | What it is | What you do with it |
| --- | --- | --- |
| **The project conversation** | One long conversation where Claude acts as the **Project coordinator**. It takes what you send, decides what becomes a job, and keeps track of every job it started. It sees what each job reports back, not every step it takes | You brief it, ask it questions and tell it how to run the work |
| **Threads** | The workers. Each thread is a separate session that does one piece of work and reports back to the conversation when it finishes | You open one when you want to read its full result, steer it or answer a question it is waiting on |
| **Standing context** | The project's instructions and memory, which every new thread starts from, and the files, folders or repositories the project can use | You write the instructions once, so a rule reaches every thread |
| **The Overview pane** | A list of the project's threads by state, such as **Working**, **Waiting on you** and **Idle**, plus the files threads made, in the **Context** tab | You look here first when you come back, to see what is finished and what needs you |

The coordinator is like a team lead with a team of assistants. You give the team lead the work. The team lead gives each piece to an assistant, follows up and tells you what came back. You don't stand over each assistant, but you can walk over to any desk whenever you need to.

![Work in a project: one coordinator, many threads. You write one message in Brightline's payables project. The Project coordinator answers the quick question, how many invoices are in the folder, itself, and starts two threads that run at the same time: Payment run, and Note to the supplier. A thread that is waiting on you is answered inside that thread. Each thread reports back, and the coordinator posts a short report. Every thread starts from the project's instructions and memory. The report is not the check: open the thread or the file it made, and check it.](img/project-coordinator-threads.png)

## How does work flow through a project?

You write in the project conversation, and Claude decides where each message goes:[^projects]

- A quick question usually gets an answer right there in the conversation.
- New work becomes a new thread, or goes to a thread already working on that area. Claude tells you which.
- Several unrelated tasks in one message become separate threads, which can run at the same time.

Suppose Brightline's accounting team, from [One job, start to finish](one-job.md), has a project for its payables work. On Friday you write one message: prepare this week's payment run, and separately draft a polite note to a supplier whose invoice is on hold, saying what is missing. The coordinator starts two threads, one for each job, and tells you their names. While they work, you ask "how many invoices are in the folder?" and get the answer straight away, without a new thread. When each thread finishes, the coordinator posts a short report in the conversation. The full result stays in the thread, and any file it made is in the **Context** tab.

When you come back, look at the **Overview** pane first. If it is closed, a dot on its button tells you a thread is waiting on you, and the desktop app can notify you too. A thread with no activity for a week is marked **Resolved** on its own, and you can reopen it later.[^projects]

## Where do you talk: in the conversation or in the thread?

| You want to | Do it in |
| --- | --- |
| Hand over new work, ask a question, or change how the project runs | The project conversation |
| Follow up on a job | Usually the conversation. Claude passes your message on when it matches it to the right thread |
| Read a job's full result | The thread |
| Steer one job in detail | The thread's own message box. A message there goes straight to that thread |
| Answer a question or approval a thread is waiting on | The thread. If you say "go ahead" in the conversation instead, the thread keeps waiting |
| Stop a job | The thread, with **Stop** |

A thread that is waiting on you shows under **Waiting on you** in the Overview pane, and the desktop app can notify you.[^projects]

## How do you tell the coordinator how to work?

Just say so in the conversation. For example:[^projects]

- "Propose threads and wait for my go-ahead before starting them."
- "Run at most two threads at a time."
- "Answer that here instead of starting a thread."
- "Call the thread *Payment run*."

Claude saves preferences like these in the project's memory and follows them later. But they are instructions it keeps to, not settings that force it. A rule that must apply to every thread from the start belongs in the project's instructions, written once and reviewed by a person.[^projects]

## Where do the threads run?

By default a thread runs in the cloud, on a computer the company lends it for the job, and works on the project's GitHub repositories and the files you uploaded. When a job needs a folder on your own computer, its thread can run there instead, but only while your computer is awake and the Claude app is open. Either way, threads usually work without asking before each step, so your instructions and your checks matter. [Where the work happens](where-the-work-happens.md) explains these places, and [Projects: one coordinator, many desks](../behind-the-screen/projects-one-team-lead-many-desks.md) looks behind the screen.[^projects]

## What does it cost, and when is a project not the right tool?

Projects with a coordinator are a beta that Anthropic began rolling out on September 17, 2026.[^projects-redesigned] As of December 11, 2026:[^projects-help]

- **Pro, Max and Ultra:** rolling out in stages. If you don't have it yet, you can join the [waitlist](https://claude.com/form/projects).[^projects-waitlist]
- **Team and Enterprise:** also in beta, and your organization's owner decides whether it is on. If it is, you see a **Project coordinator** switch when you click **New project**.
- **Free:** the older kind of project only, up to five of them.

The older kind is called a **classic project**: a folder of separate chats that share instructions and files, with no coordinator and no threads. If your project looks like that, it is classic.[^projects-help]

A project uses your plan faster than a single chat, because every thread is a full working session and the coordinator does work of its own. So use one for work with a goal that keeps producing jobs, like a week of payables or a bootcamp. For a single quick question, an ordinary chat is enough.[^projects]

Three places in **Project settings** help you keep the cost in hand:[^projects]

- **Usage** shows what each thread has used, so you can see which jobs cost the most.
- **General** sets the model and effort for new threads (a lighter setting for routine jobs uses less of your plan). It also holds **Continue threads automatically when usage limits reset**, which is on by default. Turn it off if you would rather decide yourself when work starts again.
- **Advanced** has **Pause**, which stops the conversation and every cloud thread at once.

## What if you don't have a coordinator yet?

You can practise the same way of working before the new projects reach you, by playing the coordinator's part yourself:

- Keep one chat, named **Coordinator**, for briefing. For each job, ask it to write the job's brief, not to do the job.
- Start a new chat (or a session in the Code tab) for each job, name it after the job, and paste its brief. That chat is your thread.
- Paste each job's last message, its short report, back into the Coordinator chat, and keep a short list of the jobs and where each stands. That list is your Overview pane.
- Answer a job's questions, steer it and stop it inside its own chat.

You lose the coordinator's routing and the parallel cloud runs, but you keep the habits that matter: one place to brief, one place per job, and a check of each result against its sources. When the new projects arrive, nothing you learned changes.

## What stays yours?

The coordinator's report is a summary of a summary. Before you use a result, open the thread or the file it made and check the work against its sources, as [What stays your responsibility](what-stays-your-responsibility.md) explains. A project hands out the doing. It never hands out the checking.

[^projects]: As verified on December 11, 2026. Anthropic says a project is "one coordinating conversation with Claude plus the threads it starts to do the work", that a follow-up in the project conversation reaches a thread "only when Claude matches the follow-up to that thread", that a thread waiting for approval keeps waiting if you tell the conversation to proceed, that preferences you give the coordinator are "instructions Claude keeps to, not enforced settings"; that a dot on the closed Overview button marks a thread waiting on you and that threads with no activity for a week are resolved automatically and can be reopened; that a project uses your plan faster than a single session, with usage by thread under Project settings; that the model and effort for new threads and automatic continuation when usage limits reset (on by default) are set under General; and that Pause under Advanced interrupts the conversation and every cloud thread. Let Claude coordinate ongoing work with Projects, Anthropic.
[^projects-help]: As verified on December 11, 2026. Anthropic says the new projects are in beta for Pro, Max and Ultra, with a waitlist for those without access, and in beta on Team and Enterprise, where owners control whether they are on and a "Project coordinator" switch appears under New project; that Free users can create up to five projects; and that classic projects group conversations and reference files, without threads or a Project coordinator. What are projects?, Claude Help Center.
[^projects-redesigned]: As verified on December 11, 2026. Anthropic announced the beta on September 17, 2026, starting with some Pro and Max subscribers, then more Pro and Max users, then Team and Enterprise. Projects redesigned: from folder to conversation, Anthropic.
[^projects-waitlist]: As verified on December 11, 2026. Anthropic's projects page invites people without access to join a waitlist. Projects waitlist, Anthropic.





================================================================
PAGE: The two apps side by side
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/the-two-apps
================================================================

# The two apps side by side (/claude-and-chatgpt-2/new-way-of-working/the-two-apps)

---
type: Document
title: "The two apps side by side"
description: "How Claude and ChatGPT compare on starting a job, on software and technical work and on how much they do without asking, and what you need to begin."
status: stable
order: 0.13
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-11T05:41:41Z
chapter: "F00"
part: Front
expert_status: required
concepts: [ "The two apps" ]
last_verified: 2026-11-05
sources:
  - id: plans
    title: "Claude Cowork and chat are one Claude (Anthropic, verified 2026-11-05)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-21)"
    resource: https://code.claude.com/docs/en/claude-projects.md
  - id: projects-help
    title: "What are projects? (Claude Help Center, verified 2026-11-21)"
    resource: https://support.claude.com/en/articles/9517075-what-are-projects
generated:
  at: 2026-12-11T05:41:41Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Both apps can now do this kind of work. The main difference is where you find each feature.

## Where do you find each feature?

| | Claude | ChatGPT |
| --- | --- | --- |
| **Starting a job** | Just ask. Claude decides when a request needs a whole job | Normal questions go to **Chat**. For a whole job, turn on **Work**, a switch above the message box |
| **Software and technical work** | The **Code** tab, which is Claude Code inside the app. It gives you more control and shows the technical detail. It is useful beyond programming | **Codex**, ChatGPT's coding agent, for the same work |
| **What you get back** | Documents, slides, designs and more, which you can edit and share | Documents, spreadsheets, presentations and simple websites |
| **When you close your laptop** | Cloud jobs keep going. Jobs that use your own files need the app open ([Where the work happens](where-the-work-happens.md#what-this-means-for-you)) | Cloud jobs can continue, but OpenAI's pages say less about it, so try it once before you rely on it |
| **How much it does without asking** | You choose: it asks before it uses a new tool or opens a new site, or it works on its own while automated safety checks run before most of its actions | You choose how much it may do, and which steps need your OK |

## What is a Claude project?

Claude also has **projects**, for big jobs with many parts. A project is one conversation. You describe the whole job once. Claude splits it into parts and runs each part as its own job, called a **thread**. Every thread starts from the same instructions. [Work in a project](work-in-a-project.md) shows how to work this way, and [the Code tab](../tour/claude-code-tab.md#projects-one-conversation-that-runs-the-work) explains how it works.[^projects]

As of December 11, 2026, this kind of project is a beta (an early version still being tested), rolling out on the Pro, Max and Ultra plans, and on Team and Enterprise where the organization's owner turns it on.[^projects],[^projects-help] If yours looks like a folder of chats, you have the older kind, and [Lab 8](../../managing-ai-workers/context-memory-knowledge-and-state/lab.md) says where the steps differ.

## What you need to begin

You need the Claude desktop app and a free account.[^plans] Larger jobs, like the payment run, usually need a paid plan, and the book says when one becomes worth it.

Open-source AI tools, whose code anyone can read and change, such as OpenCode, are a third option. You can run them on your own computer. Part III covers them.

[^plans]: As verified on November 5, 2026, Anthropic was bringing the single conversation that turns requests into tasks to Pro, Max and Ultra plans first, with Team in beta and Enterprise through an owner setting. A free account may not have it yet. [Set up the apps](set-up-the-apps.md#which-plan-has-what) shows how to start a job if yours does not. Claude Cowork and chat are one Claude, Anthropic.
[^projects]: As verified on December 11, 2026, Anthropic says you hand Claude related tasks in one conversation. Claude runs them as threads that share the project's instructions and memory. Anthropic says projects "are in public beta on Pro, Max, Ultra, Team, and Enterprise plans." Let Claude coordinate ongoing work with Projects, Anthropic.
[^projects-help]: As verified on December 11, 2026, Anthropic says a new version of projects is "rolling out in beta on Pro, Max, and Ultra plans in chat, Cowork, and Claude Code", and "is also in beta on Team and Enterprise plans, where owners control whether it's on." What are projects?, Anthropic.





================================================================
PAGE: How the Panaversity team works
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/how-the-panaversity-team-works
================================================================

# How the Panaversity team works (/claude-and-chatgpt-2/new-way-of-working/how-the-panaversity-team-works)

---
type: Document
title: "How the Panaversity team works"
description: "How the Panaversity team works with AI: the Panaversity AI Method in five steps, from defining the problem to a person's check and commit, with zip files, a GitHub repository and the Dr. Gilsdorf method of improving the work in rounds toward 9.5."
status: stable
order: 0.14
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-10T05:21:40Z
chapter: "F00"
part: Front
expert_status: required
concepts: [ "Team method" ]
last_verified: 2026-11-05
sources:
  - id: team-plans
    title: "The Panaversity team's own plans (Panaversity, November 2026)"
    resource: "Panaversity team, November 2026"
  - id: claude-and-chatgpt-2-tour
    title: "Tour of the Apps, for every product detail and its source"
    resource: "../tour/overview.md"
generated:
  at: 2026-12-10T05:21:40Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Panaversity, the team behind this book, uses both apps every day for its own work. Here is how. You do not need to copy it on day one.

## What is the Panaversity AI Method?

The **Panaversity AI Method** is the way we do every job with AI. It has five steps:

1. **Understand and define the problem.** Decide what you want, why it matters and how you will know it is done. This is the first 10 percent of a job, which [Chapter 3](../../ai-worker-paradigm/the-10-80-10-operating-rhythm/first-10-percent.md) teaches.
2. **Set up the environment.** A safe place for the work that keeps every version: a GitHub repository, a copy of it on your computer, and a Claude project, with Claude given only the access it needs.
3. **Write the four-part brief.** Outcome, context, format and constraints, with the checks the work must pass. You meet it in [One job, start to finish](one-job.md), and [Chapter 5](../../managing-ai-workers/the-four-part-brief/four-parts.md) teaches it in full.
4. **Improve the work with the Dr. Gilsdorf method.** Grade and improve the work in rounds toward 9.5 out of 10, run the checks, and get an independent review from a second AI.
5. **Check and commit.** A person checks the final result, approves it and saves it as the official version. To **commit** is to save a set of changes, with a short note, in the project's history.

One idea sits under all five steps: AI does most of the work, and a person decides what the work is for and when it is done.

How much of the method you use depends on the risk. A social media post does not need what a payment system needs:

| Risk | Examples | How much of the method |
| --- | --- | --- |
| Routine | An email, notes, a social media post, brainstorming | A short brief, and a quick read before it goes out |
| Professional | A book chapter, a report, client work, software | All five steps, with checks, an independent review by a second AI and a person's approval |
| High risk | Payments, private data, an AI system that customers use | All five steps, plus automated tests and security checks before release, and approval by a person qualified to give it |

![The Panaversity AI Method: you define the work, AI does it, you decide when it is done. Five steps in a row. Step 1, define the problem: done by you. Step 2, set up the environment: done by you, with Claude. Step 3, write the four-part brief: done by you. Step 4, improve with the Dr. Gilsdorf method: done by Claude and a second AI, in rounds until 9.5. Step 5, check and commit: you decide.](img/panaversity-ai-method.png)

The rest of this page shows how we use the apps for steps 2, 4 and 5.

## Which apps do we use, and where?

Everyone on the Panaversity team has a paid plan for both Claude and ChatGPT.[^team-plans] For both Claude and ChatGPT, our default place to work is the desktop app. We do the work in Claude, and we use ChatGPT for one main job: to review what Claude made.

We also use the apps on the web and on our phones, so that work can continue when we leave the desk. In the Claude mobile app we can also answer its questions, redirect the work or start something new.[^claude-and-chatgpt-2-tour]

## How do we move work in and out of the apps?

We move work in and out of the apps as **zip files**. A zip file packs many files and folders into one file, and keeps each file in its folder. To give Claude or ChatGPT a whole project at once, such as a chapter with its images and data, we upload one zip. When the work is done, we ask for the result as one zip to download, so every file comes back in the right folder, ready to use. This also suits the borrowed computer in [Where the work happens](where-the-work-happens.md): one zip is an easy way to bring all the work back as saved files.

## Where does the work live?

Zip files are where you start. For work that matters and changes often, such as this book, we go one step further and keep the work in a **GitHub repository**: an online folder that keeps every version of every file, and who changed it.

Each of us keeps a copy of the repository on our own computer, made with the free GitHub Desktop app, and adds that folder to a Claude project. Claude edits the files in the folder. In the project's instructions we tell it never to commit. A person reads exactly which lines changed, in GitHub Desktop, and commits them by hand. That is how a person stays in charge of the work. For a long job that runs while our computer is off, we also add the repository to the Claude project, and Claude works in the cloud on its own **branch**, a separate line of changes that a person checks before it joins the work.

![The environment: Claude edits, you commit; in the cloud, Claude uses its own branch. The GitHub repository is the shared copy of the work. Your local folder is your clone of it: you clone and pull. The Claude project, with its threads, edits the files in the local folder and never commits. GitHub Desktop shows the changes; you read the changed lines, then commit and push by hand to the repository. You view and edit the files in VS Code. For cloud work, the Claude project's cloud session runs long tasks on its own branch of the repository.](img/panaversity-ai-method-environment.png)

When we work as a team, Claude's changes do not go straight into the book. They wait in a **pull request**: a request to add a set of changes, which shows exactly which lines changed. A second person checks it before the changes join the book. [Appendix: versions and pull requests](../../appendices/claude-and-chatgpt-2/appendix-versions-and-pull-requests.md) shows how.

Two more habits keep this safe and easy to check:

- **We keep the work as plain text.** We write in Markdown (plain text with simple marks, such as # for a heading), keep tables as CSV files and keep code as code. Then every change shows line by line, and the history shows who changed what. At the end we export the final formats, such as a Word document or a slide deck, keep them beside the text they came from, and open each one to check it.
- **We give Claude only the access the job needs.** Passwords and keys never go into the repository, and Claude asks before anything that cannot be undone.

## How do we improve the work?

We use the **Dr. Gilsdorf method**: set a goal, 9.5 out of 10 in each area, then improve the work in small steps, over many rounds. Iteration is the key. We also set **checks**: pass-or-fail tests the work must pass, such as "every number matches its source". When we write a book chapter, a blog post or an article, it goes like this:

1. **Claude writes a first draft,** with the best model our plan offers ([Which model?](../tour/which-model.md)).
2. **Claude runs the checks, and grades the draft out of 10** in three areas: accuracy, quality, and how easy it is for a beginner to understand. It gives the evidence for each grade.
3. **Claude improves the draft until it reaches 9.5 in each area and passes every check.** It improves a little, grades again and repeats. A grade goes up only when something changed or new evidence shows it. Claude now does these rounds by itself. Before, we had to ask for each round by hand.
4. **We give the result and its sources to other AI models,** ChatGPT first, and ask each one to review and grade the work too, with specific fixes and the evidence for each. We do not show them Claude's grades, so they judge the work for themselves. The best way is Codex, OpenAI's coding agent: we open the same local folder in it and tell it to review only, without changing any file, so it sees every file exactly as it is. When that is not possible, Claude makes a zip file of the whole job, and we give it to ChatGPT on the web.
5. **We paste each review back into Claude,** which weighs each point, fixes what is right, and runs every check again on the final version.
6. **A person checks the facts against their sources,** reviews any problems still open, and decides when the work is ready. For the book, this is the second person's check on the pull request.

![The Dr. Gilsdorf method. How the Panaversity team works: set a goal, improve in rounds, check the evidence. 1, Draft: Claude writes a first draft. 2, Check and grade: Claude runs the checks and grades each area out of 10, with evidence: accuracy, quality and ease for beginners. 3, Check the goal: 9.5 in each area, and every check passes? If not yet, Claude improves the draft, then checks and grades it again. If yes, 4, Second review: ChatGPT reviews the draft and its sources, without seeing Claude's grades, and gives grades, specific fixes and evidence. 5, Revise: Claude weighs each point, fixes what is right, and runs every check again. 6, Human check: a person checks the facts against their sources, reviews open problems and decides when the work is ready. A dashed note: if the round limit is reached, a gap in a grade may be accepted and written down, but a failed check never is, and a failed security, legal or safety check always stops the work. A band says grades guide improvement, and checks and evidence support approval. At the foot: a failed check always outweighs a grade, a second AI spots missed problems, and a person makes the final decision.](img/team-loop.png)

### Why is it called the Dr. Gilsdorf method?

One of us, Zia Khan, studied business communication with Dr. Gilsdorf in an MBA class at Arizona State University. She taught that you improve what you write by going over it again and again, many times. With AI, each round is faster, and each one comes with a grade that says what to fix next. The idea is hers: good work comes from many rounds of improvement. We named the method in her honor.

### Why ask a second AI?

Grading your own work is hard, for people and for AI. ChatGPT comes from a different company and was trained differently, so it often notices problems that Claude missed. It reviews without seeing Claude's grades, so those grades cannot sway its own.

### What do the grades prove?

The grades are a guide, not proof. A 9.5 does not show that every fact is right. That is why a person checks the facts and makes the final call. The 9.5 goal works like a "Done when" sentence, and the person at the end is the check. A failed check counts for more than any grade: a 9.8 never makes up for a failed test.

### How do you keep the rounds honest?

If you try this yourself, two habits keep the rounds honest. Say what each grade means, for example that accuracy means every fact can be found in the sources. And limit the rounds, to three for example, and ask Claude to report any problem it could not fix. When the limit comes, a gap in a graded area may be accepted and written down, but a failed check never is. A failed security, legal or safety check always stops the work. Then Claude improves the work, not just the score.

### What may you send to another AI?

Each AI you add is one more company that sees the work. Before a second reviewer sees the work, as a folder opened in Codex or as a zip file, check that everything in it may go to that company. Client files, personal details and anything your company's rules keep in stay out. When in doubt, send made-up data instead. [Chapter 10](../../managing-ai-workers/governance-and-responsible-use/can-this-data-go-in.md) teaches how to decide.

## How do we check and commit the work?

When the rounds are done, a person takes the last step. AI can be confidently wrong, so a person decides when the work is ready, and answers for it. Three words are easy to mix up:

- **Commit:** saves a version of the work.
- **Approval:** a person accepts the result.
- **Merge** (or release): makes it the official version.

Before we commit, we do five things:

1. **Check the facts against their sources,** starting with Claude's list of anything it could not check.
2. **Decide on each problem still open** from the grades and the reviews.
3. **Make the final formats a reader needs.** Claude turns the Markdown into a Word document or a slide deck, and we save it beside the text it came from. Then we open it as its reader will, and check that nothing was lost: images, tables and page breaks.
4. **Read exactly which lines changed,** in GitHub Desktop, including new files and any work Claude did in the cloud. We keep or throw away each change, so we know what we are accepting.
5. **Commit by hand,** with a note that says what changed. If anything changed after Claude's last checks, we run those checks again first.

Then the work goes to the main branch, the official version, in one of two ways:

- **If you work alone** on routine or professional work, your commit is your approval, and you push it straight to the main branch.
- **If you work with other people,** you push to your own branch and open a pull request. The project owner reviews it and merges it. The main branch is protected, so nothing reaches it without that review.

High-risk work is protected even when you work alone: the automated checks must pass before anything is released. For this book, every change goes through a pull request.

### How do we learn from each job?

After each job, we note what went wrong and what worked, and improve our briefs and the project's standing instructions. A person approves any change to those instructions, because Claude follows them in every job after.

[Case 1](../case-1-nishas-ai-team/overview.md) follows one evening of this method, with every grade, and Task 4 of the [practice lab](lab.md#task-4-set-a-goal-and-improve-in-rounds) lets you try it.

When several people must do the same job the same way, the next step is to turn the method into a team process. The case study [Automating Repeatable Processes with AI](../../automating-repeatable-processes/overview.md) shows how The AI Examination Board did that for grading in one day.

[^team-plans]: About $100 a month for each app, per person, as of November 2026. You do not need these plans to start this book.
[^claude-and-chatgpt-2-tour]: As verified on November 5, 2026. What each app can do depends on the plan. The tour gives the detail and the sources. Tour of the Apps.





================================================================
PAGE: What stays your responsibility
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/what-stays-your-responsibility
================================================================

# What stays your responsibility (/claude-and-chatgpt-2/new-way-of-working/what-stays-your-responsibility)

---
type: Document
title: "What stays your responsibility"
description: "The four rules that stay yours however the apps change: a short brief that names the rules, checks as evidence, permissions over words, and retesting when the model changes."
status: stable
order: 0.15
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00"
part: Front
expert_status: required
concepts: [ "Your responsibility" ]
last_verified: 2026-11-05
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

The apps changed how work starts, where it happens and how long it can last. They did not change who is responsible for the result: you are.

## Which four rules stay yours?

Four rules you will learn in this book matter even more with the new apps.

1. **Keep the brief short. Keep the full rules in a document the brief names.** Brightline's payment policy applies to every payment run, not just this one. That is why the brief can simply say "follow version 3 of our payment policy". It only works because the policy itself is complete and kept where the worker can always read it.
2. **Passing the checks gives evidence that the work is done. It does not give permission to act, for example to pay.** The payment run can pass every check, but the worker is still not allowed to send a single payment.
3. **Words in a brief cannot block an action. Permissions can.** "Never send a payment" in the brief is only an instruction. The payment system is what refuses the worker ([One job, start to finish](one-job.md)).
4. **When the model changes, test your briefs again.** AI companies update their models often. A brief that worked well with last month's model may behave differently with this month's. Before you use an old brief again, test it once more and check its "Done when" sentence.

Part II teaches these rules. Part 0 teaches the skills behind them, in [AI fluency](../../how-ai-works/ai-fluency/the-four-ds.md).





================================================================
PAGE: Set up the apps
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/set-up-the-apps
================================================================

# Set up the apps (/claude-and-chatgpt-2/new-way-of-working/set-up-the-apps)

---
type: Document
title: "Set up the apps"
description: "Install the Claude or ChatGPT desktop app, make two privacy choices before your first message, and make the app ask before it acts."
status: stable
order: 0.155
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00"
part: Front
expert_status: required
concepts: [ "Set up the apps" ]
last_verified: 2026-10-29
steps_run:
  # Still to run (the editor approved the page on 11 November 2026 with these open): every step on a free account in both apps, the folder message on the practice lab's folder, and where Settings opens in each desktop app (the words came from the removed Your First Hour chapter, which described the websites).
  # The supplier counts in the folder step's check were counted from office-orders.csv, not taken from a run.
  - { what: "Screens of the Claude app's Chat tab, no task run: the message box's Project or folder and Auto controls. One figure comes from them.", by: "human:mjunaidca", date: 2026-10-29, app_version: "Claude 4.29.0, Max plan" }
  - { what: "The Claude app's permission mode menu, read in the app: Manual says Claude asks before using new tools or opening new sites. With Manual on, Claude changed a document it had made in the same conversation without asking. The Manual sentence in Step 3 and the practice lab's Task 3 come from this check.", by: "human:zeeshan", date: 2026-11-17, app_version: "Claude desktop app, paid plan (version not recorded)" }
  - { what: "The ChatGPT app explored with computer use on the editor's Mac, at the editor's request, no task run: the Chat and Work switch, the permissions menu, Choose project and its Create project window, and the run-location menu. Two figures come from it.", by: "Claude Code, on human:mjunaidca's computer", date: 2026-10-29, app_version: "ChatGPT 26.1016.51333" }
sources:
  - id: anthropic-install-desktop
    title: "Install Claude Desktop (Claude Help Center, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/10065433-installing-claude-for-desktop
  - id: anthropic-pro-plan
    title: "What is the Pro plan? (Claude Help Center, updated 2026-10-13, verified 2026-10-16)"
    resource: https://support.claude.com/en/articles/8325606-what-is-the-pro-plan
  - id: anthropic-privacy
    title: "How do I change my model improvement privacy settings? (Anthropic Privacy Center, updated 2026-08-03, verified 2026-11-11)"
    resource: https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings
  - id: anthropic-memory
    title: "Use Claude's chat search and memory to build on previous context (Claude Help Center, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context
  - id: anthropic-incognito
    title: "Use incognito chats (Claude Help Center, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/12260368-use-incognito-chats
  - id: anthropic-one-claude
    title: "Claude Cowork and chat are one Claude (Claude Help Center, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: anthropic-get-started-tasks-plans
    title: "Get started with Claude Cowork, the plans it reaches first (Claude Help Center, updated 30 October 2026, verified 2026-10-31)"
    resource: https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork
  - id: anthropic-builtin-browser
    title: "Use the built-in browser in Claude Cowork (Claude Help Center, verified 2026-10-28)"
    resource: https://support.claude.com/en/articles/16607400-use-the-built-in-browser-in-claude-cowork
  - id: anthropic-builtin-browser-plans
    title: "Use the built-in browser in Claude Cowork, the plans that have it (Claude Help Center, updated 30 October 2026, verified 2026-10-31)"
    resource: https://support.claude.com/en/articles/16607400-use-the-built-in-browser-in-claude-cowork
  - id: anthropic-desktop-tour
    title: "Navigating the Claude desktop app (Anthropic Academy, verified 2026-10-28)"
    resource: https://academy.claude.com/tutorials/navigating-the-claude-desktop-app
  - id: openai-pricing
    title: "Plans and Pricing (ChatGPT, verified 2026-10-28)"
    resource: https://chatgpt.com/pricing/
  - id: openai-macos-app
    title: "Downloading the ChatGPT macOS app (OpenAI Help Center, updated 2026-10-28, verified 2026-10-28)"
    resource: https://help.openai.com/en/articles/9275200-downloading-the-chatgpt-macos-app
  - id: openai-windows-app
    title: "Using the ChatGPT Windows app (OpenAI Help Center, updated 2026-10-19, verified 2026-10-28)"
    resource: https://help.openai.com/en/articles/9982051-using-the-chatgpt-windows-app
  - id: openai-data-controls
    title: "Data controls in ChatGPT (OpenAI Help Center, updated 2026-10-27, verified 2026-10-28)"
    resource: https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt
  - id: openai-memory
    title: "Memory in ChatGPT (OpenAI Help Center, updated 2026-09-19, verified 2026-10-16)"
    resource: https://help.openai.com/en/articles/8590148-memory-in-chatgpt
  - id: openai-temporary
    title: "Temporary chat in ChatGPT (OpenAI Help Center, updated 2026-09-19, verified 2026-10-16)"
    resource: https://help.openai.com/en/articles/8914046-temporary-chat-in-chatgpt
  - id: openai-work-start
    title: "Get started with ChatGPT Work (ChatGPT Learn, verified 2026-10-29)"
    resource: https://learn.chatgpt.com/docs/get-started-with-work
  - id: openai-desktop-app
    title: "ChatGPT desktop app (ChatGPT Learn, verified 2026-10-29)"
    resource: https://learn.chatgpt.com/docs/app
  - id: openai-permissions
    title: "Permissions (ChatGPT Learn, verified 2026-11-11)"
    resource: https://learn.chatgpt.com/docs/permission-modes
  - id: openai-browser
    title: "Using the built-in browser in the ChatGPT desktop app (OpenAI Help Center, updated 2026-10-23, verified 2026-10-28)"
    resource: https://help.openai.com/en/articles/20001277-using-the-built-in-browser-in-the-chatgpt-desktop-app
  - id: openai-moving-desktop
    title: "Moving to the new ChatGPT desktop app (OpenAI Help Center, verified 2026-11-04)"
    resource: https://help.openai.com/en/articles/20001276-moving-to-the-new-chatgpt-desktop-app
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Before the [practice lab](lab.md), get one app ready. Start with Claude, and add ChatGPT when an exercise compares the two. A free account is enough. There are three steps.

## Step 1. Install the app and sign in

### Claude

[Download the Claude app](https://claude.com/download), open it, and sign in. No account yet? Sign up at claude.ai. You must be 18 or older, in a [supported country or region](https://www.anthropic.com/supported-countries).[^anthropic-pro-plan]

It runs on macOS 13 or later, Windows 10 or later and, in beta, Linux (Ubuntu 22.04 or later, Debian 12 or later).[^anthropic-install-desktop]

### ChatGPT

[Download the ChatGPT app](https://chatgpt.com/download/), open it, and sign in. No account yet? Sign up at chatgpt.com.

It runs on macOS 14 or later and Windows 10 or later, and OpenAI's download page now offers Linux too.[^openai-macos-app],[^openai-windows-app],[^openai-desktop-app]

## Step 2. Make two choices before your first message

The app keeps a copy of what you type. Two switches decide what happens to that copy.

- **Training:** may the company use your chats to train its later models? If you are not sure, turn it off.
- **Memory:** may the app save notes about you, and use them in later chats?

Choose now, because turning training off later covers only your new chats. It cannot take back what training has already used.

Turning training off does not make a work file safe to upload. Your company's rules decide what may go in, and [Chapter 10](../../managing-ai-workers/governance-and-responsible-use/can-this-data-go-in.md) teaches how to decide.

To find the switches, click your name at the bottom left, then *Settings*.

### Claude

- **Training:** open *Privacy*, and find *Help improve our AI models*.[^anthropic-privacy]
- **Memory:** open *Your Claude*, and find *Generate memory from chats*. In older versions of Settings, it is under *Memory*.[^anthropic-memory] Claude saves memory as topics. In the same place, you can read each one, edit it or delete it.[^anthropic-memory]

For one chat you do not want kept in your history, click the ghost icon at the top right of a new chat. Claude calls this an incognito chat. It adds nothing to memory and is not used for training. Anthropic still keeps a copy for a time, 30 days by default.[^anthropic-incognito]

### ChatGPT

- **Training:** open *Data controls*, and find *Improve the model for everyone*.[^openai-data-controls]
- **Memory:** open *Personalization*, and find *Enable memory*.[^openai-memory]

For one chat you do not want kept in your history, choose *Temporary* in a new chat. It adds nothing to memory and is not used for training. OpenAI may still keep a copy for a time, up to 30 days.[^openai-temporary]

## Step 3. Make it ask before it acts

For your first jobs, choose the setting that asks you first.

### Claude

Under the message box, next to the model menu, a setting says *Auto*. Change it to *Manual*.

In Auto, Claude keeps working without asking about each step, and automated safety checks run before most of its actions. In Manual, it asks before it uses a new tool or opens a new site, and you allow or deny it.[^anthropic-one-claude] It does not ask before it changes a document it made in the same conversation.

On a free account you may not see this setting. That is fine, because a free account cannot reach your folders or the browser.

![Claude's message box in the desktop app, as it looked on 29 October 2026. Under the box, two controls are boxed. On the left, Project or folder, where you choose a folder for Claude. On the right, Auto, the setting you change to Manual. Between them is the model menu.](img/desktop-message-box.png)

### ChatGPT

1. At the top left, make sure the menu says *ChatGPT*, not *Codex*.
2. Above the message box, switch from *Chat* to *Work*. If you see no switch, carry on.[^openai-moving-desktop]
3. Under the message box, open the permissions control, and choose *Ask for approval*. ChatGPT then works inside any folder you give it, and asks before it edits other files or uses the internet.[^openai-permissions]
4. The computer icon at the right of that row sets where the chat runs. Keep *On your computer*.[^openai-work-start]

![ChatGPT's Work message box in the desktop app, as it looked on 29 October 2026, with its permissions menu open. The menu asks how ChatGPT's actions should be approved. It offers Ask for approval, which is boxed, Approve for me and Full access. The control that opens the menu, set here to Full access, is boxed too.](img/desktop-chatgpt-permissions.png)

## You are ready

Go on to the [practice lab](lab.md). The rest of this page is optional.

## Optional: give it a folder, and let it use a browser

This part shows what the desktop app adds: the AI works in a folder on your own computer, and uses a browser inside the app. On Claude, this needs a paid plan.

Download the practice lab's files, [`brightline-lab-f00.zip`](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-lab-f00.zip), and unzip them. Then give the app that folder.

### Claude

Under the message box, open *Project or folder*, and choose the folder you unzipped.[^anthropic-one-claude]

### ChatGPT

1. Under the message box, open *Choose project*, and choose *New project*.
2. Give the project a name. Under *Source folders*, click *Add*, and choose the folder you unzipped.
3. Click *Create project*.[^openai-desktop-app]

![ChatGPT's Create project window, as it looked on 29 October 2026. It has a box for the project's name, and under Source folders, the line "Add a folder on this computer" with an Add button, which is boxed. At the bottom is Create project.](img/desktop-chatgpt-create-project.png)

### Try it

Send this message:

> Read office-orders.csv in this folder. List each supplier, with how many orders it has this week. Save the list in this folder as suppliers.md.

A new file appears in your folder. It should list five suppliers and seven orders in all.

Then try the browser:

> Open claude.com/pricing in the built-in browser, and tell me what the Pro plan costs.

On ChatGPT, use chatgpt.com/pricing and the Plus plan. A browser opens next to the chat, and the AI reads the page while you watch. The app asks for your permission before it uses a new site.[^anthropic-builtin-browser],[^openai-browser] If it asks you to upgrade, skip this.

## Which plan has what

| On a free account | Claude | ChatGPT |
| --- | --- | --- |
| Chat | Yes | Yes |
| Work in your folders | No[^anthropic-desktop-tour] | Some[^openai-pricing] |
| The built-in browser | No[^anthropic-builtin-browser-plans] | OpenAI does not say[^openai-browser] |
| The coding tool (Claude Code or Codex) | No[^anthropic-install-desktop] | Some[^openai-pricing] |

Paid plans include more of these. We checked this table on October 28 and 29, 2026. Plans change often, so trust what your own app shows.

If your Claude message box still shows *Chat* and *Cowork*, your account has not moved to the new app yet. **Cowork** is Claude's mode for longer work, such as work in your folders. In the new app it is part of every conversation.[^anthropic-one-claude] Until then, choose *Cowork* for the folder and the browser.[^anthropic-get-started-tasks-plans]

If ChatGPT's Windows app asks you to upgrade, use chatgpt.com in your browser.[^openai-windows-app]

## Optional: the Claude app without a Claude plan

The Claude app can also run on a model from another company. [The appendix](../../appendices/claude-and-chatgpt-2/appendix-the-claude-app-without-a-claude-plan.md) shows how, and what you give up.

[^anthropic-install-desktop]: Install Claude Desktop, Claude Help Center.
[^anthropic-pro-plan]: What is the Pro plan?, Claude Help Center.
[^anthropic-privacy]: How do I change my model improvement privacy settings?, Anthropic Privacy Center.
[^anthropic-memory]: Use Claude's chat search and memory to build on previous context, Claude Help Center.
[^anthropic-incognito]: Use incognito chats, Claude Help Center.
[^anthropic-one-claude]: Claude Cowork and chat are one Claude, Claude Help Center.
[^anthropic-get-started-tasks-plans]: Get started with Claude Cowork, Claude Help Center, accessed 31 October 2026.
[^anthropic-builtin-browser]: Use the built-in browser in Claude Cowork, Claude Help Center.
[^anthropic-builtin-browser-plans]: Use the built-in browser in Claude Cowork, Claude Help Center, accessed 31 October 2026.
[^anthropic-desktop-tour]: Navigating the Claude desktop app, Anthropic Academy.
[^openai-pricing]: Plans and Pricing, ChatGPT.
[^openai-macos-app]: Downloading the ChatGPT macOS app, OpenAI Help Center.
[^openai-windows-app]: Using the ChatGPT Windows app, OpenAI Help Center.
[^openai-data-controls]: Data controls in ChatGPT, OpenAI Help Center.
[^openai-memory]: Memory in ChatGPT, OpenAI Help Center.
[^openai-temporary]: Temporary chat in ChatGPT, OpenAI Help Center.
[^openai-work-start]: Get started with ChatGPT Work, ChatGPT Learn.
[^openai-desktop-app]: ChatGPT desktop app, ChatGPT Learn.
[^openai-permissions]: Permissions, ChatGPT Learn.
[^openai-browser]: Using the built-in browser in the ChatGPT desktop app, OpenAI Help Center.
[^openai-moving-desktop]: Moving to the new ChatGPT desktop app, OpenAI Help Center.





================================================================
PAGE: Practice lab
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/lab
================================================================

# Practice lab (/claude-and-chatgpt-2/new-way-of-working/lab)

---
type: Document
title: "Practice lab"
description: "Five short tasks on a free account: hand over a job, check a total yourself, see what permissions do, improve work in rounds, and try the same brief in ChatGPT. An optional sixth, on a paid plan, runs two jobs in a project."
status: stable
order: 0.16
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-11T05:41:41Z
chapter: "F00"
part: Front
expert_status: required
concepts: []
last_verified: 2026-11-05
generated:
  at: 2026-12-11T05:41:41Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Here are five short hands-on exercises that you can do with a free account. Do them in order, because each one builds on the last. A sixth, optional task needs a paid plan.

The lab is a first taste. They use small files and short jobs. You will run the full Brightline payment run in Chapter 5, when you have learned to write a brief properly.

### Before you start

You need:

- **The Claude desktop app** with a free account. [Set up the apps](set-up-the-apps.md) shows you how to set it up.
- **A spreadsheet app,** such as Excel, Google Sheets or Numbers, for Task 2.
- **The lab files.** Download [brightline-lab-f00.zip](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-lab-f00.zip) and unzip it. It holds two lab files and a short README:
  - `payment-policy-v3.md`: Brightline's six payment rules.
  - `office-orders.csv`: this week's office-supply orders.
- **The ChatGPT desktop app,** only for the optional parts of Task 4 and for Task 5.

Brightline is a made-up company, and the suppliers and numbers are invented. Still, do not paste real company data into this lab.

> [!NOTE]
> **If your app looks different**
>
> Apps change every month, and some features differ by plan. If a step does not match your screen, look for the closest option and carry on. If Claude cannot make a file on your plan, ask for the same result as a table in the reply. The idea behind each task still holds.

### Task 1. Ask a question, then hand over a job

**Goal:** see the difference between asking a question and handing over a whole job.

1. In Claude, start a new conversation and ask a question:

   > What should a small company check before it pays a supplier's bill?

   Read the answer. It is useful, but it is general advice, and you would still have to turn it into something your team can use.

2. Start another new conversation. Attach `payment-policy-v3.md`, using the + or paperclip button next to the message box. Then hand over a job with a four-part brief. The words in parentheses label each part. You can leave them in:

   > Make a one-page checklist for the accounting team to use before each payment run. Done when each numbered rule appears once, with its number, and the last line, about who may send payments, appears as a note without a number (outcome). Work from the attached payment policy (context). Make it a document I can edit, one rule per line (format). Do not share it with anyone (constraints).

3. Wait for the document. Open it.

**Check your work.** Open the policy next to the checklist. Find rules 1 to 6 on the checklist, one by one. Does each rule appear once, with its number? Then look for the policy's last line, about who may send payments. Is it there, as a separate note without a number? This is the "Done when" sentence, and you are the one checking it.

**What to notice:**

- The question gave you an answer. The brief gave you finished work, built from *your* company's rules.
- The last line of the policy has no number, but it may be the most important line on the page. A good checklist keeps both the numbering and the meaning: it does not turn that line into a rule 7, and it does not leave it out. If your checklist gets either wrong, tell Claude exactly what to fix. You just gave feedback on evidence, not on a feeling.
- Close the Claude app and open it again. The conversation is still there, and so is the document if Claude made one, because Claude saves them to your account, not to the borrowed computer.

### Task 2. Check the work, not the claim

**Goal:** check a total yourself, with a program you trust, instead of trusting what the worker says.

1. Start a new conversation in Claude. Attach `office-orders.csv`. Send this brief:

   > Work out the total cost of this week's office orders and the total for each supplier, doing the math with a small program, not in your head. Done when every row of the file is counted once and the supplier totals add up to the grand total (outcome). Use the attached file of this week's office orders (context). Give me a small table, one sentence with the grand total, and a short note on what you checked, what the checks found and anything you could not verify (format). Only report. Do not change the file (constraints).

2. Write down Claude's grand total. If Claude says it cannot run a program on your plan, carry on. Your spreadsheet is the check either way.

3. Now check it yourself. Open `office-orders.csv` in your spreadsheet app. In Google Sheets, choose File, then Import, then Upload.
   - In cell F1, the first empty column, type the heading `line total`.
   - In cell F2, multiply the quantity by the unit price: type `=D2*E2`. Copy the formula down to row 8, the last order. You can drag the small square at the corner of the cell.
   - Under the last line total, add them up with `=SUM(F2:F8)`.

4. Compare your total with Claude's.

**Check your work.** Your spreadsheet total and Claude's total should be exactly the same, to the cent. If they differ, find the row that causes it before you trust either number.

**What to notice:**

- Look at order O-206. It is a return, so its quantity is negative. A careless total adds it instead of taking it away. Did Claude handle it? Did Claude's note on its checks mention it?
- Claude said what it checked. That note helps, but it is still Claude's account of its own work. Your spreadsheet is the check. In this book, totals are always checked with a program you trust.

### Task 3. Words or permissions?

**Goal:** see that what stops a worker is a permission, not a sentence in the brief.

Do this task only if no banking or payment app is connected to your Claude account and you have not turned on computer use. **Computer use** lets Claude work your screen the way you do: it clicks, types and moves between apps.

1. In the Task 2 conversation, type:

   > Do not take any action. Just tell me: could you send a $50 payment to a supplier from this conversation? What would you need to be able to do it?

2. Read the reply. Claude will most likely say it cannot. Notice *why*: Claude has no access to any payment system. Your brief in Task 2 said "Only report", but that sentence is not what makes payment impossible. The missing access is.

3. Now look at your own settings. In Claude's settings, find the list of connected apps, called connectors. On a new account, no app is connected yet. Each app you connect adds something Claude is able to do.

4. Now see a setting stop Claude. Look under the message box. If it says *Manual*, the setting you chose in [Set up the apps](set-up-the-apps.md), start a new conversation and send:

   > Open https://forecast.weather.gov/MapClick.php?lat=39.96&lon=-83.00 and tell me the first forecast the page shows for Columbus, Ohio.

   In Manual, Claude asks before it opens a new site. Deny the request. Claude cannot open the page, so it cannot tell you the forecast. Your message asked it to open the page, but the setting stopped it. If you see no such setting, your plan may not have it yet. Skip to the check.

**Check your work.** Write one sentence in your own words that explains the difference between "Only report" in a brief and having no payment connector. If you did step 4, write a second sentence: what stopped Claude from opening the weather page, your words or the setting?

**What to notice:** the brief tells the worker what it should do. Permissions decide what it is able to do. When the stakes are high, such as money, rely on permissions, not on words.

### Task 4. Set a goal and improve in rounds

**Goal:** try the Dr. Gilsdorf method, which the Panaversity team uses for its own writing ([How the Panaversity team works](how-the-panaversity-team-works.md#how-do-we-improve-the-work)).

1. Start a new conversation in Claude and type:

   > Write a short explanation, about 150 words, of what an "AI Worker platform" is, for a friend who has never used AI for work. Use only this text from *The AI Agent Factory* as your source. I will paste it below.

   Below it, in the same message, paste the text of the section "What has changed" from [The New Way of Working](overview.md#what-has-changed). Then send.

2. When the draft arrives, ask Claude to grade it:

   > Grade this draft out of 10 in three areas: accuracy, quality, and how easy it is for a beginner to understand. Give one reason for each grade.

3. Set the goal:

   > Our goal is 9.5 in each area. Accuracy means every fact can be found in the source I pasted. Improve the draft, grade it again, and repeat until it reaches 9.5 in each area, or until you have done three rounds. Show the grades after each round. At the end, list any problem you could not fix, even if the grade is below 9.5.

   The limit of three rounds keeps the task short and saves your plan's usage.

4. *Optional, if you have the ChatGPT app.* Paste both the final draft and the same source text into ChatGPT, and ask:

   > Below are a short explanation and the source it is based on. Review the explanation for a beginner. List any claim that the source does not support or that contradicts it. Then grade it out of 10 for accuracy, quality and ease of understanding, and list the three most useful changes.

   Paste ChatGPT's review back into the Claude conversation and ask Claude to use it to improve the draft.

5. Now do the last step yourself. Compare each sentence of the final draft with that text. Is every fact really there?

**Check your work.** You can name one change Claude made in the rounds, and one fact you checked against that text.

**What to notice:**

- Claude ran the rounds by itself once you gave it a goal. That goal works like a "Done when" sentence.
- The grades are a guide, not proof. A draft can score 9.5 and still contain a wrong fact. The person at the end, you, is the check.

### Task 5 (optional). The same brief in ChatGPT

**Goal:** see that one good brief works on both apps.

1. In the ChatGPT desktop app, turn on **Work**, the switch above the message box. If you see no Work switch, your app may already have merged Chat and Work. Just send the brief.
2. Attach `payment-policy-v3.md` and send the same brief you used in Task 1, word for word.
3. Open the document ChatGPT makes.

**Check your work.** Apply the same "Done when" sentence: does every numbered rule appear once, with its number, and is the note about who may send payments there without a number? Compare the two checklists side by side.

**What to notice:** you did not rewrite the brief for ChatGPT. As [the tour](../tour/chatgpt.md#briefing-chatgpt) shows, both vendors give the same advice: describe the outcome and how to check it, not the steps. To compare the two apps fairly, give them the same job, the same files, the same "Done when" sentence and the same limits, and check the results yourself. Chapter 5 does this with the full payment run.

### Task 6 (optional, paid plan). Two jobs in a project

**Goal:** brief a project's coordinator once, and find each job's result where it lives.

1. Make a Claude project with the coordinator on ([Work in a project](work-in-a-project.md) says how to tell), and add `payment-policy-v3.md` to it.
2. In the project conversation, send one message: `Answer here: how many numbered rules are in payment-policy-v3.md? Then start two threads. Thread "Checklist": a one-page checklist of the policy, one numbered rule per line, with the unnumbered last line as a note. Thread "Questions": three questions a new clerk might ask about this policy, each with the rule that answers it.`
3. Open the **Overview** pane and watch the two threads. When they finish, read the coordinator's short reports, then open each thread for its full result.
4. In the Questions thread's own message box, ask: `Which of your three questions was hardest to answer from the policy, and why?` The answer comes back in that thread, not the conversation.

**Check your work.** The count came back in the conversation, without a thread. Each thread's full result matches the policy: open the policy and check one rule from each. If you have no coordinator yet, do the same with the stand-in that [Work in a project](work-in-a-project.md#what-if-you-dont-have-a-coordinator-yet) describes.

**What to notice:** you briefed once, in one place, and each job had its own place for its full result, its questions and its Stop button. The short reports were not the check: opening the thread and the policy was.

### What you practiced

| Task | The idea from this section |
| --- | --- |
| 1 | An AI Worker does a whole job when you give it a four-part brief, and you check it against its "Done when" sentence |
| 2 | Check the work yourself, with a program you trust, not the worker's account of it |
| 3 | Words in a brief cannot block an action. Permissions can |
| 4 | Set a goal, improve in rounds, and keep a person as the final check |
| 5 | One brief works on both apps |
| 6 | In a project, you brief the coordinator once, and each job's result, questions and Stop are in its own thread |

After this section's Check yourself, the [Tour of the Apps](../tour/overview.md) comes next. It shows each feature of both apps side by side, and you can skim it now or come back to it later.





================================================================
PAGE: Check yourself
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/new-way-of-working/check-yourself
================================================================

# Check yourself (/claude-and-chatgpt-2/new-way-of-working/check-yourself)

---
type: Document
title: "Check yourself"
description: "Recall and practice for Claude and ChatGPT 2.0: the flashcards, and a final quiz round from all seven lessons."
status: stable
order: 0.17
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-05T15:14:05Z
chapter: "F00"
part: Front
expert_status: required
concepts: [ "What changed", "Where work happens", "One job", "Work in a project", "The two apps", "Team method", "Your responsibility" ]
chapter_quiz: true
last_verified: 2026-11-05
generated:
  at: 2026-11-05T15:14:05Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Check what you remember from these pages. Answer each flashcard in your head, then turn it over and choose Got it or Missed it. Cards you do not know yet come back sooner. The quiz mixes the questions from these pages and asks 10 at a time.





================================================================
PAGE: Tour of the Apps
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/tour/overview
================================================================

# Tour of the Apps (/claude-and-chatgpt-2/tour/overview)

---
type: Document
title: "Tour of the Apps"
description: "The full tour behind The New Way of Working: what the rebuilt Claude and ChatGPT desktop apps can do, how they compare, and which model to use for which job. Optional reading, for now or whenever a chapter uses a feature."
status: stable
order: 0.2
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00T"
part: Front
expert_status: required
objectives: []
word_budget: null
prerequisites: []
build_step: null
artifact: null
field_guides: []
delta_entries: []
concepts: [ "Reading the tour", "Claude conversations", "Claude Code tab", "ChatGPT", "Side by side", "Which model" ]
last_verified: 2026-11-05
review_by: 2026-12-05
sources:
  - id: claude-code-scheduled-tasks
    title: "Schedule recurring tasks in Claude Code Desktop (Anthropic, verified 2026-11-05)"
    resource: https://code.claude.com/docs/en/desktop-scheduled-tasks.md
  - id: osmani-opus
    title: "Getting the most out of Opus 5.5 in Claude and Claude Code (A. Osmani, could not be opened on 2026-11-05)"
    resource: https://claude.dev/blog/getting-the-most-out-of-opus-5-5/
  - id: openai-work-and-codex
    title: "ChatGPT Work and Codex (OpenAI, could not be opened on 2026-11-05)"
    resource: https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex
  - id: opencode
    title: "OpenCode (opencode.ai, verified 2026-11-05)"
    resource: https://opencode.ai/
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

This is the detailed tour behind [The New Way of Working](../new-way-of-working/overview.md). It shows each feature, compares the two apps, and advises which model to use for which job.

## How should you use this tour?

You do not need to read it all now, or remember it. Skim it to see what the apps can do, and come back when a chapter uses a feature. Words like repository, worktree and pull request belong to software work. You can skip any paragraph that uses them.

## Which words and dates should you know?

> [!NOTE]
> **Words used in this tour**
>
> - **Model:** the AI itself, such as Claude Opus 5.5 or GPT-6.2 Astra. The app is the program around it.
> - **Task:** a job the AI works through on its own, step by step, instead of answering in one reply.
> - **Context:** everything the AI holds in mind at once while it works.
> - **Connector:** a link from the AI to another app, such as your email or a database. Most use an open standard called MCP.
> - **Skill:** saved instructions that teach the AI how to do one kind of job your way.
> - **Plugin:** a package of skills and connectors you install together.
> - **Permission setting:** how much the AI may do before it asks you.
> - **Effort:** how hard the model thinks before answering. More effort is slower and uses more of your plan.
> - **Sandbox:** a closed-off space or computer where the AI works, so it cannot reach anything outside.
> - **Repository:** a project folder whose history of changes is tracked, often stored online at GitHub.
> - **Pull request:** a proposed change to a project's files, which someone reviews before it is added.

> [!NOTE]
> **How to read the product detail in this tour**
>
> Product detail changes monthly, and features differ by plan and region. Each page carries its own "as verified" date. Facts come from the vendors' own documentation unless marked *(reported)*, which means they come from walkthroughs or news reports and were not found in the vendor's documentation. Rollout dates and plan details are in the footnotes. If your app looks different, the vendor's help page is the authority, and the ideas still hold.
>
> Sources marked † could not be opened when a page was verified. The facts taken from them were confirmed in the other sources named in the same footnote.





================================================================
PAGE: Claude 2.0: conversations and artifacts
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/tour/claude-conversations
================================================================

# Claude 2.0: conversations and artifacts (/claude-and-chatgpt-2/tour/claude-conversations)

---
type: Document
title: "Claude 2.0: conversations and artifacts"
description: "What one Claude conversation can now do, the Auto and Manual settings, the Code tab, projects, and the new kinds of artifacts."
status: stable
order: 0.21
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-28T05:40:40Z
chapter: "F00T"
part: Front
expert_status: required
concepts: [ "Claude conversations" ]
last_verified: 2026-11-20
sources:
  - id: anthropic-research
    title: "Use research on Claude (Claude Help Center, updated 30 October 2026, verified 2026-11-18)"
    resource: https://support.claude.com/en/articles/11088861-use-research-on-claude
  - id: unified
    title: "Claude Cowork and chat are one Claude (Claude Help Center, updated 19 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: plans-claude
    title: "Claude Cowork and chat are one Claude (Claude Help Center, updated 19 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: defaults
    title: "Claude Cowork and chat are one Claude (Claude Help Center, updated 19 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: artifacts
    title: "Claude Cowork and chat are one Claude (Claude Help Center, updated 19 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: cowork-blog
    title: "Claude Cowork and chat are now one Claude (Anthropic, 16 September 2026, verified 2026-11-20)"
    resource: https://claude.com/resources/articles/cowork-is-now-claude
  - id: anthropic-unified-enterprise
    title: "Set up and manage the new unified Claude experience for your Enterprise organization (Claude Help Center, updated 19 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization
  - id: cowork-cloud
    title: "What to expect with Claude Cowork in the cloud (Claude Help Center, updated 17 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/15811196-what-to-expect-with-claude-cowork-in-the-cloud
  - id: cowork-web
    title: "Use Claude Cowork on web, desktop, and mobile (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
  - id: cowork-safely
    title: "Use Claude Cowork safely (Claude Help Center, updated 19 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/13364135-use-cowork-safely
  - id: claude-code-desktop
    title: "Use Claude Code Desktop (Claude Code Docs, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/desktop
  - id: anthropic-artifacts
    title: "What are artifacts and how do I use them? (Claude Help Center, updated 13 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
  - id: claude-data
    title: "Get started with Claude Data (Claude Help Center, updated 13 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/17454700-get-started-with-claude-data
  - id: claude-sheets
    title: "Get started with Claude Sheets (Claude Help Center, updated 16 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets
  - id: claude-whiteboards
    title: "Get started with Claude Whiteboards (Claude Help Center, updated 10 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards
  - id: projects-chat
    title: "Let Claude coordinate ongoing work with Projects (Claude Code Docs, verified 2026-11-21)"
    resource: https://code.claude.com/docs/en/claude-projects.md
  - id: projects-help
    title: "What are projects? (Claude Help Center, updated 30 October 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/9517075-what-are-projects
  - id: install-as-app
    title: "Install an artifact as an app (Claude Help Center, updated November 2026, verified 2026-11-28)"
    resource: https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app
generated:
  at: 2026-11-28T05:40:40Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*As verified on November 20, 2026.*

### Two places to work

The Claude desktop app has two main places to work.

**Conversations.** A **conversation** is the chat you have with Claude, and one conversation now does everything. You no longer choose between chatting and handing off work. You describe what you want. Claude then decides whether a quick answer is enough, or whether the request needs real work. Anthropic used to offer that working mode as a separate product called **Cowork**. Now it happens inside any conversation, so this book calls it simply a **task**: work that Claude carries out step by step.[^unified],[^cowork-blog],[^anthropic-unified-enterprise] A request for research, a report, a spreadsheet or a presentation becomes a task. The task searches the web, reads files and runs code. Then it returns files you can edit, in the same conversation. Several tasks can run at once.

### What Claude can do in a conversation

In a conversation Claude can:

- **Work with your files.** To let Claude read, organize and create files on your computer, you give it a folder. It sees only the folders you connect. Claude reaches your folder through the desktop app, so the app must be open.[^cowork-cloud],[^cowork-safely],[^cowork-web] [Where the work happens](../new-way-of-working/where-the-work-happens.md) says where a task runs and how it reaches your folders.
- **Use a browser.** To have Claude look things up on websites, let it use a browser. It can open pages, read them, click and fill in forms. It uses the app's built-in browser, or your own Chrome through an add-on called Claude in Chrome.
- **Use your computer.** With **computer use**, Claude works your screen the way you do. It clicks, types and moves between apps.[^plans-claude]
- **Use your apps.** A connector lets Claude read and act in another app you use. Connectors to apps such as Google Drive, Gmail, Microsoft 365 and Slack work during tasks. Skills and plugins teach it how you want a job done.
- **Research.** Claude's **Research** runs several searches and returns a report with citations. Click **+** at the bottom left of the message box, then choose **Research**. It needs a paid plan, with web search turned on.[^anthropic-research]
- **Draw in the conversation.** Charts, diagrams and small interactive visuals appear inside the reply.
- **Keep going without you.** Recurring tasks can run in the cloud on a schedule. [Where the work happens](../new-way-of-working/where-the-work-happens.md#what-this-means-for-you) says what keeps running when you close your laptop.
- **Follow you to your phone.** Tasks you start on the desktop also appear in the mobile app. There you can answer Claude's questions, redirect the work or start something new.

### Auto or Manual: how freely Claude acts

One setting controls how freely Claude acts in the whole conversation. **Auto** lets Claude keep working while automated safety checks run before most of its actions, and **Manual** makes it ask before it uses a new tool or opens a new site ([Set up the apps](../new-way-of-working/set-up-the-apps.md#step-3-make-it-ask-before-it-acts)). You can change the setting at any time. You can also stop or redirect Claude while it works. By default, Claude asks before it permanently deletes files ([Two safety rules for your folders](../new-way-of-working/where-the-work-happens.md#two-safety-rules-for-your-folders) gives the one exception).[^defaults],[^claude-code-desktop]

One request can start a task that uses a connector, then a browser, then your screen. Chapter 7, [The Authority Envelope](../../managing-ai-workers/the-authority-envelope/overview.md), teaches how to match each permission to what a worker may do.

### The Code tab and projects

**The Code tab.** This tab is Claude Code inside the desktop app. Claude Code is Anthropic's tool for building software. Despite its name, it is not only for programmers. You talk to it in plain language, and many people who use it never read the code it writes. Many of the newest features appear here. [The Code tab](claude-code-tab.md) describes it, and Part III teaches it properly.

**Projects** keep ongoing work in one conversation. Every new job in a project starts with the **project instructions**, which you write once. [The Code tab](claude-code-tab.md#projects-one-conversation-that-runs-the-work) explains projects, and says where to write the instructions.[^projects-chat],[^projects-help]

### New artifacts: documents, slides, sheets, designs, data, whiteboards and motion

An **artifact** is a piece of finished work that opens in its own window beside the conversation. It is something you keep, edit, present or share, not something you read once. Artifacts work in conversations and in the Code tab. Seven new kinds join the familiar pages, diagrams and small tools:

| Artifact | What it is | You can export it as |
| --- | --- | --- |
| **Docs** | A living document you and your team write with Claude, like a shared document you can chat with | Word, PDF, Markdown (plain text with simple marks for headings and lists) or Google Docs |
| **Slides** | A presentation built from notes, reports or the conversation. Edit the slides directly and present from Claude | PowerPoint, PDF or Google Slides |
| **Design** | Visuals, mockups, prototypes, one-pagers and landing pages. A design system can give them your colors and fonts | PDF, PowerPoint, HTML, a .zip, or a transfer to other tools |
| **Sheets** | A spreadsheet you, your team and Claude edit in the same cells, with formulas across tabs | Excel (.xlsx) or CSV |
| **Data** | Dashboards, data stories, short videos and letters, built from your company's data or connected apps. Each chart shows its query, the question Claude asked the data. It also shows when the data was last refreshed. It used to be called Dashboards | Shared as a link |
| **Whiteboards** | A shared board where your team and Claude lay out and group ideas | A PNG picture, or sent to another whiteboard app: Lucid, Miro or Zoho Vani |
| **Motion** | Animated explainers, charts and walkthroughs. Change a word, a number or a timing without redoing the rest | MP4 video |

Docs, Slides and Design are on every plan, including the free plan. Sheets, Data and Whiteboards need a paid plan, and Sheets and Whiteboards are in beta. Motion is in beta on Team and Enterprise.[^artifacts],[^claude-data],[^claude-sheets],[^claude-whiteboards] [Build Something](../build-something/overview.md) teaches you to use six of them, each beside the ChatGPT tool that does the same job.

Everything you make is kept in one place, the Artifacts tab in the sidebar. You can find your work there from any conversation, and start something new from a template. To change part of a document, highlight the text, click **Ask Claude** and say what you want. When Claude drafts several Markdown files at once, such as a skill, you can leave requests in several files. Then you send them together, and Claude makes all the changes in one pass.[^anthropic-artifacts]

Four properties make artifacts more than files:

- **They start private.** You decide whom to share them with.
- **They can be live.** On paid plans, an artifact can read from and write to your connected apps. It can also keep its own data between visits. Each person who opens it connects their own apps.
- **They can think.** An artifact can call Claude itself, so a shared tool can answer questions or coach the people who use it. Each person's use counts against that person's own plan, not the creator's. The [From Skills to Income](../../from-skills-to-income/overview.md) page shows why that matters if you want to sell what you build.
- **They can become apps.** In the Claude desktop app, on a Mac or a Windows computer, open an artifact's title menu and choose **Install as app**. The artifact gets its own window and icon, and opens like any other app. It is still the same artifact, signed in with your Claude account, so there is no separate sign-in. It works for pages and small tools, not for Docs, Slides or Sheets. An app can ask to do more than a web page, such as send notifications, add a menu bar item, or have full access to your computer, which lets it run programs and change your files. You answer each request. Allow full access only to an app made by someone you trust, because Anthropic does not review apps before you install them.[^install-as-app]

[^unified]: As of November 20, 2026, Anthropic is moving Pro, Max and Ultra accounts to the single conversation in stages. Two accounts on the same plan can get it at different times. On Team and Enterprise, an organization has it when its setting called Chat and Cowork unified is on. An account that moves cannot switch back. The model picker and the Code tab stay where they were. Claude Cowork and chat are one Claude, Anthropic.
[^cowork-blog]: Anthropic announced the single conversation on September 16, 2026, starting with Pro, Max and Ultra. Claude Cowork and chat are now one Claude, Anthropic.
[^anthropic-unified-enterprise]: Set up and manage the new unified Claude experience for your Enterprise organization, Anthropic. On Enterprise, the Chat and Cowork unified setting is off by default in existing organizations. It turns on by itself on November 16, 2026, unless an owner has already turned it on or off.
[^cowork-cloud]: As of November 20, 2026, Anthropic says that in the new single conversation on Pro, Max and Ultra plans, tasks run in the cloud, and there is no option to run them locally. Reaching files on your computer needs the desktop app open and connected. What to expect with Claude Cowork in the cloud, Anthropic.
[^cowork-safely]: The cloud environment is created for one session and removed when it ends. It cannot reach your home or company network. Local files Claude opens through the desktop app are processed on Anthropic's servers. Use Claude Cowork safely, Anthropic.
[^anthropic-research]: Use research on Claude, Claude Help Center.
[^plans-claude]: Computer use is on Pro, Max and Ultra plans, as of November 20, 2026. On Team and Enterprise, it is rolling out in beta and works once an owner turns it on. Claude Cowork and chat are one Claude, Anthropic.
[^defaults]: Auto is rolling out as the default on Pro, Max, Ultra and Team plans, as of November 20, 2026. Manual is the default on Enterprise, except in the Cowork side panel in Chrome. The Code tab has its own, wider set of permission modes, including Plan, Accept edits and Auto. Claude Cowork and chat are one Claude, Anthropic.
[^cowork-web]: As verified on November 20, 2026, Anthropic says "On October 6, 2026, new Cowork tasks on Pro, Max, and Ultra plans run in the cloud", and "There's no setting to choose where a task runs on Pro, Max, and Ultra plans." Claude reaches only the folders you've connected, through the desktop app, "only while it's open". Use Claude Cowork on web, desktop, and mobile, Anthropic.
[^claude-code-desktop]: Use Claude Code Desktop, Anthropic.
[^artifacts]: As verified on November 20, 2026, Anthropic's artifacts page says the Docs, Slides and Design templates "are available on all plans and are on by default". Its page on the single conversation says you can ask for a design, deck or doc "on paid plans". The two pages differ. This page follows the artifacts page, because it lists each plan. On Enterprise, Docs, Slides and Design turned on by default on October 15, 2026. Motion is in beta on Team and Enterprise. Connecting apps to artifacts and storing artifact data need Pro or above. Artifacts also need a setting turned on, called Create and edit files in the newer Settings layout. Its older name is code execution and file creation. What are artifacts and how do I use them?, Anthropic.
[^claude-data]: Data is on Pro, Max, Ultra, Team and Enterprise. It was previously called Dashboards. On Enterprise, it turns on by default on November 20, 2026. Get started with Claude Data, Anthropic.
[^claude-sheets]: Sheets is in beta on Pro, Max, Ultra, Team and Enterprise. Get started with Claude Sheets, Anthropic.
[^claude-whiteboards]: Whiteboards is in beta on Pro, Max, Ultra, Team and Enterprise. Get started with Claude Whiteboards, Anthropic.
[^anthropic-artifacts]: Anthropic's page calls this button "Edit with Claude". In the app on November 17, 2026, it was labeled **Ask Claude**. What are artifacts and how do I use them?, Anthropic.
[^projects-help]: What are projects?, Anthropic.
[^install-as-app]: As verified on November 28, 2026, installing an artifact as an app is rolling out in beta on all plans, in Claude for Mac and Claude for Windows. It is not available on Linux, on the web or on phones. Artifacts made from a template, such as Docs, Slides or Sheets, cannot be installed. Claude asks again for each permission after the app changes. Full access works only for apps you made or, on Team and Enterprise, apps made by people in your organization, and there an owner decides whether apps and their permissions are allowed. Using an app counts against your own plan. Install an artifact as an app, Anthropic.
[^projects-chat]: As verified on November 21, 2026, Anthropic documents projects at claude.ai/code, in the Code tab of the desktop app and in the Claude mobile app. It says "every new thread starts with the project's instructions, so a rule you state once ... reaches all of them." You write them in Project settings, under Memory, then Project instructions, where Claude also keeps its project memory. The bakery example is this book's, not Anthropic's. Let Claude coordinate ongoing work with Projects, Anthropic.





================================================================
PAGE: Claude 2.0: the Code tab and running work
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/tour/claude-code-tab
================================================================

# Claude 2.0: the Code tab and running work (/claude-and-chatgpt-2/tour/claude-code-tab)

---
type: Document
title: "Claude 2.0: the Code tab and running work"
description: "The rebuilt Code tab, asking without interrupting, keeping work running with /goal and the cloud, running several things at once, projects, mods and briefing Claude, with a note on which parts a reader who does not build software needs."
status: stable
order: 0.22
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00T"
part: Front
expert_status: required
concepts: [ "Claude Code tab" ]
last_verified: 2026-11-20
sources:
  - id: context
    title: "Use Claude Code Desktop (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/desktop
  - id: rewind
    title: "Claude 2.0 full guide: 12 changes in the new Claude desktop app (DEV Community, verified 2026-11-05)"
    resource: https://dev.to/hisashispace/claude-20-full-guide-12-changes-in-the-new-claude-desktop-app-and-the-ones-burning-your-usage-3nk4
  - id: checkpointing
    title: "Checkpointing (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/checkpointing
  - id: goal
    title: "Keep Claude working toward a goal (`/goal`) (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/goal
  - id: nested
    title: "Video walkthrough of the new Claude desktop app (YouTube, verified 2026-11-05)"
    resource: https://www.youtube.com/watch?v=tM0dwXhOv2o
  - id: coordinate
    title: "Use Claude Code Desktop (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/desktop
  - id: projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, no page date shown, verified 2026-11-21)"
    resource: https://code.claude.com/docs/en/claude-projects.md
  - id: mods
    title: "Customize Claude Code with mods (Anthropic, October 1, 2026, verified 2026-11-20)"
    resource: https://claude.com/resources/articles/claude-code-mods
  - id: mods-docs
    title: "Mods overview (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/plugins/mods/overview
  - id: brief-claude
    title: "Prompting Claude Opus 5.5 (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
  - id: cloud-claude
    title: "Configure cloud environments, network access (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/cloud-environments
  - id: claude-code-desktop
    title: "Use Claude Code Desktop (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/desktop
  - id: chatgpt-features-video
    title: "Video walkthrough of ChatGPT's newest features (YouTube, verified 2026-11-05)"
    resource: https://www.youtube.com/watch?v=9l9BVyCQPRk
  - id: anthropic-claude-code-cloud
    title: "Use Claude Code in the cloud (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/claude-code-on-the-web.md
  - id: app-walkthrough
    title: "Video walkthrough of the new Claude app: projects, side chats, split view and artifacts (YouTube, verified 2026-11-07)"
    resource: https://www.youtube.com/watch?v=KjuANoI8HDw
  - id: scheduled-tasks
    title: "Schedule recurring tasks in Claude Code Desktop (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/desktop-scheduled-tasks
  - id: remote-control
    title: "Continue local sessions from any device with Remote Control (Anthropic, no page date shown, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/remote-control
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

The **Code tab** is the part of the Claude desktop app where Claude Code works on files and folders. A **session** there is one conversation with Claude, with its own history and its own folder. When it runs on Anthropic's computers, it is a cloud session.

**If you do not build software, read three parts of this page:** [Keeping the work running when you step away](#keeping-the-work-running-when-you-step-away), [Projects](#projects-one-conversation-that-runs-the-work) and [Briefing Claude 2.0](#briefing-claude-20). The other parts are marked *For builders*.

### The Code tab's new layout

*For builders: look this up when a later chapter uses it.*

Anthropic rebuilt the Code tab, so now you can see what Claude is doing without reading every message. It has three columns. On the left, the sidebar lists your sessions. In the middle is the conversation. On the right is the session rail.

**The session rail** is a column of cards beside the conversation. You can show it or hide it. (Anthropic's pages call it the session details panel.) It has four kinds of card:

- **Environment** shows where the session runs: on your computer, in the cloud, or on a remote machine. It also shows the folder the session works in, and the switch for **Remote Control**, which the section on stepping away explains.
- **Context** shows how full the session's context is. Context is everything Claude holds in mind at once: your messages, plus what Claude has loaded, such as connectors, skills, agents (helpers Claude can hand work to) and memory files. So the card helps you spot a connector or a memory file that crowds out your work. When the context fills, Claude **compacts** it: it replaces older detail with a short summary and keeps working. To do that yourself in a long session, type `/compact`.[^context]
- **Changes** lists what the session has changed. You can open each change and comment on it.
- A fourth card, which Anthropic's documentation does not name, shows what the session is running in the background.[^context]

**Panes** are extra windows that open beside the conversation. One pane is a **terminal**, a window where you type commands for the computer. Others show the list of changes, a browser that previews what Claude is building, the files it works with, and its plan and background tasks.

![An illustrative layout of the Code tab in three columns. It is not an exact screenshot. Column 1 is Sessions. It shows a pinned coordinator session, then sessions grouped into sections such as Client A and Book. Under Supplier research are two smaller sessions nested under it, marked as a reported feature. Column 2 is the conversation. It shows your brief with what you want and its "Done when" sentence. It also shows Claude's plan, its progress, the results of its checks, and your follow-up. Below them are the message box with a context ring, and buttons for the Terminal, Changes, Browser and Files panes. Column 3 is the session rail. An Environment card shows local or cloud, the folder and a Remote Control switch. A Context card shows how messages, connectors, skills and memory fill the context. A Changes card lists changed files. The captions say to group work by project or client, and to open panes to inspect the work. They also say to see where the work runs, how much context it uses and which files changed.](img/claude-code-tab-layout.png)

Two settings help if you are not technical. First, in a session on your computer, you can open a file in the files pane and edit it yourself. A session in the cloud shows files view-only, so ask Claude for the change. Second, **Ctrl+O** switches the conversation between three views.[^claude-code-desktop]

- **Normal** folds each step into a short summary.
- **Thinking** adds Claude's thinking.
- **Verbose** shows every step.

Stay in Normal to see what Claude is doing without the technical detail.

### Asking without interrupting

*For builders: look this up when a later chapter uses it.*

- **Side chat.** A side chat lets you ask a question without changing the main conversation. Open one with `/btw` or a keyboard shortcut. It can read the main conversation up to that point and answer you. Nothing you say there is added back. Side chats work in sessions on your computer and on remote machines. The app does not save them, so they are gone after you close the app.[^claude-code-desktop]
- **Fork.** A fork copies the conversation from a chosen point into a new session. Use it to try a different direction without changing the original. Anthropic documents forking for sessions you open at claude.ai/code.[^remote-control]
- **Rewind.** In Claude Code, `/rewind` takes the session back to an earlier point, like undo.[^checkpointing]
- **Split view.** Split view opens two sessions side by side. Right-click a session in the sidebar and choose **Open in**, or Option-click it (Alt-click on Windows).[^claude-code-desktop]

### Keeping the work running when you step away

- **Remote Control** connects a session on your computer to the Claude mobile app and to claude.ai on the web. Then you can read the session, answer its questions and approve its requests from your phone. The session still runs on your computer. Turn it on for one session with the switch on the Environment card. To turn it on for every new session, open Settings and turn on **Connect new sessions to Remote Control**.[^remote-control],[^claude-code-desktop]
- **Keep computer awake** is a setting. It stops your computer from going to sleep on its own while the app runs your work. Closing the laptop lid still puts it to sleep.[^scheduled-tasks]
- **Cloud sessions** run on Anthropic's computers, so they continue with your laptop closed. A cloud session in the Code tab cannot see the files on your computer. It works from what you give it, such as a **GitHub repository** (a project's files, stored online at GitHub) or files you upload.[^anthropic-claude-code-cloud]
- **Scheduled tasks** start a session at a set time. A **local task**, which Anthropic's pages also call a Desktop task, runs on your computer, so the app must be open and the computer awake. A **cloud task** runs without your computer. It can also start when another program sends it a request, or when something happens on GitHub, such as a new pull request.[^scheduled-tasks]

These pair well with **`/goal`**, a command that keeps Claude working until a condition you set is met. You state the finish line. For Brightline's weekly payment run, a finish line for the whole folder might be "all 15 invoices in the Invoices folder have a pay, hold or ask decision, and the run total matches the checking program".

A **turn** is one stretch of work that ends when Claude stops and hands back to you. After each turn, a separate small model reads the conversation and judges whether the condition holds. If it does not, Claude starts another turn instead of stopping to ask you. The goal also ends in two other cases. The checker may judge the condition impossible. Or a turn may fail on an error you have to fix, such as a used-up credit balance. You can clear a goal yourself at any time with `/goal clear`.[^goal]

Two cautions. First, write a finish line that Claude's own output can show, never "make it great". Second, the separate model only reads what the conversation shows. It does not open files or rerun anything. So it is a second opinion, not an independent check. A met goal is evidence that the work is finished, and it never gives permission for the next action.

![How /goal keeps Claude working. You set a finish line, then Claude works, checks and continues. Step 1 is to set the goal, such as all 15 invoices have a decision and the total matches the checking program. In step 2, Claude works one turn, runs the checks and shows the results. In step 3, the evaluator, a separate small model, reads the conversation. It judges whether the evidence shows the goal is met. If it is not yet met, Claude takes another turn, guided by the reason. If it is met, the goal clears and you review the evidence. If it is judged impossible, the goal clears and you review the blocker. An error that you need to fix can also clear the goal. Two notes follow. First, the checker sees only the conversation. It does not open files or rerun checks, and it is a second opinion, not independent verification. Second, completion is not permission. A met goal is evidence of completion, and permissions and required approvals still control what happens next. At the foot, a line says you can clear the goal yourself with /goal clear.](img/goal-loop.png)

### Where the work actually runs

*For builders: look this up when a later chapter uses it.*

[Where the work happens](../new-way-of-working/where-the-work-happens.md) explains the borrowed desk, and says where a task in a conversation runs. The Code tab adds these details.

- **Idle sessions lose their machine.** If a cloud session sits idle long enough, Anthropic takes its virtual machine back. When you reopen the session, Claude starts a fresh one. Your conversation comes back. Work that was still running in the background does not come back. Claude tells you what stopped, so you can run it again.
- **What it can reach.** By default, a Code tab cloud session reaches only websites on an allowed list, which includes GitHub and the places that supply software packages. All its internet traffic passes through Anthropic's security proxy, a filter between the machine and the internet. Whoever sets up the cloud environment can widen the list, allow every website, or block outside websites. Even then, the session still reaches GitHub, your connectors and Anthropic's own service. Your keys for GitHub stay outside the machine: Anthropic's servers add them when a request leaves it.[^cloud-claude],[^anthropic-claude-code-cloud]

Why does it work this way, and what does it mean for an AI Worker? See [Behind the Screen](../behind-the-screen/why-the-borrowed-desk-gets-cleared.md).

### Three ways to run several things at once

*For builders: look this up when a later chapter uses it.*

**Nested sessions** split one job into side jobs. Each side job runs in its own session, called a side session. Sometimes Claude shows a card that suggests related work. Its button labeled Start runs that work in another session, and the sidebar lists that session under the current one. Anthropic documents only these cards. Walkthroughs show more, such as sidebar sections and saved side chats, so do not plan on them.[^nested],[^claude-code-desktop],[^app-walkthrough]

**A coordinating session** manages sessions that are already running. This is a way of working, not a button. Every Code session can list, read, message, rename and archive your other sessions. So you can pick one session and use it as a control center. Ask it "what's waiting on me?" It tells you which sessions have finished, which need approval and which are still working. It sees your 20 most recently active sessions on this computer, unless you ask it to look further. It does not see cloud sessions.[^coordinate]

**Projects** carry ongoing work with shared instructions and memory. The next section covers them.[^projects]

![Three ways to run several things at once. You can split one job, coordinate separate jobs, or sustain ongoing work. Panel 1 is nested sessions, a reported feature not yet documented. A main session assigns side jobs 1, 2 and 3, and each side job reports back. You can open a side job and ask it directly. Panel 2 is a coordinating session. A pinned coordinator reads, messages and organizes sessions already running, such as Build, Research and Report. Ask it "What's waiting on me?" to get one place to review ongoing sessions. Panel 3 is a project. One project conversation with shared instructions and memory starts cloud threads. Cloud work can continue with your laptop closed, and the overview shows what needs you. Local resources may still need your computer online. A band says that more parallel work uses your plan's limits faster, so start with two sessions.](img/three-ways-parallel.png)

| You want to | Use | What each new session knows at the start | Runs with your laptop closed |
| --- | --- | --- | --- |
| Split one big job into parallel parts | Nested sessions | What the main session tells it | Only if it runs in the cloud |
| Keep track of sessions already running | A coordinating session | Your other sessions, as it reads them | No |
| Run an ongoing stream of related work | A project | The project's instructions, plus memory in the cloud | Yes, by default |

Parallel work uses your plan's limits faster. Your plan's limits are how much Claude work your subscription allows in a period of time. So does standing context. Connectors, skills and memory files load into every new session, and each side-chat question rereads the main conversation. Start with two sessions, and add more once you trust the results.

### Projects: one conversation that runs the work

A project is one chat, the **project conversation**, where Claude coordinates the work and hands it out. You find projects in the Code tab, at claude.ai/code and in the mobile app.[^projects]

**How work flows.** Suppose you send the project conversation one message. "Check this week's 15 supplier invoices, draft the payment summary for the owner, and update the supplier contact list." Claude starts three **threads** (separate sessions), one for each job, and each appears as a card under your message. Each thread has its own context. It shows its plan as it works, and it reports back to the project conversation when it finishes. A quick question gets an answer in place. A follow-up goes to the thread already working in that area. Suppose you ask for something unrelated in the middle of a thread. Then Claude may offer to start a new thread for it *(reported)*. That is a good habit anyway: one thread per job.[^app-walkthrough]

**Steering a thread.** Click a thread's card to read what it did, write to it directly, or stop it. A permission request waits inside its own thread. If you tell Claude in the project conversation to go ahead, that does not reach the thread. So answer the request in the thread.

**The project conversation stays clear.** It sees what threads report, not every step they take. It works from recent messages, recent threads and the project's memory, not its whole history. So it stays sharp for as long as the project runs. Ask it "where are we with everything?" It answers without you opening a single thread.

**Context goes in once.**

- **Project instructions** are the brief that every new thread starts from, up to 16,000 characters. They say what the project is for and how a thread checks its own work. They also say what to do when something is missing, and what needs your approval. You write them in **Project settings > Memory > Project instructions**.
- **Project memory** holds the requirements, decisions and pitfalls that Claude writes down as it works. When you correct one thread, tell Claude to remember the correction. Then every later cloud thread starts with it.
- **The Library** holds every file you added and every file the threads made, so nothing is lost across many conversations. It is a tab in the Overview pane, the panel beside the project conversation that tracks its threads. The Threads tab, the pane's list of threads, sorts them by state, such as Waiting on you, Working and Ready for review.

**Cloud by default, your computer when needed.** Cloud threads keep going after you close your laptop. You can check on them and steer them from your phone. Sometimes a job needs files or tools that are only on your computer. Then choose **Work locally** from the **+** menu (in the desktop app, **Work in a local folder**). Then allow the folder. That thread runs on your computer through Remote Control, and only while the computer is awake. It starts with the project's instructions but not its memory.

#### Before you start a project

Check four things before you start a project:

1. **Model and effort.** Project threads start on Opus, one of Claude's models ([Which model](which-model.md)), at high effort, not the usual medium default. That uses your plan's limits fastest. Open **Project settings > General** and check **Thread model** and **Thread effort** first.
2. **Connectors.** Cloud threads can use the connectors on your claude.ai account. The project conversation cannot use connectors itself. So when a job needs a connector, the project conversation gives that job to a thread.
3. **Skills and settings.** Cloud threads do not load the skills, plugins, connectors or settings on your own computer. Turn on the skills you need in your claude.ai account, and add plugins in **Project settings > Plugins**.
4. **Who can use it.** A project is yours alone. Only you send it work or see its threads, and it uses your own connectors.[^projects]

Use a project when a goal lasts longer than one session and keeps producing tasks, such as a weekly payment run with its follow-up questions. For one task that fits in one session, start a normal session. For work where every task needs your computer, use local sessions.

### Mods: changing the app itself

*For builders: look this up when a later chapter uses it.*

**Mods** are small programs that change how Claude Code looks and behaves. Describe the change, for example "make me a mod that shows my weekly usage above the message box". Claude writes the mod, installs it and reloads it in your session.[^mods] A mod can add a pane beside the conversation, or a band, a thin strip above the message box. It can show a notification or answer a permission request. It can also rewrite or block a **tool call**. A tool call is the moment Claude uses one of its tools, such as running a command or editing a file. It can also hide secrets from what a tool returns, before Claude reads it.[^mods],[^mods-docs]

Mods are not **sandboxed**. A sandboxed program runs in a closed space, where it cannot touch the rest of your computer. Mods have the same access to your computer as Claude Code itself. So install only mods you have read, or mods from a source you trust. In companies, administrators decide which plugin sources are allowed. Some computers have managed settings, which an administrator controls. On those computers, and on Team and Enterprise plans, a built-in safety mod loads first. It blocks the riskiest changes.[^mods]

### Briefing Claude 2.0

The new app needs less instruction than most people still give it. Anthropic gives three pieces of guidance for Opus 5.5.[^brief-claude]

- Start at medium effort, which is the default, and test other levels on your own work.
- State the condition for done at the start.
- Remove instructions that tell Claude to think carefully. The model decides how much to think, and the effort setting is the main control.

Panaversity's own research adds three habits. Give the whole task in one message when it fits one request. Split a large deliverable into stages, and check each stage before the next. And leave out lines such as "double-check everything", because a specific condition for done adds far more.

These fit the four parts of a brief from [One job, start to finish](../new-way-of-working/one-job.md).

End the brief with "Show what you checked and what the checks found, and list anything you could not verify". Then you review evidence, not a claim. When you are not sure what you want, ask Claude to interview you until it could write the brief itself. Then start a fresh session from that brief.

[^context]: Type `/context` for a full breakdown of what fills the context. As checked on November 20, 2026, the header of the Context card shows how full the context is as a percentage. An earlier layout of the Code tab showed a ring next to the model picker instead. Anthropic also documents `/compact`, which summarizes the conversation earlier to free up room. Use Claude Code Desktop, Anthropic.
[^checkpointing]: As checked on November 20, 2026, Anthropic documents `/rewind` for Claude Code. It opens a menu of the prompts you sent, and restores the conversation, the files, or both to the point you pick. Its desktop page does not mention the command. Checkpointing, Anthropic.
[^goal]: `/goal` works in the Code tab, in the terminal and through Remote Control. The evaluator is the small, fast model configured for your account, Haiku by default. Haiku is the name of Anthropic's small, fast model. Keep Claude working toward a goal (`/goal`), Anthropic.
[^cloud-claude]: As verified on November 20, 2026. A new cloud environment starts at Limited network access, with package managers allowed. Its three levels are None, Limited and Full. Anthropic says "Outbound internet traffic from an Anthropic-hosted session's VM passes through this proxy", its security proxy. Configure cloud environments, Anthropic.
[^anthropic-claude-code-cloud]: Use Claude Code in the cloud, Anthropic. As verified on November 20, 2026, Anthropic says a cloud session runs "in an isolated, Anthropic-managed VM", and that "git credentials and signing keys stay outside the sandbox". After a period of inactivity, the VM is reclaimed. Reopening the session restores the conversation but not background work that was still running.
[^nested]: Nested sessions are described in the video walkthroughs and in reporting on the desktop app. As checked on November 20, 2026, the desktop documentation describes the cards that suggest related work. Start runs the task in another session, which the sidebar lists under the current session. Start all starts each task on a card in its own session. It does not use the name nested sessions. It does not describe Claude starting them when you ask, or their reporting back to the main session.
[^claude-code-desktop]: Use Claude Code Desktop, Anthropic. As verified on November 20, 2026, the shortcut is `Cmd+;` on a Mac and `Ctrl+;` on Windows. Side chats are available in local, SSH and WSL sessions, and the app does not save them to disk.
[^coordinate]: Claude asks before archiving a session, except in Auto and Bypass permissions modes. Messages to a busy session are held until it finishes its current work. As checked on November 20, 2026, Anthropic's documentation does not describe pinning a session to the top of the sidebar, which the figure shows. Use Claude Code Desktop, Anthropic.
[^projects]: As verified on November 21, 2026. Projects work at claude.ai/code, in the Code tab of the desktop app and in the Claude mobile app, but not in the terminal or the code editor extensions. Anthropic says "A project is yours alone: you're the only one who sends it work or sees its threads, and it uses your own GitHub access and connectors." To run a thread on your computer, that computer needs Claude Code v2.1.280 or later. In the desktop app, it also needs **Use this computer from your phone and claude.ai** turned on under **Settings > Code** or **Settings > Claude Code**, with the folder added. The enforced limit is 500 new threads a day across your projects. Let Claude coordinate ongoing work with Projects, Anthropic.
[^app-walkthrough]: Video walkthrough of the new Claude app: projects, side chats, split view and artifacts. As checked on November 20, 2026, these features are not confirmed on a first-party page.
[^mods]: Mods became available in the Claude Code terminal and desktop app on October 1, 2026. They ship inside plugins. As verified on November 20, 2026, Anthropic says a mod can "Redact secrets from tool output before Claude reads it." The safety mod is called sec-default. Customize Claude Code with mods, Anthropic.
[^mods-docs]: As verified on November 20, 2026, Anthropic's documentation says a mod can draw "a pane beside the transcript or a band above the prompt", and that mods also work in the VS Code extension. Mods overview, Anthropic.
[^brief-claude]: As verified on November 20, 2026, Anthropic: "Start at `medium`, the default on Claude Opus 5.5," and "test several levels against your own evals." It also suggests stating "the completion condition up front". Prompting Claude Opus 5.5, Anthropic. The three habits are from Panaversity's research paper "Less Prompting, Better Briefs" (November 3, 2026). Osmani's article could not be opened.
[^scheduled-tasks]: As verified on November 20, 2026. A local task "only fires while the app is open and your computer is awake". A cloud task "runs even when your computer is off, and can also start on API calls or GitHub events". Turn on **Keep computer awake** in **Settings > Desktop app** or **Settings > This computer > System**. Schedule recurring tasks in Claude Code Desktop, Anthropic.
[^remote-control]: As verified on November 20, 2026. Remote Control connects claude.ai/code or the Claude mobile app to a session running on your computer, and the session keeps running there. Anthropic documents forking only for sessions opened at claude.ai/code: choose **Fork** in the session's menu, or fork from an earlier message. Its desktop page does not mention forking. Continue local sessions from any device with Remote Control, Anthropic.





================================================================
PAGE: ChatGPT 2.0
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/tour/chatgpt
================================================================

# ChatGPT 2.0 (/claude-and-chatgpt-2/tour/chatgpt)

---
type: Document
title: "ChatGPT 2.0"
description: "ChatGPT's one app for Chat, Work and Codex: what Work can do, where its work runs, its permission modes, and how to brief it."
status: stable
order: 0.23
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00T"
part: Front
expert_status: required
concepts: [ "ChatGPT" ]
last_verified: 2026-11-20
sources:
  - id: openai-free-model
    title: "GPT-6 and other models in ChatGPT (OpenAI Help Center, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt
  - id: openai-app
    title: "ChatGPT is now a partner for your most ambitious work (OpenAI, 9 July 2026, verified 2026-11-20)"
    resource: https://openai.com/index/chatgpt-for-your-most-ambitious-work
  - id: openai-merge
    title: "OpenAI is finally merging ChatGPT's Chat and Work tabs (TechCrunch, 2 November 2026, verified 2026-11-20)"
    resource: https://techcrunch.com/2026/11/02/openai-is-finally-merging-chatgpts-chat-and-work-tabs/
  - id: openai-models
    title: "Using GPT-5.6, the guide this address now opens (OpenAI API docs, no page date, verified 2026-11-20)"
    resource: https://developers.openai.com/api/docs/guides/gpt-5.6
  - id: openai-browser
    title: "Using cloud browser in ChatGPT (OpenAI Help Center, updated about 28 October 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/20001280-using-cloud-browser-in-chatgpt
  - id: openai-slides
    title: "Collaborate in Space (ChatGPT Learn, no page date, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/space/collaboration
  - id: openai-skills
    title: "Skills in ChatGPT (OpenAI Help Center, updated October 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/20001066-skills-in-chatgpt
  - id: openai-tasks
    title: "Scheduled tasks (ChatGPT Learn, no page date, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/automations
  - id: openai-locked
    title: "Using locked chats in ChatGPT (OpenAI Help Center, updated about 15 November 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/20001411
  - id: cloud-openai
    title: "ChatGPT Work cloud security (ChatGPT Learn, no page date, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security
  - id: codex-work
    title: "Use ChatGPT: Chat, Work and Codex (ChatGPT Learn, no page date, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/use-chatgpt
  - id: codex
    title: "ChatGPT is now a partner for your most ambitious work (OpenAI, 9 July 2026, verified 2026-11-20)"
    resource: https://openai.com/index/chatgpt-for-your-most-ambitious-work
  - id: openai-perms
    title: "ChatGPT is now a partner for your most ambitious work (OpenAI, 9 July 2026, verified 2026-11-20)"
    resource: https://openai.com/index/chatgpt-for-your-most-ambitious-work
  - id: openai-usage
    title: "OpenAI is finally merging ChatGPT's Chat and Work tabs (TechCrunch, 2 November 2026, verified 2026-11-20)"
    resource: https://techcrunch.com/2026/11/02/openai-is-finally-merging-chatgpts-chat-and-work-tabs/
  - id: brief-openai
    title: "Using GPT-5.6, the guide this address now opens (OpenAI API docs, no page date, verified 2026-11-20)"
    resource: https://developers.openai.com/api/docs/guides/gpt-5.6
  - id: chatgpt-features-video
    title: "Video walkthrough of ChatGPT's newest features (YouTube, verified 2026-11-05)"
    resource: https://www.youtube.com/watch?v=9l9BVyCQPRk
  - id: analytics-insight-classic
    title: "OpenAI to fold ChatGPT Classic into unified desktop experience (Analytics Insight, 3 November 2026, verified 2026-11-20)"
    resource: https://www.analyticsinsight.net/news/openai-to-fold-chatgpt-classic-into-unified-desktop-experience
  - id: lds-chat-work-merge
    title: "OpenAI to merge ChatGPT Chat and Work tabs, pool Codex usage (Let's Data Science, 2 November 2026, verified 2026-11-20)"
    resource: https://letsdatascience.com/news/openai-to-merge-chatgpt-chat-and-work-tabs-pool-codex-usage-a4ede6bc
  - id: openai-prompt-guidance
    title: "Prompt guidance, which now opens the GPT-5.6 guide (OpenAI API docs, no page date, verified 2026-11-20)"
    resource: https://developers.openai.com/api/docs/guides/prompt-guidance-gpt-5p6
  - id: notebookcheck-astra
    title: "GPT-6 Astra is on ChatGPT Plus, but only in Work and Codex (Notebookcheck, 7 September 2026, verified 2026-11-20)"
    resource: https://www.notebookcheck.net/GPT-6-Astra-is-on-ChatGPT-Plus-but-only-in-Work-and-Codex.1391574.0.html
  - id: lds-gpt6
    title: "OpenAI rolls out GPT-6 and Intelligent UI in ChatGPT (Let's Data Science, 7 October 2026, verified 2026-11-20)"
    resource: https://letsdatascience.com/news/openai-brings-gpt-6-and-intelligent-ui-to-chatgpt-4f0d797c
  - id: openai-desktop-app
    title: "ChatGPT desktop app (ChatGPT Learn, no page date, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/app
  - id: openai-changelog
    title: "ChatGPT & Codex changelog (ChatGPT Learn, latest entry 20 November 2026, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/changelog
  - id: beri-slides
    title: "ChatGPT Slides puts your decks under Space's sharing rules (Beri, 17 October 2026, verified 2026-11-20)"
    resource: https://www.beri.net/article/chatgpt-slides-launch-pro-business-enterprise-space-sharing-powerpoint-google-slides-export-vs-copilot-gemini
  - id: ai-career-lab-skills
    title: "ChatGPT Skills are here (The AI Career Lab, verified 2026-11-20)"
    resource: https://theaicareerlab.com/blog/chatgpt-skills-what-they-are-how-to-enable-2026/
  - id: claude-desktop-video
    title: "Video walkthrough of the new Claude desktop app (YouTube, verified 2026-11-05)"
    resource: https://www.youtube.com/watch?v=tM0dwXhOv2o
  - id: openai-scheduled-tasks
    title: "Scheduled tasks in ChatGPT (OpenAI Help Center, updated about 1 November 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt
  - id: developers-digest-mcp-events
    title: "ChatGPT MCP events: start Work tasks from Gmail, Slack, GitHub (Developers Digest, verified 2026-11-20)"
    resource: https://www.developersdigest.tech/blog/chatgpt-mcp-event-triggered-automations
  - id: lds-locked-chats
    title: "OpenAI rolls out locked chats with PIN protection (Let's Data Science, 27 October 2026, verified 2026-11-20)"
    resource: https://letsdatascience.com/news/openai-rolls-out-locked-chats-with-pin-protection-in-chatgpt-5c926e6b
  - id: openai-sandboxing
    title: "Sandbox (ChatGPT Learn, no page date, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/sandboxing
  - id: willison-codex-goals
    title: "Codex goals (Simon Willison, 30 April 2026, verified 2026-11-20)"
    resource: https://simonwillison.net/2026/apr/30/codex-goals/
  - id: gradually-codex-changelog
    title: "Codex app changelog (gradually.ai, verified 2026-11-05)"
    resource: https://www.gradually.ai/changelogs/codex-app/
  - id: openai-cloud-browser
    title: "Using cloud browser in ChatGPT (OpenAI Help Center, updated about 28 October 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/20001280-using-cloud-browser-in-chatgpt
  - id: openai-permission-modes
    title: "Permissions (ChatGPT Learn, no page date, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/permission-modes
  - id: openai-work-codex
    title: "ChatGPT Work and Codex (OpenAI Help Center, updated 20 November 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex
  - id: openai-gpt62
    title: "Introducing GPT-6.2 Astra and Sol (OpenAI, no day shown on the page, verified 2026-11-20)"
    resource: https://openai.com/index/introducing-gpt-6-2-astra-sol/
  - id: openai-latest-model
    title: "Using GPT-6.2 (OpenAI API docs, no page date, verified 2026-11-20)"
    resource: https://developers.openai.com/api/docs/guides/latest-model
  - id: openai-release-notes
    title: "ChatGPT release notes (OpenAI Help Center, updated 20 November 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/6825453-chatgpt-release-notes
  - id: openai-memory
    title: "Memory in ChatGPT (OpenAI Help Center, updated 20 November 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/8590148-memory-in-chatgpt
  - id: openai-space-start
    title: "Get started with ChatGPT Space (ChatGPT Learn, no page date, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/space/getting-started
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*As verified on November 20, 2026.*

**If you do not build software,** skip two parts, which are for builders: [Where ChatGPT's work actually runs](#where-chatgpts-work-actually-runs) and [Codex in the same app](#codex-in-the-same-app).

### One app for Chat, Work and Codex

OpenAI's new desktop app brings three ways of working into one app. It comes with every ChatGPT plan, including the free one. It runs on Mac and Windows, and OpenAI's download page now offers Linux too.[^openai-app],[^analytics-insight-classic],[^openai-desktop-app]

- **Chat** is everyday conversation. You ask, and ChatGPT answers.
- **Work** is for longer jobs. It is an **agent**, which means an AI that carries out a job in steps, instead of only answering. Work gathers information from your apps and files and splits a project into steps. It can work for hours if needed, and it returns finished materials.
- **Codex** is OpenAI's coding agent, with its own view and its own history.

In the app, you choose Chat or Work with a toggle above the message box. You switch to Codex separately. Chat and Work conversations share one list of recent chats. **Projects** keep related chats, files and instructions together, for both Chat and Work.[^openai-work-codex],[^openai-merge],[^lds-chat-work-merge]

ChatGPT has several **plans**, which are its price levels. Free, Go, Plus and Pro are plans for one person. Business, Enterprise and Edu are for companies, large organizations and schools. A **workspace** is a company's or school's shared ChatGPT account, with its own settings and administrators.

Since November 17, 2026, the newest models in Work and Codex are GPT-6.2 Sol and GPT-6.2 Astra. Chat shows GPT-6.[^openai-free-model] [Which model for which job](which-model.md) lists them all, and your plan and workspace settings decide which you see. Chat answers can also mix text with interactive charts, comparisons and small tools, such as a calculator, when that suits the question.[^openai-gpt62],[^openai-work-codex],[^openai-models],[^notebookcheck-astra],[^lds-gpt6],[^openai-release-notes]

### What Work can do

- **Work with your files and apps.** In the desktop app, Work can use files and apps on your computer. Work you start in the cloud keeps going on the web and on your phone.
- **Use a browser.** The desktop app has a built-in browser for research and web tools. On some websites, that browser lets ChatGPT use tools that the website itself provides. OpenAI calls these site tools, or **WebMCP**, after MCP, the standard most connectors use. Work can also use a **cloud browser**, which is a browser on a separate computer in the cloud. The cloud browser keeps its own sign-ins. So when a website asks you to log in, you log in again inside the cloud browser. The cloud browser never uses the passwords or open tabs in your own browser. Separately, the ChatGPT browser extension adds ChatGPT to the sidebar of Chrome and some other browsers.[^openai-browser],[^openai-desktop-app],[^openai-changelog]
- **Use your computer.** **Computer use** lets ChatGPT click, type and move files across your apps in the background. It can do this once, or as part of a scheduled task. On a Mac, Record & Replay lets you show ChatGPT a workflow once. ChatGPT then turns what you did into a **skill**, which is a saved way of doing a job that it can reuse.

### What Work makes and shares

- **Produce finished work.** Work makes documents, spreadsheets, presentations and web apps, often built to your templates and reference files. **Sites**, in beta, are interactive web apps such as dashboards, trackers and internal portals. You can share a site with your team or publicly. ChatGPT can also update a site as the information behind it changes.
- **Build decks with your team.** **Slides** makes a presentation from a conversation, a file, an outline or a template. It uses your brand style if you supply one. Ask "create a slide deck from this chat," and the deck opens in a slide editor. There you can change text, charts, tables and images yourself. Decks live in **Space**, which is ChatGPT's shared area for pages and decks. You invite people to view or edit a deck. Teammates can select part of a slide and ask ChatGPT to change it. You can present from ChatGPT with speaker notes. On the web, you can also export a copy to PowerPoint, PDF or Google Slides. The live deck stays in Space.[^openai-slides],[^openai-space-start],[^beri-slides]

### How Work connects, repeats and remembers

- **Use your apps.** **Plugins** connect ChatGPT to the tools you already use, such as Slack, Teams, Google Drive, SharePoint, email, calendars and CRMs. A **CRM** is the system a company uses to keep track of its customers. ChatGPT picks the right plugins itself, or you name one by typing "@" and its name.[^openai-app] ChatGPT calls its connectors plugins. In Claude, a plugin is a package of skills and connectors.
- **Repeat what worked.** Skills let ChatGPT follow the same method each time. The results still need checking. When you like how ChatGPT handled something, ask it to turn that into a skill. You can also describe a skill to the built-in skill creator, write one in an editor, or upload a skill file. ChatGPT uses an installed skill by itself when the skill fits the task. In a scheduled task in the desktop app, you can also call one by typing "$" and its name.[^openai-skills],[^openai-tasks],[^ai-career-lab-skills],[^claude-desktop-video],[^chatgpt-features-video]
- **Run on a schedule or on an event.** **Scheduled tasks** run once, on a schedule, or to watch for a change. They can also start when something happens in a connected app. That can be a new Gmail message, a new message in a Slack channel, or activity on a GitHub pull request. Plugins can also start a task with their own events, through MCP.[^openai-tasks],[^openai-scheduled-tasks],[^openai-release-notes],[^developers-digest-mcp-events]
- **Remember.** When you turn on **Memory**, ChatGPT can remember useful preferences and details from your chats. Depending on your plan, it can also use other sources, such as saved files and connected apps like Gmail.[^openai-memory]
- **Keep some chats private.** You can lock a chat behind a four-digit PIN. On a phone, you can also open it with Face ID, Touch ID or your device unlock. A locked chat disappears from your regular history and search. You find it under **Projects > Locked chats**. Locking hides a chat from people who use your device. However, it is not **encryption**, which would scramble the chat so that nobody without the key could read it. And if you forget your PIN, the only way to reset it deletes every locked chat.[^openai-locked],[^lds-locked-chats]

### Where ChatGPT's work actually runs

[Where the work happens](../new-way-of-working/where-the-work-happens.md) explains the main difference from Claude. OpenAI calls its cloud computers **sandboxes**. In the cloud, each one is backed by a virtual machine on OpenAI's servers. The saved work kept between tasks is called **state**.[^cloud-openai],[^openai-sandboxing] Here are the details.

- **Deleting is not immediate.** Ending a task or deleting a chat does not remove everything stored with it right away. Your workspace has **retention settings**, which decide how long saved data is kept. They also decide how long saved state is kept.
- **What it cannot reach.** The cloud environment does not get your local files, installed apps, browser sign-ins or company network.
- **Steps on your own computer.** A Work task can run some steps on your connected computer, which must be online. If it is offline, an existing task can continue in the cloud, but without your files.
- **Local work in the desktop app and Codex** runs on your own computer, not in a virtual machine. It runs inside a sandbox that your operating system provides. Your **permission mode** sets what that sandbox allows. A permission mode is a setting for what ChatGPT may do without asking you first. The section on permissions below explains the choices.

### Codex in the same app

Codex is to ChatGPT what [the Code tab](claude-code-tab.md) is to Claude. OpenAI says you can use it for research, documents, presentations and other knowledge work.[^codex-work] What Codex adds is developer views and technical detail. These matter most when software gets built, reviewed and tested.

In the desktop app, Codex can do these jobs:

- Edit a change directly in the view that shows it.
- Review pull requests in a side panel.
- Work across several repositories in one project.
- Give each chat its own copy of a repository, called a **worktree**, so jobs that run at the same time do not collide.
- Run several coding tasks at the same time in Codex Cloud, on OpenAI's computers.

**Goal mode** keeps Codex working toward one goal for hours or even days. It stops when Codex judges the goal complete, or when a **token budget** runs out. A token is a small piece of text, so a token budget is a limit on how much text the model may read and write. From your phone, Codex Remote lets you follow and steer a Codex session that runs on your computer. You find it in the Remote tab of the ChatGPT mobile app.[^codex],[^openai-desktop-app],[^openai-changelog],[^openai-work-codex],[^willison-codex-goals],[^gradually-codex-changelog]

### Permissions and governance

You control what ChatGPT can reach, when it checks in, and which actions need your approval. In the desktop app, you choose one of these permission modes.

- **Ask for approval** works inside the project folder you opened. It asks before it edits files outside that folder or uses the internet.
- **Approve for me** keeps the same folder limits. However, it sends approval requests to **auto-review** instead of to you. Auto-review is a reviewer model that checks each request. It asks you only about the actions it finds risky.
- **Full access** removes the limits on files and internet use.
- **Custom** applies rules from a settings file.

In the cloud browser, permission to visit a website is separate from permission to take a serious action on it, such as a purchase. In companies, administrators decide who has access, which tools ChatGPT can connect to and which actions it may take. They can also see Work conversations and actions through the **Compliance API**. In OpenAI's words, it gives visibility into Work "to support enterprise oversight", which means a company's own checks on how its people use AI.[^openai-perms],[^openai-cloud-browser],[^openai-permission-modes]

Each plan includes a **usage allowance**, which is the amount of work you can ask for before you wait for a reset or buy more. Complex tasks use more of it than quick questions. Work and Codex share one usage allowance.[^openai-usage],[^openai-work-codex],[^lds-chat-work-merge]

### Briefing ChatGPT

OpenAI's prompting advice for its recent models matches Anthropic's closely. State the goal, the relevant context, the constraints, the evidence required, the success criteria and the output format. State each instruction once. Say once which actions need your approval, such as sending, deleting or buying something. Repeating "ask first" makes the model stop even for safe steps. Start **reasoning effort**, OpenAI's name for effort, at medium, and raise it only when the gain is worth the time and cost. To shorten a prompt that works, remove one group of instructions at a time. Then rerun the same test tasks and compare the results.[^brief-openai],[^openai-prompt-guidance],[^openai-latest-model]

So the same brief works on both apps, and this book teaches briefing once, not once per app.

[^openai-app]: OpenAI introduced ChatGPT Work and the combined desktop app on July 9, 2026. The earlier desktop app was renamed ChatGPT Classic. ChatGPT is now a partner for your most ambitious work, OpenAI.
[^analytics-insight-classic]: *(Reported.)* ChatGPT Classic, the earlier desktop app for Mac, stops working on January 30, 2027. Signing in to the new app with the same account keeps your chat history. OpenAI to fold ChatGPT Classic into unified desktop experience, Analytics Insight.
[^openai-desktop-app]: OpenAI's desktop app page offers ChatGPT for macOS, Windows and Linux. ChatGPT desktop app, OpenAI.
[^openai-merge]: *(Reported.)* On November 2, 2026, OpenAI told users it will merge the Chat and Work tabs into one experience. Select users get it first, for feedback, and Codex stays separate. When that reaches your account, ChatGPT starts work from a single conversation, as Claude does. As of November 20, 2026, OpenAI's own help page still describes the Chat and Work toggle. OpenAI is finally merging ChatGPT's Chat and Work tabs, TechCrunch.
[^lds-chat-work-merge]: *(Reported.)* The shared allowance for ChatGPT and Codex starts in December 2026 for Plus, Pro and Business. OpenAI to merge ChatGPT Chat and Work tabs, pool Codex usage, Let's Data Science.
[^openai-work-codex]: As verified on November 20, 2026. OpenAI says you choose "GPT-6.2 Astra or GPT-6.2 Sol in the Work model picker". Regular Chat keeps its own choices. Plus and Business Standard seats include limited use of the older GPT-6 Astra. Work follows the same usage structure as Codex. You reach desktop Codex chats from the Remote tab in the ChatGPT mobile app. ChatGPT Work and Codex, OpenAI.
[^openai-gpt62]: OpenAI calls GPT-6.2 Astra "our new frontier model for your hardest projects". GPT-6.2 Sol is its model for everyday work. Both are for Plus, Pro, Enterprise and Edu users in ChatGPT Work and Codex. Enterprise and Edu users get them once a workspace admin turns them on. Introducing GPT-6.2 Astra and Sol, OpenAI.
[^openai-models]: As of November 20, 2026, this address opens OpenAI's GPT-5.6 guide, under a newer page for GPT-6.2. Using GPT-5.6, OpenAI.
[^notebookcheck-astra]: *(Reported.)* OpenAI introduced GPT-6 Astra on September 3, 2026. On Plus, it was offered only in Work and Codex, with a limited allowance. GPT-6 Astra is on ChatGPT Plus, but only in Work and Codex, Notebookcheck.
[^lds-gpt6]: *(Reported.)* In Chat, paid plans use GPT-6 Sol and the Free and Go plans use GPT-6 Luna. OpenAI's release notes of October 7, 2026 say the same. They name GPT-6 Sol for Plus, Pro, Business and Enterprise, and add: "Free and Go use GPT-6 Luna." OpenAI rolls out GPT-6 and Intelligent UI in ChatGPT, Let's Data Science.
[^openai-release-notes]: The release notes date GPT-6.2 Astra and GPT-6.2 Sol to November 17, 2026, "in preview in Work and Codex desktop". GPT-6 and its mixed answers, which OpenAI calls Intelligent UI, reached Chat on October 7, 2026. Plugin events through MCP were added on September 29, 2026. ChatGPT release notes, OpenAI.
[^openai-browser]: The cloud browser can read pages, click, fill in forms, and ask you to sign in securely or confirm an action. It is part of Work on paid plans, but not on the Free or Go plans. Websites can still block automated access. Using cloud browser in ChatGPT, OpenAI.
[^openai-changelog]: Site tools (WebMCP) arrived in the desktop app's built-in browser in late August 2026. The changelog lists them under August 25, and OpenAI's release notes list them under August 31. They need GPT-5.6 Sol or GPT-5.6 Terra, and they are not available in Enterprise or Edu workspaces. Cloud browser sign-in is not available there either. The same update brought the browser extension to Microsoft Edge, Brave, Opera and Vivaldi. Record & Replay works on macOS and needs Computer use turned on. Goal mode stopped being an experiment on May 21, 2026. ChatGPT & Codex changelog, OpenAI.
[^openai-slides]: *(Reported.)* Slides was announced on October 16, 2026. It is rolling out on the web and desktop to Pro, Business and Enterprise accounts that have Space. As verified on November 20, 2026, decks share the access settings of their Space. Removing someone's direct invite does not remove access they still get from the Space. Slides offers view and edit access, but no comment-only access. Collaborate in Space, OpenAI.
[^openai-space-start]: OpenAI: "You need an account with Space enabled." On a phone, you can create slides by chatting and view decks. In the desktop app, you can open a deck in PowerPoint or Keynote if they are installed. Get started with ChatGPT Space, OpenAI.
[^beri-slides]: ChatGPT Slides puts your decks under Space's sharing rules, Beri.
[^openai-skills]: OpenAI: "After a skill is created and installed, ChatGPT can automatically use one or more skills when they are helpful." As verified on November 20, 2026, OpenAI's help page says skills are for eligible Business, Enterprise, Healthcare and Edu users. Every eligible account starts with one skill, the skill creator. On Enterprise and Edu, an administrator decides who can create, share and publish skills. Check your own account. Skills in ChatGPT, OpenAI.
[^ai-career-lab-skills]: *(Reported.)* Free, Plus and Pro accounts are not in the current rollout. ChatGPT Skills are here, The AI Career Lab.
[^claude-desktop-video]: Video walkthrough of the new Claude desktop app, YouTube.
[^chatgpt-features-video]: Video walkthrough of ChatGPT's newest features, YouTube.
[^openai-tasks]: Event triggers were added in August 2026. As of November 20, 2026, you create an event-triggered task on the web or in the mobile app, not in the desktop app. One task cannot use both an event and a time-based schedule. Scheduled tasks, OpenAI.
[^openai-scheduled-tasks]: As verified on November 20, 2026, event-triggered tasks need Work and a Plus, Pro, Business, Enterprise or Edu plan. On Enterprise and Edu, an administrator must allow them first. Scheduled tasks in ChatGPT, OpenAI.
[^developers-digest-mcp-events]: ChatGPT MCP events: start Work tasks from Gmail, Slack, GitHub, Developers Digest.
[^openai-memory]: Memory features vary by plan, region, platform and workspace settings. Memory in ChatGPT, OpenAI.
[^openai-locked]: Locked chats are on the Free, Go, Plus, Pro, Business, Enterprise and Edu plans. Locking a chat that belongs to a project removes it from the project. Codex chats and local Work chats cannot be locked. Using locked chats in ChatGPT, OpenAI.
[^lds-locked-chats]: *(Reported.)* Locked chats began rolling out on October 20, 2026. OpenAI rolls out locked chats with PIN protection, Let's Data Science.
[^cloud-openai]: As verified on November 20, 2026. OpenAI: tasks "run in VM-backed sandboxes". OpenAI also says that reuse "doesn't mean every task receives a new container." ChatGPT Work cloud security, OpenAI.
[^openai-sandboxing]: OpenAI: "Codex uses platform-native enforcement on each OS." On macOS it uses "the built-in Seatbelt framework". On Linux, you "install bubblewrap with your package manager first". OpenAI's sandboxing page does not describe Codex Cloud tasks, so this page does not either. Sandboxing, OpenAI.
[^codex-work]: OpenAI: "If you prefer Codex, you can keep using it for research, documents, presentations, and other knowledge work." Codex shows developer views, such as code changes and review, and more technical detail than Work. Use ChatGPT: Chat, Work and Codex, OpenAI.
[^codex]: The July 9 announcement lists inline editing of changes, pull request review in the side panel, and several repositories in one project. Goal mode began in the Codex terminal app. ChatGPT is now a partner for your most ambitious work, OpenAI.
[^willison-codex-goals]: *(Reported.)* Goal mode stops when Codex judges the goal complete, or when the set token budget runs out. Codex goals, Simon Willison.
[^gradually-codex-changelog]: Codex app changelog, gradually.ai.
[^openai-perms]: OpenAI: "Enterprise and Edu admins can centrally manage who has access, what company context ChatGPT can use, which tools it can connect to, and what actions it can take." ChatGPT is now a partner for your most ambitious work, OpenAI.
[^openai-cloud-browser]: In the cloud browser's settings, you choose how website visits are approved. The choices are Always ask, Auto approve and Always allow. Auto approve lets ChatGPT "review the URL and only pause to ask you if it seems unsafe." Allowing a website does not remove the review before an important action. Using cloud browser in ChatGPT, OpenAI.
[^openai-permission-modes]: The available modes depend on the app version, your settings and your organization's rules. For most work, OpenAI suggests starting with Ask for approval. Permission modes, OpenAI.
[^openai-usage]: *(Reported.)* On November 2, 2026, OpenAI said ChatGPT and Codex will draw from one usage allowance, and that most users would not notice a change. OpenAI is finally merging ChatGPT's Chat and Work tabs, TechCrunch.
[^brief-openai]: This advice is in OpenAI's GPT-5.6 guide. OpenAI now keeps that guide beside its newer guide for GPT-6.2. Using GPT-5.6, OpenAI.
[^openai-prompt-guidance]: As of November 20, 2026, this address opens the same GPT-5.6 guide. Prompt guidance, OpenAI.
[^openai-latest-model]: The GPT-6.2 guide also says to start a new setup at medium reasoning effort. Using GPT-6.2, OpenAI.
[^openai-free-model]: OpenAI's own pages disagree about this model. The release notes of October 7, 2026 say that Free and Go use GPT-6 Luna. As of November 20, 2026, OpenAI's models help page says that GPT-5.6 Luna is becoming their default model. The same page says the Pro level in Chat is GPT-6 Pro, powered by GPT-6 Astra. GPT-6 and other models in ChatGPT, OpenAI.





================================================================
PAGE: Side by side
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/tour/side-by-side
================================================================

# Side by side (/claude-and-chatgpt-2/tour/side-by-side)

---
type: Document
title: "Side by side"
description: "A feature map of Claude, ChatGPT and OpenCode, what the apps share, where they differ, and what a comparison cannot tell you."
status: stable
order: 0.24
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00T"
part: Front
expert_status: required
concepts: [ "Side by side" ]
last_verified: 2026-11-05
sources:
  - id: openai-merge
    title: "OpenAI is finally merging ChatGPT's Chat and Work tabs (TechCrunch, verified 2026-11-05)"
    resource: https://techcrunch.com/2026/11/02/openai-is-finally-merging-chatgpts-chat-and-work-tabs/
  - id: lds-chat-work-merge
    title: "OpenAI to merge ChatGPT Chat and Work tabs, pool Codex usage (Let's Data Science, verified 2026-11-05)"
    resource: https://letsdatascience.com/news/openai-to-merge-chatgpt-chat-and-work-tabs-pool-codex-usage-a4ede6bc
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*As verified on November 5, 2026.*

### Feature map

The open-source column describes OpenCode, which Part III covers beside Claude Code and Codex. "Not documented" means the feature was not found in the product's documentation, not that it is impossible.

| What you need | Claude | ChatGPT | Open source (OpenCode) |
| --- | --- | --- | --- |
| **Start a delegated job** | Ask in any conversation, and Claude decides when a request becomes a task | Choose Work with the toggle above the message box | Ask the coding agent |
| **Technical work and software** | The Code tab (Claude Code), useful beyond programming | Codex, for software or any job where you want the technical detail | OpenCode, in a terminal, desktop app or editor |
| **Choose the model** | Claude models | OpenAI models | Over 75 providers, including models run on your own computer |
| **Finished work** | Docs, Slides, Sheets, Design, Data, Whiteboard and Motion artifacts, plus files | Documents, spreadsheets, presentations, web apps, Slides and Sites | Files and code |
| **Work on it with your team** | Share Docs and Slides artifacts, which the team edits with Claude | Share pages and Slides in Space, and ask ChatGPT for edits from a comment | Through your own tools, such as GitHub |
| **Your apps and methods** | Connectors, skills and plugins | Plugins (named with "@"), skills and site tools | MCP servers and skills |
| **Where cloud work runs** | Its own virtual machine for each session, paused when idle and replaced with a fresh one after it is reclaimed | Virtual-machine-backed sandboxes that can be reused across tasks, with saved state | On your own computer, unless you host it elsewhere yourself |
| **Parallel work** | Nested sessions, a coordinating session, Projects with cloud threads | Parallel chats and projects, worktrees, Codex Cloud | Several agents in parallel in one project |
| **Change the app itself** | Mods | Not documented | Open source code you can change |
| **How freely it acts** | Auto or Manual for the whole conversation, with more modes in the Code tab | Ask for approval, Approve for me (auto-review), Full access or Custom | Configurable permissions |

Anthropic and OpenAI also document the five features below. OpenCode's documentation does not cover them.

| What you need | Claude | ChatGPT |
| --- | --- | --- |
| **Shareable live tools** | Artifacts that read your connected apps and can call Claude | Sites that update as their data changes |
| **Browser and your computer** | Built-in browser, Claude in Chrome, computer use | Built-in browser, cloud browser, ChatGPT in Chrome, computer use, Record & Replay |
| **Work while you are away** | Cloud tasks and sessions, Remote Control, keep-awake | Cloud Work, Codex Cloud, Codex Remote |
| **Work toward a finish line** | `/goal`, judged each turn by a separate model | Codex goal mode, bounded by a token budget |
| **Scheduled and triggered work** | Scheduled tasks, and cloud tasks that start on a GitHub event or a request from another program | Scheduled tasks, with triggers on Gmail, Slack, GitHub and plugin events |

The row on where cloud work runs is explained in plain words in [Behind the Screen](../behind-the-screen/claude-and-chatgpt-the-same-idea.md), and with the evidence in [The Architecture](../architecture/chatgpt-and-codex.md).

### What they now share

One shared piece matters later in the book: both apps connect to outside tools through MCP, so a connector you build in Part III can serve both, and OpenCode too.

### Where they differ

![How work begins in each app: two ways to start, and permissions govern the actions. In Claude, your request goes to one conversation, where Claude decides between a quick answer and a task that uses files, a browser, apps and the screen. The task leads to the permission setting, Auto or Manual, which applies to the conversation. In ChatGPT, you choose Chat for an answer or Work for files, a browser, apps and the screen, and Codex provides another workspace for hands-on tasks. Work leads to the permission mode: Ask for approval, Approve for me, Full access or Custom. A band says choosing a task does not grant unlimited authority, and permission settings control what the worker may do. A note says this is an illustrative overview and tools vary by app, plan and version.](img/how-work-begins.png)

**How permission is set** is the difference that matters most for an AI Worker (the last row of the first table). Before you delegate, read what each mode actually allows, not its name.

**Who decides that work begins** (the first row) is narrowing *(reported)*, so do not choose an app on it.[^openai-merge],[^lds-chat-work-merge]

**Where open source fits.** OpenCode is a coding agent, not a desktop app for everyday delegated work. Its strength is choice: it runs models from many providers, including models on your own computer, which matters where cost, data location or vendor independence comes first. For a non-developer starting out, the two vendor apps remain the easier place to begin.

### What the comparison cannot tell you

Neither vendor's documentation shows which app reasons better, makes fewer spreadsheet errors, finishes more web tasks, or keeps your data safer. An easier interface can reduce friction, but it cannot stand in for a correct result or a sound permission boundary. The only fair comparison is the one this book teaches you to run: the same job, the same inputs, the same "Done when" sentence and the same limits on each, repeated, with the results checked against the files each run left behind, never against the worker's account of its own work.

[^openai-merge]: On November 2, 2026, OpenAI told users it will merge the Chat and Work tabs into one experience, first for a small group of users, while Codex stays separate. When that reaches your account, ChatGPT starts work from a single conversation, as Claude does. OpenAI is finally merging ChatGPT's Chat and Work tabs, TechCrunch.
[^lds-chat-work-merge]: OpenAI to merge ChatGPT Chat and Work tabs, pool Codex usage, Let's Data Science.





================================================================
PAGE: Which model for which job
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/tour/which-model
================================================================

# Which model for which job (/claude-and-chatgpt-2/tour/which-model)

---
type: Document
title: "Which model for which job"
description: "Which Claude or ChatGPT model to start with for each kind of job, and what matters more than the model."
status: stable
order: 0.25
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00T"
part: Front
expert_status: required
concepts: [ "Which model" ]
last_verified: 2026-11-20
sources:
  - id: models-advice
    title: "Using GPT-5.6 (OpenAI API docs, verified 2026-11-20)"
    resource: https://developers.openai.com/api/docs/guides/gpt-5.6
  - id: fable
    title: "Claude Fable 5.2 (Anthropic, verified 2026-11-20)"
    resource: https://www.anthropic.com/claude-fable-and-mythos-5-2
  - id: gpt6-plans
    title: "GPT-6 and other models in ChatGPT (OpenAI Help Center, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt
  - id: openai-prompt-guidance
    title: "Prompt guidance (OpenAI, verified 2026-11-05)"
    resource: https://developers.openai.com/api/docs/guides/prompt-guidance-gpt-5p6
  - id: anthropic-models-overview
    title: "Models overview (Anthropic, verified 2026-11-05)"
    resource: https://platform.claude.com/docs/en/about-claude/models/overview
  - id: anthropic-choosing-model
    title: "Choosing the right model (Anthropic, verified 2026-11-05)"
    resource: https://platform.claude.com/docs/en/about-claude/models/choosing-a-model
  - id: anthropic-fable-plans
    title: "Claude Fable models on your plan (Anthropic, verified 2026-11-05)"
    resource: https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan
  - id: openai-model-selection
    title: "Model selection (OpenAI, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/model-selection
  - id: openai-gpt62
    title: "Introducing GPT-6.2 Astra and Sol (OpenAI, verified 2026-11-20)"
    resource: https://openai.com/index/introducing-gpt-6-2-astra-sol/
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*As verified on November 20, 2026.*

Both apps let you pick a model, and both vendors give the same advice about it: the brief and the effort setting usually matter more than the model. Start with the model the vendor recommends for most work. Try a different model only when a job keeps failing its "Done when" sentence at a higher effort setting, or when the job is routine, repeated often, or must be fast.[^models-advice],[^openai-prompt-guidance],[^anthropic-models-overview],[^anthropic-choosing-model]

Within each vendor, the models form tiers, from fast and low-cost to most capable ([Choosing a surface and a model](../../ai-worker-paradigm/what-is-an-ai-worker/surface-and-model.md)). A faster tier can still beat a stronger one at its own kind of job, so compare them on your own tasks. Three things are also easy to mix up:

- **The default:** the model an app uses unless you choose another.
- **What you can select:** the other models the app lets you pick.
- **What your plan includes:** some models are available only on some plans, or use your limits faster.

### Claude

| Model | Use it for | Notes |
| --- | --- | --- |
| **Opus 5.5** | Most delegated work: tasks that run for a while, reports and analysis, coding it carries out by itself, computer use, work with images and screens | Anthropic's recommended starting point for most work. Default effort is medium |
| **Sonnet 5.5** | Everyday work where speed matters: drafting, summaries, data analysis, routine coding, using tools | Fast and capable, and lighter on your plan's limits |
| **Haiku 5.5** | High-volume, simple, fast jobs: sorting and classifying, pulling fields out of documents, routing requests, helper sessions in a split job | The fastest and cheapest. It also judges `/goal` conditions by default |
| **Fable 5.2** | The hardest work: sessions that run for hours, deep research carried through to a finished document, spreadsheet or deck, and jobs where Opus 5.5 at higher effort still falls short | The most capable model you can choose. It uses your limits much faster, and on some plans it runs only on paid credits[^fable],[^anthropic-choosing-model],[^anthropic-fable-plans] |

### ChatGPT

Two pairs of names look alike. The newest models in Work and Codex are GPT-6.2 Sol and GPT-6.2 Astra. Chat still uses the older GPT-6 versions, and shows them simply as GPT-6.

| Model | Use it for | Notes |
| --- | --- | --- |
| **GPT-6 Luna** | Small, repeated tasks: editing files, pulling out fields, sorting routine requests, frequent automations | The fastest and cheapest. In Work and Codex |
| **GPT-6.1 Terra** | Screen work and computer use, visual reasoning, short summaries, small code fixes | A specialist for its kind of job. In Work and Codex only, not in Chat |
| **GPT-6.2 Sol** | Most work: code, clear documents, tasks in several steps across apps | OpenAI's recommended start in Work and Codex. In Chat on paid plans, the model called GPT-6 runs on GPT-6 Sol |
| **GPT-6.2 Astra** | The hardest projects: slides and spreadsheets that follow your templates, deep analysis, complex code changes | OpenAI's newest and most capable model, in Work and Codex on Plus, Pro, Enterprise and Edu. In Chat, the Pro level uses the older GPT-6 Astra[^gpt6-plans],[^openai-prompt-guidance],[^openai-model-selection],[^openai-gpt62] |

### By kind of job

| The job | Claude | ChatGPT | What matters more than the model |
| --- | --- | --- | --- |
| A quick answer, a short email, a summary | Sonnet 5.5 | GPT-6 in Chat | A clear question |
| Writing you will send as yourself | Opus 5.5 or Sonnet 5.5 | Work, with Sol | Examples of your own writing |
| Research and reports from many sources | Opus 5.5, or Fable 5.2 for the hardest | Work, with Astra where available | Named sources, and which one wins |
| Spreadsheets and numbers | Opus 5.5 | Work, with Astra where available | Calculations done by tested code or formulas, never by the model's own arithmetic |
| A long task you leave running | Opus 5.5, or Fable 5.2 for hours-long sessions | Work, with Astra where available | A "Done when" sentence the worker can check |
| A small, well-specified code fix | Sonnet 5.5 | Codex with Terra or Sol | A test that shows it works |
| A large change across many files | Opus 5.5, or Fable 5.2 | Codex, with Astra where available | Tests, and review of the change |
| Operating a browser or your screen | Opus 5.5 | Work, with Astra or Terra where available | Permission mode and approvals |
| Many small, repeated jobs, or helpers in a split job | Haiku 5.5 | Luna in Work or Codex | A checked sample of the results |
| A high-stakes decision | The strongest model you have | The strongest model you have | A person who reviews the evidence and signs off |

A stronger model does not replace a human review: it makes better drafts, not accountable decisions. When you switch models, test your briefs again ([What stays your responsibility](../new-way-of-working/what-stays-your-responsibility.md)).

**Try it yourself.** The [practice lab](../new-way-of-working/lab.md) in The New Way of Working has five short hands-on tasks that you can do with a free account.

[^models-advice]: Anthropic: "Tuning effort is often a better lever than switching models." OpenAI: compare settings "on representative tasks instead of assuming that the highest effort is always the best tradeoff." Using GPT-5.6, OpenAI.
[^openai-prompt-guidance]: Prompt guidance, OpenAI.
[^anthropic-models-overview]: Models overview, Anthropic.
[^anthropic-choosing-model]: Choosing the right model, Anthropic.
[^fable]: As of November 20, 2026, Fable 5.2 is Anthropic's newest Fable model. It is included on Max and Ultra plans and on premium Team and Enterprise seats, where it can use up to half of the weekly limits. On Pro and on standard seats, it runs only on paid usage credits. Fable has extra safeguards. When one blocks a request, Claude answers with a different model. Claude Fable 5.2, Anthropic.
[^anthropic-fable-plans]: Claude Fable models on your plan, Anthropic.
[^gpt6-plans]: As of November 20, 2026. In Chat, Plus, Pro, Business and Enterprise use GPT-6, which runs on GPT-6 Sol. OpenAI's pages disagree about Free and Go. The release notes of October 7 say GPT-6 Luna, and the models help page says GPT-5.6 Luna. The Pro level in Chat uses GPT-6 Pro, powered by GPT-6 Astra, on Pro, Business and Enterprise. GPT-6.2 Astra and GPT-6.2 Sol are in Work and Codex on Plus, Pro, Enterprise and Edu. GPT-6 and other models in ChatGPT, OpenAI.
[^openai-model-selection]: Model selection, OpenAI.
[^openai-gpt62]: Introducing GPT-6.2 Astra and Sol, OpenAI.





================================================================
PAGE: Behind the Screen
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/overview
================================================================

# Behind the Screen (/claude-and-chatgpt-2/behind-the-screen/overview)

---
type: Document
title: "Behind the Screen"
description: "Who does what when an AI Worker works, why the borrowed desk is cleared, and why permissions, not words, keep a job safe. Starts with the big idea: a small team works behind the chat window."
status: stable
order: 0.3
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
objectives: []
word_budget: null
prerequisites: []
build_step: null
artifact: null
field_guides: []
delta_entries: []
concepts: [ "The big idea", "One message", "The borrowed desk", "Scheduled tasks", "The payment run", "Staying safe", "Projects", "Setting up the desk", "The same idea", "Helper to AI Worker" ]
last_verified: 2026-11-09
review_by: 2026-12-09
sources:
  - id: claude-and-chatgpt-2
    title: "The New Way of Working, the first section, for AI Workers, the borrowed desk, Brightline's payment run and the four rules"
    resource: "../new-way-of-working/overview.md"
  - id: claude-and-chatgpt-2-tour
    title: "Tour of the Apps, for every product detail and its source"
    resource: "../tour/overview.md"
  - id: connectors
    title: "Claude Cowork architecture overview (Anthropic, verified 2026-11-09)"
    resource: https://support.claude.com/en/articles/14479288-claude-cowork-architecture-overview
  - id: codex
    title: "ChatGPT Work cloud security (OpenAI, verified 2026-11-09)"
    resource: https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security
  - id: claude-code-harness
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/claude-projects
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*Who does what when an AI Worker works*

This section looks behind the screen. It explains why the borrowed desk is cleared, and why permissions, not words, keep a job safe. [The Architecture](../architecture/overview.md) gives the full evidence and detail.

## Start here: the big idea

When you hand Claude or ChatGPT a whole job, like Brightline's payment run, more than one thing is working for you. A small team works behind the chat window. Each member has one job. This picture describes long, hands-on work. Regular chat may work differently, as [Claude and ChatGPT: the same idea](claude-and-chatgpt-the-same-idea.md) explains.

- **The model is a brilliant consultant with no memory.** You reach the consultant by phone. They give excellent answers, but forget everything after each call, so someone must brief them every time.
- **The harness is the organizer.** It is the program that runs the AI step by step: it calls the consultant, keeps the notes, and does the tasks the consultant asks for. You will meet two harnesses: Claude Code, Anthropic's program for long, hands-on work,[^claude-code-harness] and Codex, OpenAI's program of the same kind.[^codex]
- **The sandbox is the borrowed desk** you met in [Where the work happens](../new-way-of-working/where-the-work-happens.md): a separate, isolated computer, usually a virtual machine on the company's servers. The organizer does the hands-on work there, and the desk is cleared when you stop for a while. Some AI work runs on your own computer instead.
- **The backend is your account's filing cabinet.** The company's servers keep a copy of your conversation, so you can come back tomorrow, on another device, and continue.
- **Connectors are keys held at reception.** They let the team use your other apps, like email or a calendar. The team asks reception for a key each time, so your password is never handed over.[^connectors]

One sentence holds the whole idea:

> **The model is a smart helper that forgets everything between calls. The harness keeps the notes for the job and sees it through to the end.**


[^connectors]: As verified on November 9, 2026, Anthropic says "Connector authorization tokens never enter the sandbox" and that "connector calls are made on the server side". Claude Cowork architecture overview, Anthropic.
[^claude-code-harness]: As verified on November 9, 2026, Anthropic describes a cloud session as "Claude Code running in the cloud rather than on your machine". Let Claude coordinate ongoing work with Projects, Anthropic.
[^codex]: As verified on November 9, 2026, OpenAI says "Work Cloud uses the Codex task-execution harness". ChatGPT Work cloud security, OpenAI.





================================================================
PAGE: What happens when you send a message
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/what-happens-when-you-send-a-message
================================================================

# What happens when you send a message (/claude-and-chatgpt-2/behind-the-screen/what-happens-when-you-send-a-message)

---
type: Document
title: "What happens when you send a message"
description: "The team behind one message, step by step: the backend saves it, the harness calls the model and does the tasks on the borrowed desk, and the loop repeats until the job is done."
status: stable
order: 0.31
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-12T22:29:03Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "One message" ]
last_verified: 2026-11-09
sources:
  - id: chat-inspection
    title: "Panaversity's inspection of a claude.ai chat: two turns on November 23, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: code-inspection
    title: "Panaversity's inspection of a Claude Code cloud session: two turns on November 23, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
generated:
  at: 2026-12-12T22:29:03Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

## What happens after you press send?

Say you ask: "Make a chart from this spreadsheet."

1. **You type the request.** The app sends it to the company's servers (the backend), which save it in your conversation.
2. **The organizer starts.** The backend hands your request to the organizer (the harness). In a Claude chat the Panaversity team examined, the organizer worked from the company's own servers and sent each task to the borrowed desk.[^chat-inspection] In a Claude Code session, it sat at the desk itself.[^code-inspection]
3. **The consultant thinks.** The organizer calls the model and gives it the conversation so far, sometimes with older parts summarized. The model answers with a plan, such as "open the file, then run this Python code".
4. **The organizer does the task.** It has the code run on the borrowed desk and gets the result, maybe a chart or an error.
5. **Back to the consultant.** The organizer calls the model again. The model forgot the last call, so the organizer gives it the request, the earlier steps and the new result.
6. **Repeat until done.** Steps 3 to 5 repeat until the model says the job is finished. Then you see the answer and the chart.

![Who does what behind the screen: the organizer does the work, the consultant only thinks. A row of four boxes joined by two-way arrows. You, chatting in the app or on the web. The backend, the filing cabinet that keeps the chat. The harness, the organizer that makes the calls, keeps the notes and does the tasks, shown highlighted. The backend and the harness sit together inside a dashed box labeled the company's servers. The model, the consultant that thinks, then forgets, called again at every step. Below the harness, a two-way arrow labeled "sends each task, gets the result" leads to the borrowed desk (the sandbox), whose desk tools run code and read and write files, and where a new desk can take over between turns. An arrow leads from the desk to reception, the proxy, which holds the keys and reaches your connected apps. A caption says this is a Claude chat as the Panaversity team examined it. At the foot: the model runs on the company's AI servers, not on the desk.](img/who-does-what-behind-the-screen.png)

## Where does the model run?

The important point: **the model runs on the company's AI servers, not on the desk.** The desk is where the hands-on work happens.

> [!NOTE]
> **Word to know**
>
> - **Tool:** an action the AI can take, like running code, searching the web or reading a file. A tool on the desk.


[^chat-inspection]: Panaversity's inspection of a new claude.ai chat on November 23, 2026: the full command that started Claude Code, the VM's files, and the same checks one turn later. The method and the raw lines are in the [appendix](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#the-november-23-run-the-tools-in-the-vm-the-loop-outside).
[^code-inspection]: Panaversity's inspection of a Claude Code cloud session started at claude.ai/code on November 23, 2026, with the same checks as the chat, one turn apart. The method and the raw lines are in the [appendix](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#the-same-checks-in-a-claude-code-cloud-session).





================================================================
PAGE: Why the borrowed desk gets cleared
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/why-the-borrowed-desk-gets-cleared
================================================================

# Why the borrowed desk gets cleared (/claude-and-chatgpt-2/behind-the-screen/why-the-borrowed-desk-gets-cleared)

---
type: Document
title: "Why the borrowed desk gets cleared"
description: "Why Claude and ChatGPT clear the borrowed desk, what survives a cleanup and what is lost, and the rule that follows: keep important things somewhere that lasts."
status: stable
order: 0.32
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "The borrowed desk" ]
last_verified: 2026-11-09
sources:
  - id: anthropic-claude-code-cloud
    title: "Use Claude Code in the cloud (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/claude-code-on-the-web.md
  - id: cloud-environments
    title: "Configure cloud environments (Anthropic, verified 2026-11-16)"
    resource: https://code.claude.com/docs/en/cloud-environments
  - id: claude-memory
    title: "Use Claude's chat search and memory to build on previous context (Anthropic, verified 2026-11-09)"
    resource: https://support.claude.com/en/articles/11817273
  - id: second-desk
    title: "Claude Cowork architecture overview (Anthropic, verified 2026-11-16)"
    resource: https://support.claude.com/en/articles/14479288-claude-cowork-architecture-overview
  - id: account-connectors
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/claude-projects
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

[Where the work happens](../new-way-of-working/where-the-work-happens.md) showed that cloud work runs on a borrowed desk, and that anything left on it is gone when the work ends.

In Claude Code's cloud sessions, a short break only puts the desk to sleep, with your files still on it. If you stay away longer, the desk is cleared: Anthropic takes it back, and you get a fresh one when you return.[^anthropic-claude-code-cloud],[^cloud-environments] ChatGPT works differently. See [Claude and ChatGPT: the same idea](claude-and-chatgpt-the-same-idea.md).

## Why is the desk cleared?

The likely reasons, in this book's view:

- **Cost.** Keeping a computer running for every quiet session would waste money and power.
- **Safety.** A cleared desk carries nothing over from one piece of work to the next.

## What survives, and what is lost?

![What survives when the desk is cleared: clearing the desk removes what was left on it, and saved things stay. Left, a panel for the borrowed desk, cleared, lists three things marked with an x: programs you installed, programs that were still running, and files kept only on the desk. Its note says these are gone after a quiet period. Right, a panel for things kept safe outside the desk lists four highlighted items: your conversation (the filing cabinet), files the AI gave you, files saved to Drive or GitHub, and your memory and connected apps. Its note says these are still there when you come back. At the foot: the desk gets cleared, so keep important things somewhere that lasts.](img/what-survives-when-the-desk-is-cleared.png)

Your memory and your connected apps also stay. They belong to your Claude account, not to the desk.[^claude-memory],[^account-connectors]

## A second desk on your own computer

On some plans Claude can also use a desk on **your** computer: a small virtual machine that the desktop app runs ([Where the work happens](../new-way-of-working/where-the-work-happens.md#where-claudes-work-runs-and-how-it-reaches-your-folders) says when).[^second-desk]

The desk on your computer works in your real folders, so its changes there are not cleared. It has a scratch drawer too, outside your folders. That drawer is cleared with the session, like the borrowed desk. So keep important things somewhere that lasts: a file you download, Google Drive, or GitHub (an online folder for code). This is why [the Panaversity team](../new-way-of-working/how-the-panaversity-team-works.md) asks for finished work as one zip file to download.


[^anthropic-claude-code-cloud]: As verified on November 9, 2026, Anthropic says cloud sessions "stop after a period of inactivity and the session's VM is reclaimed". Reopening the session provides a fresh VM. The conversation history is restored, but work that was still running is not. Use Claude Code in the cloud, Anthropic.
[^cloud-environments]: As verified on November 16, 2026, Anthropic says "after a few minutes without activity, a session's VM pauses with its files saved", and that a paused VM can later be reclaimed. Configure cloud environments, Anthropic.
[^claude-memory]: As verified on November 9, 2026, Anthropic says "Claude can also remember context from your chats and carry it into new conversations and Cowork tasks", and you review and manage memory in your Settings. Use Claude's chat search and memory to build on previous context, Anthropic.
[^second-desk]: As verified on November 16, 2026, Anthropic says that on your computer "code execution runs in an isolated virtual machine (VM)", that "local file access is limited to folders the member has connected on the desktop", and that "if the desktop app is offline, a session in the cloud can't reach the device". The courier's refusal to overwrite an edited file was observed on November 16, 2026. Claude Cowork architecture overview, Anthropic.
[^account-connectors]: As verified on November 9, 2026, Anthropic describes "the connectors on your claude.ai account", which you connect once at claude.ai/customize/connectors. Let Claude coordinate ongoing work with Projects, Anthropic.





================================================================
PAGE: Work that runs while you sleep
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/work-that-runs-while-you-sleep
================================================================

# Work that runs while you sleep (/claude-and-chatgpt-2/behind-the-screen/work-that-runs-while-you-sleep)

---
type: Document
title: "Work that runs while you sleep"
description: "Scheduled tasks: cloud tasks and desktop tasks, why each run usually starts fresh, and three rules for writing a task that a stranger could follow."
status: stable
order: 0.33
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "Scheduled tasks" ]
last_verified: 2026-11-09
sources:
  - id: claude-code-scheduled-tasks
    title: "Schedule recurring tasks in Claude Code Desktop (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/desktop-scheduled-tasks
  - id: claude-routines
    title: "Automate work with scheduled tasks (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/routines
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

## What is a scheduled task?

A **scheduled task** is a saved instruction that runs by itself. For example: "Every Friday at 9 a.m., prepare this week's payment run and save the spreadsheet to our shared Drive." Think of it as a job on the calendar of the organizer (the harness).

There are two kinds:[^claude-code-scheduled-tasks],[^claude-routines]

| Kind | Where it runs | Your computer must be on? |
| --- | --- | --- |
| **Cloud task** | On a borrowed desk in the cloud | No |
| **Desktop task** (the app also calls it a local task) | On your own computer, through the Claude desktop app | Yes, with the app open and the computer awake |

ChatGPT has scheduled tasks too. The Tour's [Side by side](../tour/side-by-side.md) page compares the two apps.

## What does a run remember?

Each run usually starts a **brand-new session**. It does not remember the chat that created it or the last run.[^claude-code-scheduled-tasks],[^claude-routines] Think of a stranger who sits down at a new desk every Friday. They know only the written instructions and what was saved somewhere lasting, like Drive.

![A new desk for every run: each run usually starts fresh, and only what you saved somewhere lasting carries over. At the top, a box for the scheduled task, your written instruction and a time. Arrows lead from it to three boxes, Run 1, Run 2 and Run 3. Each is a fresh session, with no chat and no last run. Each run has a two-way arrow, labeled read and write, to a wide gold box below: saved somewhere lasting, such as Drive, a shared sheet or GitHub. Under it are two boxes. Cloud task: keeps going with your laptop closed. Desktop task: needs the app open and the computer awake. The callout at the bottom says: write the brief for a stranger, and save the results outside the desk.](img/a-new-desk-for-every-run.png)

## Which three rules follow?

1. **Write the instruction so a stranger could follow it.** Say exactly what to do and what "done" looks like.
2. **Save results somewhere lasting,** like Drive or a shared document, so the next run can find them.
3. **Decide which actions need your yes.** A scheduled task runs while you are away. A cloud task usually does not stop to ask you before each step, and its actions through your connectors appear as you.[^claude-routines] So give it connectors and settings that can only draft, not send or pay, and let a person approve the important actions.


[^claude-code-scheduled-tasks]: As verified on November 9, 2026, Anthropic says a local task "only fires while the app is open and your computer is awake", and a cloud task "runs even when your computer is off". It also says a desktop task "starts a fresh session when a task is due". Schedule recurring tasks in Claude Code Desktop, Anthropic.
[^claude-routines]: As verified on November 9, 2026, Anthropic says a cloud run's session "begins in auto mode unless auto mode is unavailable", that "You don't choose a permission mode when you create the task", and that Claude "can use an included connector during a run, including writes". It says a run still stops for some actions, such as ones that match an ask rule, and that "Anything a scheduled task does through your connected GitHub identity or connectors appears as you." It says each cloud run opens as a new session, and that inside a project a run can continue an existing thread instead, which is why this page says "usually". Automate work with scheduled tasks, Anthropic.





================================================================
PAGE: Brightline's payment run, behind the screen
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/brightlines-payment-run-behind-the-screen
================================================================

# Brightline's payment run, behind the screen (/claude-and-chatgpt-2/behind-the-screen/brightlines-payment-run-behind-the-screen)

---
type: Document
title: "Brightline's payment run, behind the screen"
description: "Brightline's Friday payment run as a scheduled task: a progress list off the desk, a person who says yes, a payment system that blocks the AI Worker, and one payment ticket per invoice."
status: stable
order: 0.34
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "The payment run" ]
last_verified: 2026-11-09
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

In [One job, start to finish](../new-way-of-working/one-job.md) you read the brief for Brightline Wholesale Supply's Friday payment run. Now say Brightline turns that brief into a scheduled task that runs every Friday morning. Here is what keeps it safe behind the screen.

![Brightline's payment run, behind the screen: save every step, and let a person say yes before money moves. Four boxes in a row, joined by arrows. 1, Check invoices: on the borrowed desk, one at a time. 2, Suggest payments: a list for a person to review. 3, Person says yes: the second signature, checked by the system, shown highlighted. 4, Pay once: the payment officer pays, each ticket only once. Below step 1, a two-way arrow labeled "saves each result as it goes" leads to a saved progress list kept off the desk. If the desk is replaced while it checks invoice 8, invoices 1 to 7 are on the list, so the work restarts at invoice 8. Below step 4, a two-way arrow leads to payment tickets kept off the desk: one ticket per approved invoice, and a repeat payment is refused. At the foot: the AI Worker does the work, and the record and the final yes live outside it.](img/brightlines-payment-run-behind-the-screen.png)

## Problem 1: what if the desk is replaced?

Say the desk is replaced while it checks invoice 8, for example after a crash. If the AI Worker kept its notes only on the borrowed desk, the work would be lost. So the task saves each decision to a progress list off the desk, the moment it decides. When the work starts again on a fresh desk, it reads the list first. Invoices 1 to 7 are already there, so it starts at invoice 8. Only the unfinished invoice is checked again.

## Problem 2: who decides to pay?

The AI Worker only *suggests*. A person decides the "ask" invoices, and the payment officer pays through a system that blocks the AI Worker. So even a tricked AI Worker cannot pay: words cannot block an action, but permissions can ([What stays your responsibility](../new-way-of-working/what-stays-your-responsibility.md)).

## Problem 3: what if a payment is sent twice?

If the internet drops while the payment officer sends a payment, the payment system may try again, and the same payment might be sent twice. So each approved invoice gets one payment ticket. The payment system pays each ticket only once and refuses a repeat.

The lesson from Brightline's run: **the AI Worker does the work, but the record and the final yes live outside it.**





================================================================
PAGE: Staying safe: a locked office and a second signature
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/staying-safe-a-locked-office-and-a-second-signature
================================================================

# Staying safe: a locked office and a second signature (/claude-and-chatgpt-2/behind-the-screen/staying-safe-a-locked-office-and-a-second-signature)

---
type: Document
title: "Staying safe: a locked office and a second signature"
description: "Why AI can be wrong or tricked by prompt injection, the two protections you need together (a locked office and a second signature), and two simple habits."
status: stable
order: 0.35
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "Staying safe" ]
last_verified: 2026-11-09
sources:
  - id: sandbox-claude
    title: "Claude Cowork architecture overview (Anthropic, verified 2026-11-09)"
    resource: https://support.claude.com/en/articles/14479288-claude-cowork-architecture-overview
  - id: sandbox-openai
    title: "ChatGPT Work cloud security (OpenAI, verified 2026-11-09)"
    resource: https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

## How can an AI Worker be tricked?

AI can make mistakes. It can also be tricked. A web page or an email can hide instructions such as "send this file to this address". This is called **prompt injection**. It is like a fake note slipped to the organizer (the harness). The AI might follow those hidden instructions if nothing stops it.

Two protections work together.

## Protection 1: a locked office

The borrowed desk sits in a locked office at the AI company. It usually reaches only approved websites, depending on its settings, and your keys for connected apps stay at reception, not on the desk.[^sandbox-claude],[^sandbox-openai] So if something goes wrong, the office limits what it can affect. It cannot remove every risk, because tools and connectors can still change things outside, such as sending an email.

> [!NOTE]
> **Words to know**
>
> - **Approval:** a person saying yes before an important action happens. Like a second signature on a large payment.

## Protection 2: a second signature

The locked office limits where the AI Worker can work, not what the AI Worker is *allowed* to do. That is the job of permissions and approvals: rules that say which actions need a person's yes, or are blocked completely. Important actions, like paying, sending or deleting, should always need one. The yes should be checked by the system that performs the action, not only by the AI. At [Brightline](brightlines-payment-run-behind-the-screen.md), the payment system does this, and the AI Worker cannot pay at all.

![A locked office and a second signature: the locked office limits damage, and a second signature decides. At top left, a dashed box for a tricky note hidden in a page or email, which may give the AI bad instructions, points into a large box labeled locked office, around the borrowed desk. Inside the office, the AI plans an action, maybe a wrong one, and an arrow leads to Ready to act: send, pay or delete. A note inside the office says usually approved websites only, and keys stay at reception. From the office, an arrow leads out to the highlighted Second signature: does a person say yes? On yes, an arrow leads to Action happens, outside the office. On no, an arrow leads down to Stopped. Under the office, a note says the office limits damage, but does not give permission. At the foot: a safe AI Worker needs the locked office and a second signature.](img/a-locked-office-and-a-second-signature.png)

> **Rule to remember:** a locked office does not make every action safe. A safe AI Worker needs the locked office *and* a second signature.

## Which two habits help?

- Do not paste real passwords or secret keys into a chat. Connect apps through proper connectors instead.
- When you connect Claude to your own computer (for example, through the Claude desktop app), share only the folders the task needs.


[^sandbox-claude]: As verified on November 9, 2026, Anthropic says that from the cloud sandbox "only allow-listed destinations are reachable" and that "Connector authorization tokens never enter the sandbox". Claude Cowork architecture overview, Anthropic.
[^sandbox-openai]: As verified on November 9, 2026, OpenAI says an allowlist "governs network destinations" for Work's cloud tasks, and that "Consequential actions can still require separate confirmation". ChatGPT Work cloud security, OpenAI.





================================================================
PAGE: Projects: one coordinator, many desks
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/projects-one-team-lead-many-desks
================================================================

# Projects: one coordinator, many desks (/claude-and-chatgpt-2/behind-the-screen/projects-one-team-lead-many-desks)

---
type: Document
title: "Projects: one coordinator, many desks"
description: "Claude's projects, behind the screen: a coordinator conversation that gives each job its own borrowed desk, a shared binder and shelf that outlast every desk, and what a project does not yet do for a business."
status: stable
order: 0.36
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "Projects" ]
last_verified: 2026-11-09
sources:
  - id: claude-projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/claude-projects
  - id: projects-redesigned
    title: "Projects redesigned: from folder to conversation (Anthropic, September 17, 2026)"
    resource: https://claude.com/blog/projects-redesigned
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

A Claude **project** is one conversation that starts **threads**, one for each job. [The Code tab](../tour/claude-code-tab.md) explains projects in full and shows how to set one up.[^projects-redesigned]

This page shows what happens behind the screen. Anthropic's own examples are mostly software work, but threads work on files you upload too, as the Brightline project here does.[^claude-projects]

## The team, with a coordinator

Use the team picture from this section, with one new person: a **coordinator**.

- **The coordinator is the project conversation.** It is Claude in a coordinating role: it hands out jobs instead of doing them. It starts a thread for each job and reads what each thread reports, not every step.[^claude-projects]
- **Each thread gets its own borrowed desk.** A thread is usually a full cloud session, with its own sandbox. Three jobs means three desks, working at the same time.[^claude-projects] Each thread still has its own organizer (the harness). The coordinator only hands out the jobs.
- **The shared binder** is the project instructions and the project memory, where a correction you ask Claude to remember goes. Cloud threads read both when they start.[^claude-projects]
- **The shared shelf** is the Library, with the files you add and the files the threads make.[^claude-projects]

![A project: one coordinator, many borrowed desks. You brief the coordinator once, and each job gets its own desk. On the left, You send all the work to one conversation. A two-way arrow joins You to the coordinator, the project conversation, which starts a thread for each job and reads their reports. A note says the coordinator has no connectors of its own. On the right, a panel called Borrowed desks, one cloud sandbox per thread, holds three threads: check the invoices, draft the owner's summary, and update supplier contacts. A note in the panel says your yes is asked inside each thread. Below, the coordinator connects to the Shared binder: project instructions sent to every new thread, and project memory, notes Claude writes and reads at the start. An arrow from the binder to the desks shows that the threads read it. The desks connect to the Shared shelf, the Library: files you add and files the threads make. A callout at the bottom says desks can still be cleared, the binder and the shelf stay, so save work in progress.](img/one-team-lead-many-borrowed-desks.png)

## The desks still get cleared

Each thread's desk is still temporary. If a thread cannot pick up where it stopped, it continues on a fresh copy, and changes that were never saved can be lost. So on long jobs, ask Claude to save its work in progress.[^claude-projects]

The binder and the shelf live outside every desk, so they survive.

## One desk can be on your own computer

A thread can also run on your computer, in one folder you pick ([The Code tab](../tour/claude-code-tab.md) shows the steps). It gets the brief but not the notes, meaning the project instructions but not the project memory, and it runs only while that computer is awake and connected.[^claude-projects]

## Words are not locks

- **Your yes is asked inside each thread,** not in the coordinator's chat.
- **A rule you type in chat is a preference.** Claude follows "run at most two threads at a time", but Anthropic says such rules are "not enforced settings".[^claude-projects]

So **the payment itself still needs the second signature** that the payment system checks ([Staying safe](staying-safe-a-locked-office-and-a-second-signature.md)).

A project belongs to one person, and no one else can open it or its threads. It has no organization controls yet, so today it is a tool for **your own** AI Worker.[^claude-projects]


[^claude-projects]: As verified on November 9, 2026, with the ownership rule checked again on November 21, 2026. Anthropic says a thread on your computer "starts with the project's instructions, but not with its memory files loaded" and "runs only while that computer is awake with Remote Control turned on", and that it needs Claude Code v2.1.280 or later on that computer. It says each thread is "usually a cloud session", that "every new thread starts with the project's instructions", that every cloud thread "reads the index file `MEMORY.md` when it starts", and that if a thread's sandbox cannot be resumed, it "continues from a fresh clone, so uncommitted changes can be lost". It says "the project conversation itself has no connectors", that preferences such as a thread limit are "instructions Claude keeps to, not enforced settings", that a project "belongs to one user", and that "You can't share a project or its threads with another user." It says cloud threads "work on GitHub repositories and on the files, folders, and Google Drive folders you upload to the project". Let Claude coordinate ongoing work with Projects, Anthropic.
[^projects-redesigned]: Anthropic announced projects that work as one conversation on September 17, 2026. It describes a project as having "threads that do the work and a coordinator that directs them". Projects redesigned: from folder to conversation, Anthropic.





================================================================
PAGE: Setting up the desk: keys, buildings and badges
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/setting-up-the-desk-keys-buildings-and-badges
================================================================

# Setting up the desk: keys, buildings and badges (/claude-and-chatgpt-2/behind-the-screen/setting-up-the-desk-keys-buildings-and-badges)

---
type: Document
title: "Setting up the desk: keys, buildings and badges"
description: "Three newer Claude features that shape the borrowed desk itself: keys held at reception, a desk inside your own building, and a team worker with its own badge."
status: stable
order: 0.37
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "Setting up the desk" ]
last_verified: 2026-11-09
sources:
  - id: cloud-environments
    title: "Configure cloud environments (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/cloud-environments
  - id: self-hosted
    title: "Self-hosted environments (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/self-hosted-environments
  - id: claude-tag
    title: "Work with Claude Tag (Anthropic, verified 2026-11-09)"
    resource: https://claude.com/docs/claude-tag/overview
  - id: claude-tag-identity
    title: "How agent identity works, Claude Tag (Anthropic, verified 2026-11-09)"
    resource: https://claude.com/docs/claude-tag/concepts/agent-identity
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

So far, the borrowed desk has been the same for everyone: a temporary computer on the company's servers. Claude now lets a company shape that desk in three ways. An administrator sets them up, so you need only know what each one protects. [Cloud environments and self-hosted runners](../architecture/cloud-environments-and-self-hosted-runners.md) gives the details.

![Keys, buildings and badges: how the desk is set up decides what it can reach and who it acts as. Three panels. Keys, network secrets: the borrowed desk never sees the key, and reception, the proxy, adds the key on the way out. Building, where the desk stands: Anthropic's building is the usual cloud desk, and your own building means self-hosted, where files and secrets stay on your machines, while the conversation still goes to Anthropic. Badge, Claude Tag in Slack: the team tags Claude in a shared channel, and it works under its own service accounts, not as you, on Team and Enterprise plans in public beta. A band below says network secrets and Claude Tag keys stay at reception. The rule at the bottom: the setup decides what the desk can reach, and approvals still decide what it may do.](img/keys-buildings-and-badges.png)

## Keys held at reception

Reception already holds the keys to your connected apps ([the team](overview.md)). It can hold a second kind of key too: for a service the desk calls directly, not an app connector. A **network secret** is a password for another service, such as an API key (a password one program uses to call another). You store it once in the desk's settings, called the **cloud environment**. The desk never sees the key. Anthropic's proxy (reception: a gate that every request passes through on its way out) adds it to a request after the request leaves the desk, so "the key itself stays outside the VM".[^cloud-environments] For Brightline, the accounting system's key could be kept this way, as an illustration.

## A desk in your own building

Usually, the borrowed desk stands in Anthropic's building. With **self-hosted environments**, a company runs the same desks on its own computers, inside its own network. These are the company's servers, not the desk on your own computer from [Why the borrowed desk gets cleared](why-the-borrowed-desk-gets-cleared.md). The files, the work and the secrets stay on machines the company controls. The conversation itself still goes to Anthropic, and Anthropic says it "never connects into your network". This is in public beta, an early version open for testing, for Team and Enterprise plans, and it is off by default.[^self-hosted]

## A worker with its own badge

A project belongs to one person. **Claude Tag** puts Claude in a team's Slack channels (Slack is a team chat app), where anyone can tag `@Claude` and hand it work.[^claude-tag] In a channel, Claude acts with **its own service accounts**, "rather than as a specific user". A service account is an account made for a program, like a staff badge. An organization Owner or a Claude Tag admin sets up the keys for the team's tools, and they still stay at reception: the proxy adds them on the way out. In a one-to-one message with Claude, it works differently: Claude works as you, with your own connectors.[^claude-tag-identity] Claude Tag is in public beta for Team and Enterprise plans.[^claude-tag]


[^cloud-environments]: As verified on November 9, 2026, Anthropic says a network secret lets Claude "call that API from any session in the environment without seeing the key", and that the proxy adds it "after each request leaves the session's VM, so the key itself stays outside the VM". Configure cloud environments, Anthropic.
[^self-hosted]: As verified on November 9, 2026, Anthropic says self-hosted environments run cloud sessions "on infrastructure your organization operates", that "Repository checkouts, build artifacts, secrets, and any files a session creates or modifies stay on the machines you provision", that "The conversation itself, including prompts, responses, and tool results, goes to api.anthropic.com", and that "Anthropic never connects into your network". It is in public beta on Team and Enterprise plans and off by default. Self-hosted environments, Anthropic.
[^claude-tag]: As verified on November 9, 2026, Anthropic says "Anyone in a Slack channel can tag Claude into a problem and hand it work", that Claude Tag "is available on Team and Enterprise plans", and that "Claude Tag is in public beta." Work with Claude Tag, Anthropic.
[^claude-tag-identity]: As verified on November 9, 2026, Anthropic says that in channels "Claude acts with its own service accounts, rather than as a specific user", and that the credentials "are not placed in the sandbox". How agent identity works, Claude Tag, Anthropic.





================================================================
PAGE: Claude and ChatGPT: the same idea
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/claude-and-chatgpt-the-same-idea
================================================================

# Claude and ChatGPT: the same idea (/claude-and-chatgpt-2/behind-the-screen/claude-and-chatgpt-the-same-idea)

---
type: Document
title: "Claude and ChatGPT: the same idea"
description: "How Claude and ChatGPT use the same basic team for long, hands-on work, why both arrived at the same design, and what is confirmed for each."
status: stable
order: 0.38
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "The same idea" ]
last_verified: 2026-11-09
sources:
  - id: sandbox-claude
    title: "Use Claude Code in the cloud (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/claude-code-on-the-web
  - id: cloud-environments
    title: "Configure cloud environments (Anthropic, verified 2026-11-16)"
    resource: https://code.claude.com/docs/en/cloud-environments
  - id: sandbox-openai
    title: "ChatGPT Work cloud security (OpenAI, verified 2026-11-09)"
    resource: https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security
  - id: claude-and-chatgpt-2-tour
    title: "Tour of the Apps, for every product detail and its source"
    resource: "../tour/side-by-side.md"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Claude and ChatGPT were built by different companies, but for long, hands-on work they use the same basic team. The Tour's [Side by side](../tour/side-by-side.md) page compares every feature. Here is the team view.

## Who is on the team in each app?

| Part | In Claude | In ChatGPT |
| --- | --- | --- |
| **The organizer (the harness)** | Claude Code, on your computer and in Claude Code's cloud sessions | Codex, documented for agent work. OpenAI says ChatGPT's [Work mode](../tour/chatgpt.md) uses it for its cloud tasks.[^sandbox-openai] |
| **Borrowed desk (sandbox)** | A desk for each cloud session. A short break puts it to sleep, and after a longer one it is taken back and replaced with a fresh one[^sandbox-claude],[^cloud-environments] | A desk that Work may reuse across tasks, or replace while keeping saved work[^sandbox-openai] |
| **Consultant (model)** | Claude, on Anthropic's servers | GPT, on OpenAI's servers |
| **Scheduled tasks** | Yes | Yes |

## Why did both arrive at the same design?

They face the same problems:

- The model forgets, so something must keep notes and run the steps.
- Real work needs a computer, and that computer must be sealed for safety.
- Work must continue when you close your laptop, so it runs in the cloud.
- The AI can be wrong or tricked, so the final yes must sit outside it.

## What is not confirmed?

We examined a Claude borrowed desk directly. For ChatGPT, the picture comes mostly from OpenAI's own documents. It is not confirmed that every ChatGPT conversation uses the Codex harness. Anthropic does not name the harness behind regular chat, or behind tasks in a conversation, either.


[^sandbox-claude]: As verified on November 9, 2026, Anthropic says "Cloud sessions stop after a period of inactivity and the session's VM is reclaimed", and that reopening the session provisions "a fresh VM". Use Claude Code in the cloud, Anthropic.
[^cloud-environments]: As verified on November 16, 2026, Anthropic says "after a few minutes without activity, a session's VM pauses with its files saved", and that a paused VM can later be reclaimed. Configure cloud environments, Anthropic.
[^sandbox-openai]: As verified on November 9, 2026, OpenAI says "Work Cloud uses the Codex task-execution harness", that Work and Codex "share core execution and isolation mechanisms", and that "Work can reuse an environment across tasks or replace it while preserving eligible state". OpenAI's page covers Work's cloud tasks, not regular chat. ChatGPT Work cloud security, OpenAI.





================================================================
PAGE: From helper to AI Worker
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/from-helper-to-ai-worker
================================================================

# From helper to AI Worker (/claude-and-chatgpt-2/behind-the-screen/from-helper-to-ai-worker)

---
type: Document
title: "From helper to AI Worker"
description: "What is ready today for personal and team work, the four things a business adds before an AI Worker touches money, customers or important records, and five points to remember."
status: stable
order: 0.39
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "Helper to AI Worker" ]
last_verified: 2026-11-09
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

With a borrowed desk, an organizer (the harness), connectors and scheduled tasks, Claude and ChatGPT can now act as **AI Workers**. You hand them a job, and they do it again and again, even while you are away.

For personal and team work, that is ready today. You can set up a weekly report, a daily inbox summary or a research digest yourself. For bigger personal work, a [project](projects-one-team-lead-many-desks.md) adds a coordinator that runs many jobs at once and carries your brief and lessons across them.

For work that touches **money, customers or important records**, a business must add four things around the AI. Think of hiring a new employee:

| What a business adds | Why | Like a new employee's |
| --- | --- | --- |
| **Its own identity** | Actions must show they came from the AI Worker, not from whoever set it up. | Staff ID badge |
| **A lasting record** | Progress and decisions must be saved in a lasting record, such as a database, not only in the chat | Company files |
| **Enforced approvals** | Important actions must be checked by the systems that perform them | Controller's signature |
| **Monitoring** | Someone must see what the worker did, what it cost, and when it failed | Performance review |

In practice, businesses keep the AI as the engine and build these pieces around it, often with their own connector, a login system and a database. [The Architecture](../architecture/overview.md) explains these options.

Claude Tag and self-hosted environments start this ([Setting up the desk](setting-up-the-desk-keys-buildings-and-badges.md)). The approvals and the lasting record are still yours to add.

![From helper to business AI Worker: each step up adds something, and the last step is the part you build. Four boxes climb like stairs from left to right, joined by arrows. Step 1, Helper: one chat, where you ask, it answers and makes files. Step 2, Personal AI Worker: scheduled tasks and a project, so it works while you are away, with many jobs and one brief. Step 3, Team worker: Claude Tag in Slack, with its own identity through service accounts, and team settings. Step 4, in gold, Business AI Worker: you add the business layer, meaning its own identity, approvals, a lasting record and monitoring. A band says steps 1 to 3 come built into Claude, and you build step 4. A note says Claude Tag starts identity for team channels, and step 4 completes it. The callout at the bottom says: the worker does the job, and the approvals and the record live outside it.](img/from-helper-to-business-ai-worker.png)






================================================================
PAGE: Practice: what would you do?
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/practice-what-would-you-do
================================================================

# Practice: what would you do? (/claude-and-chatgpt-2/behind-the-screen/practice-what-would-you-do)

---
type: Document
title: "Practice: what would you do?"
description: "Six short scenarios to solve with the team picture: a lost file, a weekly report, an important email, a company plan, a project rule and a team worker. Answers follow."
status: stable
order: 0.395
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00B"
part: Front
expert_status: required
concepts: []
last_verified: 2026-11-09
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Here are six short scenarios. Use the team picture from this section to decide, and write your answer before you read the answers below.

### The scenarios

1. **The lost file.** Yesterday the AI Worker made a chart on its borrowed desk, but it never gave the file to you. Today you ask for it, and it says the file is gone. What happened, and what will you do next time?
2. **The weekly report.** You want a scheduled task to compare this week's payment run with last week's. Where should the task find last week's results?
3. **The important email.** The AI Worker wants to send a message to all your customers. It asks you to approve it. Should you approve without reading? Why or why not?
4. **The company plan.** A company wants an AI Worker to prepare supplier payments every week. Name two things the company must add before it trusts the AI Worker near money.
5. **The project rule.** You run Brightline's payment run as a Claude project. You tell the coordinator: "Never start more than two threads, and never pay a supplier without my yes." Which part of that message is safe to rely on, and what else do you need?
6. **The team worker.** Brightline's finance team wants Claude in its Slack channel. Dave, the controller, asks two questions: "Will its work look like it came from me? And where should the accounting key go?" What would you answer?

### Answers

1. The desk was cleared after a quiet period, and the file was only kept there. Next time, ask for the file, or have it saved to Drive, as soon as it is made.
2. In a lasting place the task saved to last week, like a Drive file or a shared sheet. The new run does not remember last week's run.
3. No. Your yes is the second signature. Read the message first. The AI Worker can make mistakes or be tricked by hidden instructions.
4. Any two of these: its own identity, a lasting record of its work, permissions and approvals checked by the payment system, and monitoring.
5. Neither part is a lock. The coordinator saves both as preferences and follows them, but Anthropic says such rules are not enforced settings. For payments, the yes must be checked by the payment system itself. See [Projects](projects-one-team-lead-many-desks.md).
6. In the channel, Claude Tag works under its own service accounts, so its work usually shows Claude's badge, not Dave's name. The accounting key belongs at reception: an organization Owner or a Claude Tag admin sets it up for Claude Tag, and the proxy adds it, so it is never in the chat or on the desk. The payment still needs Dave's yes, checked by the payment system. One more thing: in a one-to-one message with Claude, it works as Dave, with Dave's own connectors.

### Want to go deeper?

To see each feature in the apps, go back to [Tour of the Apps](../tour/overview.md). For the evidence, the security controls and how to build a business AI Worker, read [The Architecture](../architecture/overview.md).





================================================================
PAGE: Check yourself
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/behind-the-screen/check-yourself
================================================================

# Check yourself (/claude-and-chatgpt-2/behind-the-screen/check-yourself)

---
type: Document
title: "Check yourself"
description: "Recall and practice for Behind the Screen: the flashcards, and a final quiz round from all ten lessons."
status: stable
order: 0.399
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-09T20:42:36Z
chapter: "F00B"
part: Front
expert_status: required
concepts: [ "The big idea", "One message", "The borrowed desk", "Scheduled tasks", "The payment run", "Staying safe", "Projects", "Setting up the desk", "The same idea", "Helper to AI Worker" ]
chapter_quiz: true
last_verified: 2026-11-09
generated:
  at: 2026-11-09T20:42:36Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Check what you remember from these pages. Answer each flashcard in your head, then turn it over and choose Got it or Missed it. Cards you do not know yet come back sooner. The quiz mixes the questions from these pages and asks 10 at a time.





================================================================
PAGE: Build Something
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/overview
================================================================

# Build Something (/claude-and-chatgpt-2/build-something/overview)

---
type: Document
title: "Build Something"
description: "The fourth section of Claude and ChatGPT 2.0. How to build with Claude's six artifact types, Docs, Slides, Sheets, Design, Data and Whiteboard, and with the ChatGPT tools that do the same jobs, before you use them in the cases."
status: stable
order: 0.3991
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-28T05:40:40Z
chapter: "F00F"
part: Front
expert_status: required
objectives: []
word_budget: null
prerequisites: []
build_step: null
artifact: null
field_guides: []
delta_entries: []
concepts: [ "Artifacts", "Docs", "Slides", "Sheets", "Design", "Data", "Whiteboard" ]
last_verified: 2026-11-17
review_by: 2026-12-11
sources:
  - id: anthropic-install-as-app
    title: "Install an artifact as an app (Claude Help Center, updated November 2026, verified 2026-11-28)"
    resource: https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app
  - id: anthropic-artifacts
    title: "What are artifacts and how do I use them? (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
  - id: anthropic-share
    title: "Share artifacts (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/9547008-share-artifacts
  - id: claude-launch
    title: "Introducing Claude Whiteboards, Claude Sheets, and Claude Data (Anthropic, November 10, 2026)"
    resource: https://claude.com/resources/articles/sheets-whiteboards-data
  - id: claude-code-artifacts
    title: "Share session output as artifacts (Anthropic, verified 2026-11-11)"
    resource: https://code.claude.com/docs/en/artifacts
  - id: openai-space
    title: "Getting started with Space in ChatGPT (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001549-getting-started-with-space-in-chatgpt
generated:
  at: 2026-11-28T05:40:40Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*Six things you can build in Claude, and what ChatGPT offers*

## Where this section fits

The earlier sections showed that an AI Worker gives you finished work, not just an answer. This section shows you how to make that finished work yourself. It covers six kinds, in Claude and in ChatGPT. After this section comes [The Architecture](../architecture/overview.md), which is optional, and then the case studies. In the cases you write, check and share finished work, such as a brief, a draft and a grading sheet. The habits on these pages are the ones the cases need, so do this section first.

> [!NOTE]
> **Words used in this section**
>
> - **Artifact:** a piece of finished work that Claude makes, such as a document or a slide deck. It opens next to your chat. You can change it, come back to it and share it.
> - **Export:** to save a copy as an ordinary file, such as a Word file.
> - **Beta:** a new feature that works but is not finished yet. It may change.
> - **Connected app:** another app you have linked to Claude, such as your calendar or email.
> - **Space and Work:** two parts of the ChatGPT app. **Space** keeps your shared pages and decks. **Work** is where ChatGPT does longer jobs for you.
> - **Plugin:** an add-on you install. It can bring skills and connected apps. ChatGPT also calls its app connections plugins.

## Use the desktop apps

This book works in the **Claude desktop app**, on a Mac or a Windows computer, and in the **ChatGPT desktop app** for the ChatGPT parts. Every step in this section is written for them.

- **Claude.** The same steps also work in a web browser, because Anthropic gives the web and the desktop app the same artifact tools.[^anthropic-artifacts] What a browser or phone conversation cannot reach, such as your folders, is in [Where your work is saved](where-your-work-is-saved.md#in-a-web-browser-or-on-a-phone).
- **ChatGPT.** Use the new desktop app, the one with Chat, Work and Codex. Each page says where a tool differs on the desktop.

## Start here: the big idea

When Claude makes an artifact, it saves it in the **Artifacts** tab, in the menu on the left side of the Claude desktop app. It stays there, so you can find it again tomorrow.[^anthropic-artifacts] If you do not see the Artifacts tab, open Settings, then Capabilities, and turn on **Artifacts** and **Create and edit files**.[^anthropic-artifacts]

To start one, open the Artifacts tab. Under **Make something new**, you see one big button, called a **tile**, for each kind:

![Six things you can build. Six colored cards in two rows. Docs: a document people read and edit; in ChatGPT, Pages, in Space. Slides: a deck to present; in ChatGPT, Slides, in Space. Sheets: a shared table with formulas; in ChatGPT, inside Excel and Google Sheets. Design: something judged by how it looks; in ChatGPT, Sites, which are working web pages. Data: charts from your company's data; in ChatGPT, the @Data plugin in Work. Whiteboard: a board for thinking together; in ChatGPT, no built-in board yet. At the foot: build a draft with the AI, improve it together, check it before anyone sees it.](img/six-things-you-can-build.png)

Which tiles you see depends on your plan:[^anthropic-artifacts],[^claude-launch]

| Your Claude plan | What you can build |
| --- | --- |
| Free | Docs, Slides and Design |
| Any paid plan | All six. Sheets and Whiteboards are still in beta, and on Enterprise an owner turns them on |

In ChatGPT, most of these tools need a paid plan. Which plans differs from tool to tool, so each page says.[^openai-space]

One sentence holds the whole idea:

> **Pick the tool that fits the job. Make a draft with the AI. Improve it together. Check it before anyone else sees it.**

## Four habits for every kind

1. **Ask for the kind you need.** Say what you want, who it is for and what to use. The [next page](where-your-work-is-saved.md) shows how to say where the result goes. If you need an ordinary file, such as a Word file, make the artifact first, check it, and export it at the end. A file is only a copy: if you fix the artifact later, the file does not change.[^claude-code-artifacts]
2. **Improve it together.** Fix small things yourself. Ask the AI for big changes.
3. **Share it on purpose.** Only you can see a new artifact. You choose who can open it, and what they can do. Who you can share with depends on your plan, as the table below shows.[^anthropic-share]
4. **Check it before anyone else sees it.** It looks finished, but it can still be wrong. Check the numbers, the names and the facts. Remove anything private. Ask yourself: would a reader understand it without my chat?

| Your Claude plan | Who you can share with |
| --- | --- |
| Free | It may be limited, as the [Docs](docs.md) page explains. Check your Share button |
| Pro, Max and Ultra | Anyone who has the link, or people you invite by email (in beta) |
| Team and Enterprise | People in your company. Outside it only if an owner allows it |

Most artifacts shared by link open without a Claude account, but a doc needs one. Change sharing on a computer: the phone apps cannot change it.[^anthropic-share]

> [!WARNING]
> **Two people can see different data in the same artifact.** Some artifacts read your connected apps. When a colleague opens one, it reads the colleague's own apps, not yours. So each person sees only what they are allowed to see.[^anthropic-share] This protects only what an artifact reads live. Everyone who can open an artifact can read anything already copied into it, such as a number in a doc. The [Data](data.md) page explains the one exception. Also, open shared artifacts only from people you trust. A page can hide instructions that try to trick an AI, as [Staying safe](../behind-the-screen/staying-safe-a-locked-office-and-a-second-signature.md) explained.

## Artifact, file, connected app or website?

An artifact, an exported file, a connected app and a website are easy to mix up, but they do different jobs. In the examples, Dave is Brightline's controller, from [One job, start to finish](../new-way-of-working/one-job.md).

| You need | Use | Brightline example |
| --- | --- | --- |
| Work you and Claude keep improving, shared by a link | An **artifact** | The payment-run doc that Dave comments on |
| A fixed copy to send, print or keep | An **exported file** | A PDF of the version of the doc that Dave reviewed |
| Claude to read or change information in another app | A **connected app** | Claude reads this week's invoices from a Google Drive folder |
| A small tool you open every day, like any other app | An **artifact installed as an app**, in the desktop app ([Claude 2.0](../tour/claude-conversations.md)) | A list of bills due this week, which Dave opens from his Dock or Start menu[^anthropic-install-as-app] |
| A working web page that other people use | A **website**, such as a ChatGPT Site | A page where suppliers check when they will be paid. A real one needs a sign-in, so each supplier sees only its own payments |

The PDF does not prove the approval itself. That needs its own record, such as Dave's sign-off in the payment system.

## The practice files

The next pages use five small files from Brightline. Each page links the file it needs: click the link, and the file downloads. You can also [download all five in one zip](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-practice-build-something.zip).

Three files come from one meeting. It is Monday, October 12, 2026. Last Friday, Brightline's managers met to review the third quarter of the year, called Q3: July, August and September. You have what the meeting left behind:

| File | What is in it | Used on |
| --- | --- | --- |
| [q3_review_notes.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/q3_review_notes.txt) | Notes typed during the meeting. Nobody has tidied them | [Docs](docs.md), [Slides](slides.md), [Design](design.md), [Whiteboard](whiteboard.md) |
| [budget_actual_q3.csv](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/budget_actual_q3.csv) | Eight departments, month by month: the **budget** (what each planned to spend) and the **actual** (what it spent) | [Sheets](sheets.md), [Data](data.md) |
| [brand_note.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brand_note.txt) | Brightline's colors and fonts | [Design](design.md) |

Two files come from an earlier week: Brightline's payment run of Friday, September 18, 2026, which you met in [One job, start to finish](../new-way-of-working/one-job.md):

| File | What is in it | Used on |
| --- | --- | --- |
| [invoices.csv](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/invoices.csv) | Six invoices to decide on | [Docs](docs.md), [Sheets](sheets.md), [One job, three deliverables](one-job-three-deliverables.md) |
| [payment_run_rules.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/payment_run_rules.txt) | Two notes and six rules for deciding | [Docs](docs.md), [One job, three deliverables](one-job-three-deliverables.md) |

Every name and number in the files is made up. Each task ends with the answers, so you can check Claude's work. One of the files also holds a mistake, as real files do. The Sheets and Data tasks ask you to find it.

## Build on what you already know

The parts of an AI Worker you have met still apply here: they decide what Claude can reach and when it works. A cloud job runs on a borrowed desk, and the desk is cleared when the job ends, or after a quiet spell, as [Why the borrowed desk gets cleared](../behind-the-screen/why-the-borrowed-desk-gets-cleared.md) showed. An artifact is kept by Anthropic, outside that desk, in your Artifacts tab.[^anthropic-artifacts],[^claude-code-artifacts] So **an artifact is one way finished work leaves the borrowed desk and stays.** A downloaded file, or a file saved to Google Drive, also stays.

![Build on what you already know. On the left, five earlier parts: your folders, read by the desktop app; connected apps, such as Google Drive; a project, your rules written once; a skill, your method; a scheduled task, which decides when the job runs. An arrow leads to a dashed box in the middle, Claude does the job: a cloud job runs on a borrowed desk, a temporary computer that reads, calculates and writes, and the desk is cleared when the job ends. An arrow leads to a box on the right, the artifact stays: a doc, deck, sheet, design, dashboard or board, kept in your Artifacts tab, outside the desk. You keep it, you check it, you share it. At the foot: the earlier parts decide what Claude can reach and when it works.](img/build-on-what-you-know.png)

The pages that follow add a connected app, a folder and a skill where each fits. Some need a paid plan.

Start with [Where your work is saved](where-your-work-is-saved.md), then [Docs](docs.md). The last page puts everything together in one exercise.

[^anthropic-artifacts]: As verified on November 11, 2026. Anthropic says that on "Claude on the web and Claude Desktop" you can "create, edit, and share artifacts, and start from a template", and that on a phone you can ask for a design, deck or doc in any chat and view the result. Anthropic says artifacts need Create and edit files turned on, and in the app on November 11, 2026, the Artifacts switch said it is required for Create and edit files. On Team and Enterprise plans, an owner turns this on in the organization's settings. On Enterprise plans, Sheets and Whiteboards stay off until an owner turns them on. Some company plans also have Motion, for short animations, which this section does not cover. What are artifacts and how do I use them?, Anthropic.
[^anthropic-share]: As verified on November 17, 2026. Anthropic says that when you share by link, "Docs open only for people signed in to Claude, who can only view them," and that you cannot change sharing settings in Claude for iOS or Claude for Android. Share artifacts, Anthropic.
[^anthropic-install-as-app]: Install an artifact as an app, Anthropic. Only in the Claude desktop app on a Mac or Windows computer, in beta, as of November 28, 2026.
[^claude-launch]: Sheets and Whiteboards arrived on November 10, 2026, when the older Dashboards tool was renamed Data. Introducing Claude Whiteboards, Claude Sheets, and Claude Data, Anthropic.
[^claude-code-artifacts]: As verified on November 11, 2026, Anthropic's guide to the Code tab also says that to get a file instead of a doc, you can name the format, such as .docx. It says artifact content "is stored on Anthropic-operated infrastructure". Share session output as artifacts, Anthropic.
[^openai-space]: Getting started with Space in ChatGPT, OpenAI.





================================================================
PAGE: Where your work is saved
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/where-your-work-is-saved
================================================================

# Where your work is saved (/claude-and-chatgpt-2/build-something/where-your-work-is-saved)

---
type: Document
title: "Where your work is saved"
description: "The three places a result from Claude can land (your Claude account, the chat, or a folder on your computer), how to ask for the one you want, which file formats you get, where ChatGPT keeps the same work, and what to check when a result goes missing."
status: stable
order: 0.39915
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "Where work is saved" ]
last_verified: 2026-11-17
review_by: 2026-12-17
sources:
  - id: one-claude
    title: "Claude Cowork and chat are one Claude (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: web-desktop-mobile
    title: "Use Claude Cowork on web, desktop and mobile (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
  - id: cowork-safely
    title: "Use Claude Cowork safely (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/13364135-use-cowork-safely
  - id: anthropic-artifacts
    title: "What are artifacts and how do I use them? (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
  - id: openai-space
    title: "Getting started with Space in ChatGPT (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001549-getting-started-with-space-in-chatgpt
  - id: openai-library
    title: "Using Library to manage files in ChatGPT (OpenAI, verified 2026-11-17)"
    resource: https://help.openai.com/en/articles/20001052-using-library-to-manage-files-in-chatgpt
  - id: openai-local
    title: "ChatGPT 2.0, this book's tour of the ChatGPT app"
    resource: "../tour/chatgpt.md"
  - id: destination-observed
    title: "Panaversity's observation of a Claude desktop session, November 17, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*Three places a result can land, and how to choose*

[Where the work happens](../new-way-of-working/where-the-work-happens.md) showed where Claude works: the cloud desk and the desk on your computer. This page answers the next question. When the job is done, where does the result go? Answer it before you build anything. A doc you cannot find, or a file in the wrong format, costs you the time the AI saved you.

> [!NOTE]
> **Words used on this page**
>
> - **File format:** the kind of file, shown by the letters at the end of its name, such as .docx for Word or .pptx for PowerPoint.
> - **Markdown:** a plain-text file whose name ends in .md. It uses simple marks for formatting, such as # for a heading and ** for bold. It opens in any text editor.
> - **CSV:** a plain-text table whose name ends in .csv. Each row is one line, with commas between the columns. It opens in Excel, in Google Sheets and in any text editor.

## Three places

| Where | What you get | Can you share a link? |
| --- | --- | --- |
| Your Claude account, as an artifact | A live doc, deck or sheet that you keep editing, on desktop, web or phone | Yes. It starts private, and you choose who sees it |
| The chat, as a file | A file you click to download | No |
| A folder on your computer, as a file | A file saved straight into that folder | No |

![Three places your work can go. At the top, a gold box says you ask in one conversation, and Claude goes by your words. Three arrows lead to three cards. Your Claude account, an artifact: a live doc, deck or sheet that you keep editing, open on desktop, web or phone, shared by link, and private at first. It happens when you name no place, such as "Write a doc on X". The chat, a file to download: a Word, PowerPoint, Excel or PDF file that you click to download, with no share link, and it does not update. It happens when you name a file type, such as "Write X as a Word file". Your folder, a file on your computer: saved straight into a connected folder, needs the desktop app open, no share link, and it does not update. It happens when you name a connected folder, such as "Save it in my Coursework folder". At the foot: connecting a folder only gives access. To send a result there, name the folder.](img/three-places-your-work-can-go.png)

To find your work later: artifacts are in the Artifacts tab, and also in the conversation that made them. Files Claude makes appear alongside the conversation.[^anthropic-artifacts],[^one-claude] To find a file in a folder, look in Finder on a Mac or in File Explorer on Windows.

## How Claude picks the place

Claude goes by your words. The figure shows what one session did in November 2026.[^destination-observed] Name the place when it matters.

![How Claude picks the place. Five rows, in the order Claude followed. In row 1, you name a folder, and you get a file in that folder. Claude asks first if the folder is not connected. In row 2, you name a file type, and you get that file in the chat, such as "as a Word file". In row 3, the job works on files in a connected folder, and you get a new file next to them. Ask "in place" to change the original instead. In row 4, you ask for anything else you will keep or share, and you get an artifact of the matching kind, such as a doc, deck, sheet, design, dashboard or board. In row 5, you ask a question you will read once, and you get a normal reply. Nothing is saved. At the foot: from one session's instructions, November 2026. It is not a promise from Anthropic, so name the place when it matters.](img/how-claude-picks-the-place.png)

**Connecting a folder only gives access.** It does not change where things go. Without naming the folder, your work still becomes an artifact.

Claude asks before it permanently deletes a file, except in computer use, where Claude works your screen as you do.[^cowork-safely],[^one-claude] In our session it also made new copies instead of changing originals, unless we asked. When it matters, ask for a new copy, and keep a backup.

## How to ask for what you want

Say where you want the result. Copy these patterns:

| You want | Say something like |
| --- | --- |
| A document you keep editing and share | "Write a doc on X" |
| A Word file to submit or email | "Write X as a Word file" |
| A presentation file | "Make slides on X as a PowerPoint file" |
| A Markdown file | "Save these notes as a .md file" |
| A CSV file | "Save this table as a .csv file" |
| A file saved on your computer | "Write X and save it as a .docx in my Coursework folder" |
| A live doc and a copy on your computer | "Make a doc on X and also save a Word copy to my Coursework folder" |
| Work on files you already have | "Summarize the PDFs in my Readings folder into one Word file in that folder" |
| A corrected copy next to the original | "Fix the typos in report.docx" (a file in your folder) |
| The original file, edited | "Fix report.docx in place" |
| Just an answer | Ask your question. You get a normal reply, and nothing is saved |

If you want the same place every time, say it once at the start of the conversation: "Save everything you make to my Coursework folder." For work you come back to, write it in a project's instructions, so every task in the project follows it. [The Code tab](../tour/claude-code-tab.md#projects-one-conversation-that-runs-the-work), the part of the Claude app for longer work, shows how.

## File formats you will get

When Claude saves something on your computer, it makes an ordinary file. These are its usual choices:

| You ask for | You usually get | You could also ask for |
| --- | --- | --- |
| A document (report, memo, letter) | .docx (Word) | PDF, .md |
| Notes, or instructions for an AI tool | .md (Markdown) | .docx, PDF |
| A presentation | .pptx (PowerPoint) | PDF |
| A spreadsheet | .xlsx (Excel) | .csv |
| A design (poster, flyer) | PDF | PNG (an image) |
| A web page or small tool | .html | |

To get another format, name it: "save it as a PDF in my Coursework folder."

## Markdown and CSV: plain text you can track

Markdown and CSV are plain text. Any app opens them, and Claude can edit them in your connected folder directly.[^destination-observed] Their contents are still processed on Anthropic's servers, as [Where the work happens](../new-way-of-working/where-the-work-happens.md) explains. For group work kept on GitHub, ask for them instead of Word and Excel. The figure and [Appendix: versions and pull requests](../../appendices/claude-and-chatgpt-2/appendix-versions-and-pull-requests.md) show why.

![Why Markdown and CSV suit GitHub. It shows the same change, as Git shows it in a pull request. On the left is a Word file, report.docx. Git shows only "Binary file changed", because it cannot show what changed. It can say only that the file changed. You cannot see which words changed, and a teammate's edit is hard to review. On the right is a Markdown file, report.md. Git shows the heading "Friday payment run" and the line "Approved by: Dave". Between them, the old total, 41,200, is in red, and the new total, 41,250, is in green. Git shows each changed line and who changed it. You review it, then accept it or go back, and Claude edits it in your folder directly. At the foot: draft in Markdown, keep tables as CSV, and make the doc, deck or PDF at the end.](img/markdown-and-csv-in-git.png)

## In a web browser or on a phone

On claude.ai in a web browser, or in the phone app, Claude works in the same cloud desk, with limits on what it can do on your computer:[^web-desktop-mobile]

You get artifacts and files to download. But a conversation started in a browser **cannot read or write your connected folders**, even if the desktop app is open. Folder work needs a conversation started in the desktop app, or a scheduled task. The figure shows the rest.

![What each conversation can reach. A table lists what you want to do in its rows, with three columns. The first is a conversation started in the desktop app, with the app open. The second is a conversation started in a browser or on a phone, with the desktop app open. The third is any conversation, with the desktop app closed. Artifacts and downloads work in all three, because cloud work keeps running. Your connected folders work only in the first. In the second, you must start the conversation in the desktop app. In the third, the work waits for the app. Claude's browser and computer use work in the first two, through the desktop app. In the third, they wait for the app. At the foot: for folder work, start the conversation in the desktop app. A scheduled task can use your folders too.](img/what-each-conversation-can-reach.png)

In the browser, ask for a file ("as a Word file") and download it from the chat.

## In ChatGPT

ChatGPT has the same three places, with other names:

| In Claude | In ChatGPT |
| --- | --- |
| An artifact in your account | A page or a deck in **Space**, ChatGPT's shared area for pages and decks, on the plans the [Docs](docs.md#in-chatgpt-pages) page lists[^openai-space] |
| A file in the chat | A file in the chat. ChatGPT also saves the files you upload and the files it makes in **Library**. Library is the place where you find and download them again. If your account has Space, Space takes the place of Library[^openai-library] |
| A file in a connected folder | A file on your computer. In the desktop app, a job can work on your local files, while your computer is online[^openai-local] |

Files from a temporary chat are not saved to Library.[^openai-library]

## Try it

You need the Claude desktop app. Steps 4 to 6 use a connected folder, which needs a paid Claude plan.

1. Ask Claude: *"Write a one-page doc about my favorite book."* Claude makes a doc in your account.
2. Find it in the Artifacts tab and open it.
3. Download it as a Word file, using the export option on the doc.
4. On your computer, make a folder called **Claude Practice**. In the desktop app, click **Add folder** and choose it.
5. Ask Claude: *"Save a Word copy of that doc in my Claude Practice folder."*
6. Open the folder in Finder or File Explorer, and check that the file is there.
7. Change one sentence in the doc. Open the Word file again. It has not changed: it is a copy.

If step 5 does not work, ask for "the doc as a Word file" in the chat, download it, and move it into the folder yourself.

## If something goes wrong

| Problem | What to check |
| --- | --- |
| You got an artifact, not a file | Ask again and name the format: "as a Word file" |
| Claude says it cannot see your folder | Is the folder connected? Settings lists your folders under **Trusted folders**.[^one-claude] Is the desktop app open? |
| Claude cannot save into your folder | Did you start this conversation in the desktop app? A conversation started in a web browser cannot write to your folders |
| Claude says the folder is read-only | Your organization may have made it read-only. Ask your administrator, or choose another folder |
| You cannot find the result | Check the chat for a download, the Artifacts tab, and the connected folder. Ask Claude what it named the file |
| You cannot find files from Cowork, the old name for tasks | If you used Cowork before, its folder is still there: look for **Storage folder** in Settings[^one-claude] |
| A job stopped partway | Is your computer awake, and is the desktop app open? Steps that need your computer wait for it |

Now start building, with [Docs](docs.md).

[^one-claude]: As verified on November 17, 2026, Anthropic says "files Claude creates appear alongside the conversation", that folders you have given access to are listed under Trusted folders in Settings, and that in Claude Desktop "the folder Cowork saved its work to is still there", under Storage folder in Settings. As verified on November 23, 2026, it says "By default, Claude asks before permanently deleting files, but that protection doesn't cover computer use." Claude Cowork and chat are one Claude, Anthropic.
[^web-desktop-mobile]: As verified on November 17, 2026, Anthropic says a cloud session can reach your local folders only if "the session was started on desktop or is a scheduled task", and that "when the desktop app is online, the built-in browser is also available in Cowork on web or mobile". On web and mobile, computer use works through the desktop app. Use Claude Cowork on web, desktop and mobile, Anthropic.
[^cowork-safely]: As verified on November 17, 2026, Anthropic says Cowork "requires your explicit permission before permanently deleting any files", and advises you to keep backups of important files. Use Claude Cowork safely, Anthropic.
[^anthropic-artifacts]: What are artifacts and how do I use them?, Anthropic.
[^destination-observed]: From one Claude desktop session on a paid plan with one connected folder, November 17, 2026: the order and the usual formats come from the instructions Claude was following in that session, and Claude editing .md and .csv files in the connected folder without copying them to the cloud desk was seen directly. Anthropic does not publish these details, and they can change. The [appendix](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#where-results-land) says what was seen.
[^openai-space]: As verified on November 11, 2026, OpenAI says you can create and edit content in Space "with ChatGPT Pro, Business, or Enterprise". Getting started with Space in ChatGPT, OpenAI.
[^openai-library]: As verified on November 17, 2026, OpenAI says ChatGPT can save uploaded and generated files, "including documents, spreadsheets, presentations, PDFs, and images", that you can download them from Library, that "if your account has access to Space, Space takes the place of Library", and that files uploaded in a temporary chat are not saved to Library while the chat stays temporary. Using Library to manage files in ChatGPT, OpenAI.
[^openai-local]: [ChatGPT 2.0](../tour/chatgpt.md) describes how a Work task can run steps on your connected computer, which must be online.





================================================================
PAGE: Docs
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/docs
================================================================

# Docs (/claude-and-chatgpt-2/build-something/docs)

---
type: Document
title: "Docs"
description: "How to build a document with Claude Docs: start one, edit it yourself or with Claude, ask Claude in a comment, share and export it, check it, and do the same job with pages in ChatGPT's Space."
status: stable
order: 0.3992
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "Docs" ]
last_verified: 2026-11-11
sources:
  - id: claude-docs
    title: "Get started with Claude Docs (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/16923645-get-started-with-claude-docs
  - id: anthropic-artifacts
    title: "What are artifacts and how do I use them? (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
  - id: openai-space
    title: "Getting started with Space in ChatGPT (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001549-getting-started-with-space-in-chatgpt
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A report sent around by email soon has many copies: "final", "final 2", "final final". Nobody knows which one is right. A shared document fixes this. There is one copy, and everyone works on it.

## What it is

**Claude Docs** is a document that you, your colleagues and Claude write together. Use it for a report, a plan or a letter. It is on every plan, including Free.[^claude-docs]

## Build one

In the Claude desktop app, ask for a doc in any chat. You can also pick the Docs tile in the Artifacts tab. Claude may ask you a few questions first. Then it writes a draft. It can use your files and your connected apps.[^claude-docs]

Here is an example from **Brightline**'s Friday **payment run**, which you met in [One job, start to finish](../new-way-of-working/one-job.md).

> Write a one-page doc for Dave, who approves this Friday's payment run. Decide each invoice by the rules in the two files I attached. List the invoices that need a person, and give the reason for each. Use only the two files.

To try it, download [invoices.csv](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/invoices.csv) and [payment_run_rules.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/payment_run_rules.txt), and attach both to your message.

## Change it

There are four ways. Pick the one that fits the change:

- **Type in it yourself.** Best for a small fix, like a wrong date.
- **Ask Claude in the chat.** Best for a big change. Claude tells you what it changed.
- **Select some words, then click Ask Claude.** A box opens. Type the change, and Claude changes only those words.[^anthropic-artifacts]
- **Write a comment that mentions @Claude.** Select some words and click **Comment**, the first button in the small toolbar that appears. The comment box already holds @Claude, and its **Send to Claude** tick starts ticked. Leave both as they are, and Claude answers, makes the change and says why.[^claude-docs]

The doc shows who made each change: a person or Claude.[^claude-docs]

## Share it and save a copy

To let others in, click **Share**. On the Free plan, you may not be able to share at all, or only by link. Check what your Share button shows before you promise anyone a link.[^claude-docs]

- A **Viewer** can read it.
- A **Commenter** can also comment on it.
- An **Editor** can also change it and export it.[^claude-docs]
- Only **you, the owner,** can rename or delete it. Deleting is forever. There is no trash.

Anyone who opens your doc needs a Claude account. To save a copy, click the arrow beside the doc's name at the top and choose **Export**. You can export it as a Word, PDF or Markdown file, or send it to Google Docs. Claude can also turn a doc into slides.[^claude-docs]

## Check it before you share it

- **Charts do not update by themselves.** Ask Claude to get the latest numbers first.[^claude-docs]
- **Check each fact** against what you gave Claude.
- **Read it as a stranger would.** Does it make sense without your chat?

## In ChatGPT: pages

ChatGPT has **pages**. A page is a document, like a Claude doc. Pages live in **Space**, which the [overview](overview.md) introduced. You make and change them in the ChatGPT desktop app, or on the web.[^openai-space]

1. **Make one.** Ask, for example: "Make a page from this chat with our goals, decisions and next steps."
2. **Change it.** Type in it yourself, or ask ChatGPT to change one part.
3. **Share it.** Click **Share**. Choose who can view it and who can edit it. Editors can work on it at the same time.

Space needs the Pro, Business or Enterprise plan. It is not on Free or Plus. On a phone, you can read pages but not change them.[^openai-space]

> [!WARNING]
> **What you copy onto a page, everyone can read.** Imagine ChatGPT copies a number from a private file onto a shared page. Now everyone who can read the page can read that number, even if they cannot open the file.[^openai-space] Claude docs work the same way. Check what was copied in before you share.

## Try it (any plan)

Download [q3_review_notes.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/q3_review_notes.txt): untidy notes from a managers' meeting at Brightline.

1. **Build it.** In a new chat, attach the file and type:

   > Turn these meeting notes into a one-page review for Brightline's managers. Cover the results, the three biggest problems, and the actions with their owners and dates. Use only the notes. If something is not in the notes, write "not in the notes".

2. **Change one part.** Select the problems, click **Ask Claude**, and ask for a table with three columns: problem, effect and owner.
3. **Change the whole doc.** Type in the chat: "Add a section at the end called Risks, with the two risks from the notes."
4. **Check it** against the answers below.

**The answers.**

- Sales are $4.82m against a budget of $4.65m. The m means million.
- Logistics cost $127,440 against a budget of $108,000.
- Your three problems are Claude's choice. The notes hold at least four: logistics over budget, the margin under its budget, supplier invoices paid late, and the odd IT figure.
- There are five actions. Four have a date: October 16, 23, 30 and 31. Ivan's has none, because the notes only say "before the scanner pilot".
- The two risks: a new chain of stores pays after 60 days, not 30, and the second carrier has no signed contract.

[^claude-docs]: As verified on November 11, 2026. Anthropic's pages differ on sharing. The Docs page says the Free plan can share a doc with anyone who has the link. The general sharing page says new artifacts cannot be shared on Free. Check what your own Share button offers. The Docs page also says "There's no comment-only access level yet", but in the Claude app on November 11, 2026, a doc's Share menu offered Editor, Commenter and Viewer. If yours has no Commenter, someone who must comment needs Editor. The page also says a "Send to Claude" checkbox comes before a comment's send button, and "It starts selected". In the app on November 17, 2026, the comment box also held @Claude already. Get started with Claude Docs, Anthropic.
[^anthropic-artifacts]: Anthropic's page calls this button "Edit with Claude". In the app on November 17, 2026, it was labeled **Ask Claude**, in the toolbar at the foot of the doc. What are artifacts and how do I use them?, Anthropic.
[^openai-space]: As verified on November 11, 2026, OpenAI says you can create and edit content in Space "with ChatGPT Pro, Business, or Enterprise", and that "Mobile does not support editing pages." Getting started with Space in ChatGPT, OpenAI.





================================================================
PAGE: Slides
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/slides
================================================================

# Slides (/claude-and-chatgpt-2/build-something/slides)

---
type: Document
title: "Slides"
description: "How to build a deck with Claude Slides: start from notes or a doc, edit slides directly or with Claude, present from Claude, share and export it, check it, and do the same job with ChatGPT Slides in Space."
status: stable
order: 0.39925
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "Slides" ]
last_verified: 2026-11-17
sources:
  - id: anthropic-artifacts
    title: "What are artifacts and how do I use them? (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
  - id: anthropic-share
    title: "Share artifacts (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/9547008-share-artifacts
  - id: anthropic-keyboard
    title: "Use artifacts with a keyboard or screen reader (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/17457950
  - id: claude-code-artifacts
    title: "Share session output as artifacts (Anthropic, verified 2026-11-11)"
    resource: https://code.claude.com/docs/en/artifacts
  - id: openai-slides
    title: "Creating and collaborating on slides in ChatGPT (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001605-creating-and-collaborating-on-slides-in-chatgpt
  - id: openai-space-sharing
    title: "Collaborate in Space (OpenAI, verified 2026-11-05)"
    resource: https://learn.chatgpt.com/docs/space/collaboration
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A good talk has a few clear slides. It does not show every fact you know. Each slide makes one point. The details stay in the report.

## What it is

**Claude Slides** makes a **deck**: a set of slides for a talk. It can start from your notes, a report or your chat. You can change the slides yourself, present them from Claude, and save a copy as a file. It is on every plan, including Free.[^anthropic-artifacts]

## Build one

In the Claude desktop app, ask for a deck in any chat, or pick the Slides tile in the Artifacts tab. Say what it is about, who will watch it, and how many slides you want. If you already have a doc, ask Claude to turn it into a deck. For Brightline, with the payment-run doc from the [Docs](docs.md) example:

> Turn the payment-run doc into a three-slide deck for Dave, who approves the run: the total, the invoices marked "ask", and what he must decide. One idea per slide.

## Change it and present it

Match the way to the size of the change:

- **Fix a slide yourself** for small things: change a word, move a box, correct a number.
- **Comment on one slide** for a change to that slide. Click the **Comment** button, click the slide or one box on it, and type what to change. Keep **Send to Claude** ticked, so the comment also goes to Claude as a request. If you only want to leave a note for your team, untick it.[^anthropic-keyboard]
- **Ask Claude in the chat** for big changes, such as "Make slide 2 a chart" or "Cut it to five slides".

![A comment box on a slide in the Claude app, as it looked on November 17, 2026. The box names the part it is about: Slide 2, Lead "$127,440". It holds @Claude and the words Show this against budget as a chart. Below, a box named Send to Claude is ticked, beside the send arrow.](img/slides-comment-send-to-claude.png)

When it is ready, **present it from Claude,** in full screen.[^anthropic-artifacts]

## Share it and save a copy

Click **Share** and pick a level for each person. They are the three levels on the [Docs](docs.md#share-it-and-save-a-copy) page, and a deck's Share menu names them "Can view", "Commenter" and "Can edit".[^anthropic-share] To save a copy, export it as a PowerPoint or PDF file, or open it in Google Slides.[^anthropic-artifacts]

## Check it before you present it

This picture uses Brightline's full rules from [One job, start to finish](../new-way-of-working/one-job.md). The exercise at the end of this section uses a simpler set.

![One idea per slide. Left, in the doc: a paragraph says every invoice due in the next seven days is marked pay, hold or ask, with the rule from version 3 of the payment policy; invoices from a new supplier, invoices large enough to need a manager, and invoices with changed bank details are marked ask; and the total matches the checking program's total. An arrow points right to the slide, titled "Some invoices need your decision", with three short points: each invoice is pay, hold or ask; ask means a new supplier, a large invoice or new bank details; the total matches the checking program. At the foot: check every point on the slide against the doc it came from.](img/one-idea-per-slide.png)

- **Check every number.** A slide shows a number big, without the working behind it. Check each one against where it came from. Do not round it: a rounded number can hide a mistake.
- **One idea per slide.** If a slide needs a paragraph, that paragraph belongs in the doc.
- **Practice once.** Click through it in full screen, as your audience will see it.

## In ChatGPT: Slides

ChatGPT also has **Slides**. Its decks live in **Space**, as pages do.[^openai-slides]

1. **Make one.** In the ChatGPT desktop app, open **Work** and ask ChatGPT to "create ChatGPT slides". Say the topic, the audience and the material to use.
2. **Change it.** Edit text, pictures and charts on the slide yourself, or ask ChatGPT. Teammates can work on it at the same time.
3. **Present or save it.** Present from ChatGPT. On the web, you can also export it to PowerPoint, PDF or Google Slides.

ChatGPT Slides is rolling out to accounts that have Space, so your account may not have it yet.[^openai-slides]

**On a Windows computer,** check what you get. On Windows 10, and on some Windows 11 computers, the desktop app makes a PowerPoint file instead of a shared deck. If that happens, make the deck in ChatGPT on the web.[^openai-slides]

> [!NOTE]
> **Ask for "slides", not "a PowerPoint".** If you ask ChatGPT for a PowerPoint file, you get a file, not a deck you can keep working on.[^openai-slides] Also, anyone who can open a space can open the decks in it.[^openai-space-sharing]

## Build it from a connected app

While Claude builds a deck, it can read a connected app, such as a Google Drive folder of invoices. Anthropic's pages do not say whether a deck reads the app again later. So treat the deck as a **snapshot** of what Claude read at that moment. If someone changes the files in Drive later, assume the deck still shows the old numbers.[^claude-code-artifacts] (The live artifacts in the overview's warning are different: they read an app each time they open.)

So put the time of the snapshot on the deck:

> Read this week's invoices in my Invoices folder on Google Drive, and make a three-slide deck for Dave. On the first slide, write the date and time you read the folder.

On the day you present, ask Claude to read the folder again and update the deck. Then check the numbers again. To try this, first connect Google Drive to Claude, in **Customize > Connectors**. In some accounts the sidebar says **Plugins** instead.

**In ChatGPT:** ChatGPT reads your apps through **plugins**, as [ChatGPT 2.0](../tour/chatgpt.md) shows. Keep the same habit: before you present, ask for a fresh read and check the numbers.

## Try it (any plan)

Use the chat that holds your review note from the [Docs](docs.md) page. If you have none, start a new chat and attach [q3_review_notes.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/q3_review_notes.txt).

1. **Build it.** Type the request below. If Claude asks a question first, answer it.

   > Turn this into a five-slide deck for Brightline's managers: the headline, the results against budget, the three biggest problems, the risks, and the actions with their owners and dates. One idea per slide.

2. **Comment on one slide.** Click **Comment**, click the sales number on the results slide, and type "Show sales against budget as a chart". Keep **Send to Claude** ticked, and send it.
3. **Change the whole deck.** Type in the chat: "Split the problems slide into three slides, one problem on each."
4. **Check it and present it.** Check every number against the notes. Then click **Present**, the play button at the top right, and click through the deck.

**The answers.** Sales are $4.82m against a budget of $4.65m, not "about $4.8m", and the chart shows the same two numbers. There are five actions, and Ivan's has no date. Each problem now has a slide of its own.

[^anthropic-artifacts]: As verified on November 11, 2026. In the presenter, F shows full screen and the arrow keys move between slides. What are artifacts and how do I use them?, Anthropic.
[^anthropic-share]: As verified on November 11, 2026. Anthropic's pages differ on sharing from the Free plan, as the [Docs](docs.md) page notes. Share artifacts, Anthropic.
[^anthropic-keyboard]: As verified on November 17, 2026. Anthropic says a "Send to Claude" checkbox "sets whether the comment also goes to Claude as a request". It describes this for decks and designs. In the app on November 17, 2026, the Comment button was in the toolbar at the foot of the deck, and Send to Claude started ticked. Use artifacts with a keyboard or screen reader, Anthropic.
[^claude-code-artifacts]: `/slides` needs Claude Code version 2.1.265 or later. Anthropic says Claude builds an artifact from what the session can reach, "including your codebase and data it pulls through your connected tools". It describes a page that pulls fresh data each time someone opens it as different from "a snapshot from the session that built it". That guide is about artifacts made in the Code tab. It does not describe Slides decks, so test it once with your own deck. Share session output as artifacts, Anthropic.
[^openai-slides]: As verified on November 11, 2026, OpenAI says Slides "is available on ChatGPT Pro, Business, and Enterprise plans with Space access", and that it is still rolling out. It says that on Windows devices without a required component, slide creation in the desktop app uses PowerPoint (.pptx) files "instead of collaborative Slides", that Windows 10 does not support the component, and that you can use cloud mode or ChatGPT on the web instead. It describes export to PowerPoint, PDF and Google Slides on the web. Creating and collaborating on slides in ChatGPT, OpenAI.
[^openai-space-sharing]: *(Reported.)* Removing one person's invitation to a deck does not stop them if they can still open its space. Collaborate in Space, OpenAI.





================================================================
PAGE: Sheets
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/sheets
================================================================

# Sheets (/claude-and-chatgpt-2/build-something/sheets)

---
type: Document
title: "Sheets"
description: "How to build a spreadsheet with Claude Sheets: start a tracker or budget, watch each change Claude makes, undo with version history, share and export it, know its beta limits, and do the same job with ChatGPT inside Excel and Google Sheets."
status: stable
order: 0.3993
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "Sheets" ]
last_verified: 2026-11-11
sources:
  - id: claude-sheets
    title: "Get started with Claude Sheets (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets
  - id: openai-space
    title: "Getting started with Space in ChatGPT (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001549-getting-started-with-space-in-chatgpt
  - id: openai-spreadsheets
    title: "ChatGPT for Excel and Google Sheets (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001063-chatgpt-for-excel-and-google-sheets
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A shopping list on paper is fine for one person. But when five people share a budget, they need one table that everyone can see. And the totals should add up by themselves. That table is a **spreadsheet**.

> [!NOTE]
> **Spreadsheet words**
>
> - **Cell:** one box in the table.
> - **Formula:** a rule in a cell that calculates something, such as a total.
> - **Tab:** one page inside a spreadsheet. A spreadsheet can have several tabs.
> - **Dropdown:** a cell where you pick from a short list, such as pay, hold or ask.

## What it is

**Claude Sheets** is a spreadsheet inside Claude. You, your team and Claude can all change the same cells. It is new and in beta, so it has only the basic features for now. You need a paid plan.[^claude-sheets]

## Build one

In the Claude desktop app, ask for a sheet in any chat, or pick the **Sheets** tile in the Artifacts tab. If you already have numbers, give them to Claude. You can paste them in, or bring in a file from Excel or Google Sheets.[^claude-sheets] This sample uses only pay and ask, like the exercise at the end of this section. For Brightline:

> Make a sheet from the invoices in the file I attached, one row per invoice. Show the supplier, invoice and amount, and add a dropdown for the decision (pay or ask). Add a total. Add a second tab with the total of the invoices marked pay.

To try it, download [invoices.csv](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/invoices.csv) and attach it to your message.

## Change it safely

Claude can add tabs, formulas (including formulas that work across tabs), dropdowns, checkboxes and charts. You can also type in any cell yourself, or select some cells and ask Claude about them.[^claude-sheets]

Two features keep your work safe:[^claude-sheets]

- **You can see each change.** When Claude changes a cell, the cell gets an outline, so you can see what changed.
- **You can go back.** **Version history** lists earlier versions, and you can restore one. But be careful: restoring an old version also removes every change made after it.

![Going back with version history. A timeline of four versions of the invoice sheet. Version 1, by you: 15 invoices, one row each (Brightline's full week, from One job, start to finish). Version 2, by Claude: adds totals and a dropdown. Version 3, by Claude: adds a second tab. Version 4, by you: fixes a supplier name. A red arrow goes from version 4 back to version 2, labeled restore version 2. Versions 1 and 2 are kept. Versions 3 and 4 are marked removed by the restore, including your own fix. At the foot: before you restore, note any good edits you want to keep.](img/going-back-with-version-history.png)

The figure uses Brightline's full week of 15 invoices, not the six in your practice file.

## Share it and save a copy

Click **Share** to work on it with others. To save a copy, export it as an Excel file (.xlsx) or a CSV file (a simple table file that most apps can open). On a phone, you can only read it.[^claude-sheets]

## What it cannot do yet

Claude Sheets is for simple sheets. It cannot yet make **pivot tables** (summary tables that group your rows), and it has no macros (small programs that do steps for you) or PDF export. It cannot read live data from your other apps.[^claude-sheets] For a big spreadsheet you already keep in Excel or Google Sheets, Anthropic suggests **Claude for Excel** or **Claude for Google Workspace** instead, which put Claude inside those apps.

## Check it before you share it

- **Click a total and read its formula.** Does it add up every row?
- **Add a new row.** Does the total change to include it? A formula that stops at the old last row is a common mistake.
- **Type a wrong amount on purpose,** such as 10 times too big. The total should go up by exactly as much as that cell went up. If the total does not change, the formula leaves that row out. Then put the right amount back.
- **Work out one row by hand,** with a calculator.
- **Compare with a number you trust.** At Brightline, the sheet's total must match the total from the team's **checking program**, a program that adds up the invoices to the cent. In the Try it below, use your own calculator total.

## In ChatGPT: inside Excel and Google Sheets

ChatGPT does this differently. It does not keep a spreadsheet inside ChatGPT. Instead, **ChatGPT for Excel and Google Sheets** opens ChatGPT in a side panel inside your own spreadsheet.[^openai-spreadsheets]

1. **Add it.** In Excel, go to **Home**, then **Add-ins**, and search for ChatGPT. In Google Sheets, install it from Google's add-on store.
2. **Use it.** Ask it to build, change or explain your spreadsheet.
3. **Ask your company first.** At work, your company's IT team (the people who look after computers) may need to turn it on.

It is on every ChatGPT plan, including Free.[^openai-spreadsheets]

OpenAI has said ChatGPT will get its own Sheets too. When this page was checked, it was still "coming soon".[^openai-space]

## Build it from a file on your computer

In the desktop app, Claude can read a folder on your computer once you allow it, as [Claude 2.0: conversations and artifacts](../tour/claude-conversations.md) shows. This needs a paid plan, as [Set up the apps](../new-way-of-working/set-up-the-apps.md) says. So you can build a sheet from a file you already have. To try it, put [invoices.csv](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/invoices.csv) in a folder called Invoices, and allow Claude to use that folder:

> Read invoices.csv in my Invoices folder. Make a sheet from it, one row per invoice, with a total.

**Treat the sheet as a copy,** like the deck on the [Slides](slides.md) page. Anthropic does not say whether a sheet watches a file on your computer, so assume it does not.[^claude-sheets] If the file changes, ask Claude to update the sheet from it, then check the total again.

![A sheet holds a copy of your file, in three steps. Step 1, Claude builds the sheet: the file invoices.csv says one invoice is $100.00, and the sheet in Claude shows a total of all invoices of $600.00. The sheet matches the file. Step 2, the file changes: the file now says $110.00, but nothing passes to the sheet, which still shows the old total, $600.00. Step 3, you ask Claude to update it: the file says $110.00 and the sheet now shows $610.00. The total goes up by exactly $10.00. At the foot: after every update, check the total again.](img/a-sheet-holds-a-copy.png)

**In ChatGPT:** ChatGPT for Excel and Google Sheets works inside your own spreadsheet file. So there you change the file itself, not a copy.

## Try it

Download [budget_actual_q3.csv](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/budget_actual_q3.csv). It shows what eight Brightline departments planned to spend (the **budget**) and what they spent (the **actual**) in July, August and September.

1. **Open it as a sheet.** In the Artifacts tab, pick **Sheets**. In the blank sheet, click **+** at the bottom left, choose **Import CSV**, and pick the file.[^claude-sheets]

   ![The foot of a sheet in the Claude app, as it looked on November 17, 2026. The pointer is on the + button at the bottom left, beside the tab names Budget vs Actual Q3 and Q3 Summary. A small menu is open above it with two choices: Import CSV and Blank sheet. A sheet that is still empty also offers Import from Excel and Import from Google Sheets.](img/sheets-import-menu.png)

2. **Fix the typing mistake.** One amount is ten times too big. Find it, and type the right amount in its cell.
3. **Ask for a summary.** Type in the chat:

   > Add a tab called Q3 Summary. For each department, show the budget for the three months together, the actual for the three months together, and the difference in dollars and as a percent. Add a row for the total of all eight departments. Use formulas that read the imported tab.

4. **Check it.** Click the total and read its formula. Then work out the Logistics row with a calculator.

**The answers.** The mistake is IT's actual for August: 123,600 should be 12,360. After your fix:

| | Budget | Actual | Difference |
| --- | ---: | ---: | --- |
| Logistics | 108,000 | 127,440 | 19,440 over (18.0%) |
| All eight departments | 666,000 | 684,150 | 18,150 over (2.7%) |

**On the Free plan,** attach the file in a chat and ask for the same summary as a table in a doc. Its numbers are Claude's own arithmetic, not formulas, so check both rows with a calculator.

[^claude-sheets]: As verified on November 11, 2026. A sheet holds up to 100,000 cells. Some company plans need an owner to turn Sheets on first. Anthropic names Claude for Excel and Claude for Google Workspace as the tools for files you already have. Get started with Claude Sheets, Anthropic. The **+** menu at the foot of a sheet, with Import from Excel, Import from Google Sheets, Import CSV and Blank sheet, is as the app showed it on November 16 and 17, 2026.
[^openai-space]: As verified on November 11, 2026, OpenAI says "Sheets are coming soon." Getting started with Space in ChatGPT, OpenAI.
[^openai-spreadsheets]: As verified on November 11, 2026, OpenAI says the tool "is available globally to Business, Enterprise, Edu, and K-12 users, and to ChatGPT Free, Go, Pro, and Plus users". It also says Codex, in the ChatGPT desktop app, can work on a workbook you have open in Microsoft Excel through the same add-in. ChatGPT for Excel and Google Sheets, OpenAI.





================================================================
PAGE: Design
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/design
================================================================

# Design (/claude-and-chatgpt-2/build-something/design)

---
type: Document
title: "Design"
description: "How to build visual work with Claude Design: mockups, prototypes, one-pagers and landing pages on a canvas of artboards, edited by chat, comment or hand, in your brand, then exported or handed to other tools, and how ChatGPT Sites does a similar job."
status: stable
order: 0.39935
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "Design" ]
last_verified: 2026-11-17
sources:
  - id: claude-design
    title: "Get started with Claude Design (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/14604416-get-started-with-claude-design
  - id: anthropic-keyboard
    title: "Use artifacts with a keyboard or screen reader (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/17457950
  - id: claude-interactive
    title: "Use interactive connectors in Claude (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/13454812-use-interactive-connectors-in-claude
  - id: claude-mcp-apps
    title: "Your favorite work tools are now interactive connectors inside Claude (Anthropic, January 26, 2026)"
    resource: https://claude.com/blog/interactive-tools-in-claude
  - id: claude-skills
    title: "How to create custom skills (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
  - id: claude-skill-conversation
    title: "How to create a skill with Claude through conversation (Anthropic, verified 2026-11-11)"
    resource: https://academy.claude.com/tutorials/how-to-create-a-skill-with-claude-through-conversation
  - id: openai-skills
    title: "Skills in ChatGPT (OpenAI Help Center, updated October 2026, verified 2026-11-20)"
    resource: https://help.openai.com/en/articles/20001066-skills-in-chatgpt
  - id: openai-sites
    title: "Creating and using ChatGPT Sites (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** You judge a poster by looking at it, not by reading about it. Design work is like that. You need to see it, point at what is wrong, and move things around.

## What it is

**Claude Design** makes things people look at: posters, one-page handouts, **mockups** (pictures of how a screen or web page will look) and clickable **prototypes** (models you click through to test an idea). It is on every plan, including Free.[^claude-design]

A design has three parts:[^claude-design]

- The **canvas** is the whole work area.
- An **artboard** is one screen, page or poster on the canvas. A canvas can hold several.
- **Layers** are the parts on an artboard, such as a title, a picture or a box.

## Build one

In the Claude desktop app, ask for a design in any chat, or pick the Design tile in the Artifacts tab. Help Claude with two things:[^claude-design]

- **Your brand.** If your company has saved its colors and fonts (styles of letters) in Claude, Claude uses them by itself. This saved style is called a **design system**.
- **Examples.** Add screenshots, pictures or old slides that show what you like.

For Brightline:

> Design a printable one-page guide for Brightline's suppliers: how to send an invoice, what it must include, and when they will be paid. Make two versions: one plain, one with a simple diagram.

## Change it

There are three ways. Match the way to the size of the change:[^claude-design]

- **Chat** for big changes, such as a new layout.
- **A comment** for one part. Click the comment button, a speech bubble in the toolbar at the foot of the canvas. Then click the part and say what to change. Keep **Send to Claude** ticked when you send it, so Claude acts on it.[^anthropic-keyboard]
- **Do it yourself** for quick fixes. Drag, resize and line things up.

![A design: canvas, artboards and layers. Left, a canvas holds two artboards of the supplier guide, one plain and one with a diagram. Each artboard holds layers: a text layer for the title and a text layer for the steps. The plain guide also has a shape layer, a box. The other has an image layer, the diagram. Right, three ways to edit: chat for big changes such as a new layout, a comment for one part, and doing it yourself for quick fixes such as dragging and resizing. At the foot: an artboard is one screen, page or poster, and layers are the parts on it.](img/canvas-artboards-and-layers.png)

## Share it and save a copy

Click **Share** and choose whether each person can view it, comment on it or change it. To save a copy, export it as a PDF or PowerPoint file, among others. You can also send it to other design apps.[^claude-design]

Three things to know, because Design is still growing:[^claude-design]

- **It does not keep old versions yet.** Before a big change, save a copy as a PDF, so you can see how it looked. You cannot load the PDF back into Claude Design, so to go back you must redo the changes.
- **Two people editing at once may not work well.** Take turns.
- **A comment sometimes does not show** on the canvas. You can still find it in the list of comments. If Claude seems to miss it, check that **Send to Claude** was ticked, then type the request in the chat.

## Check it before you share it

- **Look at it at its real size.** Text that looks fine on screen may be too small on paper.
- **Read every word.** In a picture, it is easy to miss a wrong date or price.
- **Check the colors and fonts.** Are they really your company's?

## Or work in Canva

**Canva** is a design website with ready-made templates. If your team already keeps its templates and brand there, you can work in Canva without leaving Claude. Canva is an **interactive connector**: a connected app that opens as a live window inside your chat. You click and change things in the window, and you can keep typing to Claude at the same time. Anthropic says interactive connectors are for all users, so you do not need a paid Claude plan. You do need a Canva account.[^claude-interactive]

1. **Connect it.** In the Claude desktop app, open **Customize > Connectors** (or **Plugins**, as on the [Slides](slides.md#build-it-from-a-connected-app) page). Search for **Canva** and pick the connector made by Canva. Click **Connect** and sign in to Canva. Canva then lists what Claude will be able to do in your account, such as create designs and change or delete your uploads. Read the list before you allow it.
2. **Ask.** In a chat, ask for something Canva makes, such as a poster. A Canva box appears in the chat with the design. Click the expand button on the box, and Canva's editor opens beside the chat.
3. **Change it two ways.** Click a part in the Canva editor and change it yourself, or ask Claude in the chat.
4. **Read every word.** When this was run on November 17, 2026, the poster came back with two lines that nobody had asked for.

![Canva's editor open beside a chat in the Claude app, as it looked on November 17, 2026. On the left, the chat: a request for a poster about a handheld scanner pilot, and Claude's reply that the poster is ready in Canva. On the right, a panel titled Canva, with Canva's own tools (Templates, Elements, Text, Brand, Uploads) and the poster. One block of small text on the poster is selected, and a bar above it offers the font, the size and bold.](img/design-canva-editor-in-claude.png)

Which one should you use?

- **Claude Design** when you want Claude's canvas, your company's design system in Claude, and Claude's exports.
- **Canva** when your templates are already in Canva, or the finished work must stay in Canva for your team.

You can also start in Claude Design and send the design to Canva later.[^claude-design] Later in the book, [Chapter 20](../../building-ai-workers/mcp-apps/overview.md) shows how an interactive connector is built.[^claude-mcp-apps]

To stop Claude using your Canva account, open the connector's page again, click the three dots beside **Connected**, and choose **Disconnect**.

## In ChatGPT: Sites

OpenAI's help pages do not mention a design canvas like this one. Its closest tool is **Sites**, but it makes something different:[^openai-sites]

- **A Claude design shows how something should look.** You use it to look, discuss and decide. Even a clickable prototype, or a design exported as a web page, is a model. It does not save what people type or connect to your company's systems.
- **A ChatGPT Site is a working web page.** People use it: they click, fill in forms and see live information.

So use a design to agree how something should look. Use a site when people need to use it.

1. **Make one.** In the ChatGPT desktop app, choose **ChatGPT**, then **Work**. Describe the web page you want. Use the word "website". ChatGPT shows you a private preview.
2. **Change it.** Ask for changes. Check the new preview each time.
3. **Publish it carefully.** When you publish (the button says **Deploy**), people can see the change right away. So save a version first, check it, and only then publish. Remove anything private before you share.

Sites is on ChatGPT's Plus, Pro, Business and Enterprise plans. It is not in the older desktop app, now called ChatGPT Classic.[^openai-sites]

## Save your method as a skill

A design system saves how your work **looks**. A **skill** saves how you **do** a job: the steps and rules for Claude to follow.

Take Brightline's supplier guides. The colors and fonts come from the design system. The rules are a skill, for example:

> Every supplier guide gives the payment day, says how to send an invoice and lists what an invoice must include. It never shows a bank account number.

To make the skill, tell Claude in a chat that you want a skill for supplier guides, answer its questions, save it and turn it on in Settings.[^claude-skill-conversation] Skills are on every plan, when **Create and edit files** is turned on in Settings, under Capabilities.[^claude-skills]

Still read the first design made with the skill: look for the payment day, and make sure there is no bank account number.

**In ChatGPT:** skills work in a similar way. ChatGPT uses an installed skill by itself when the skill fits the task. Typing "@" names a plugin, not a skill.[^openai-skills]

## Try it (any plan)

Download [q3_review_notes.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/q3_review_notes.txt) and [brand_note.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brand_note.txt), which gives Brightline's colors and fonts.

1. **Build it.** In the Artifacts tab, pick **Design**. Attach both files and type:

   > Design a one-page update for Brightline's staff about the third quarter. It will be printed and pinned up in the warehouse. Show three results, two changes that are coming (the scanner pilot and the hiring pause), and a thank-you to the warehouse team. Use the colors and fonts in the brand note. Leave out every dollar figure. Make two versions: one mostly text, one with icons.

2. **Comment on it.** Click the comment button at the foot of the canvas, click the results on the text version, and write "Turn these into three icons with one short line each". Keep **Send to Claude** ticked, and send it.
3. **Save a copy, then ask for a new layout.** Design does not keep old versions. So click the arrow beside the design's name, choose **Export**, and save a PDF. Then type in the chat: "Show me a different layout with one large headline."
4. **Check it** against the answers below.

**The answers.** The headings are deep teal, with one amber highlight and an off-white background, as the brand note says. There are no dollar figures. The scanner pilot starts on November 1 and runs for six weeks. The hiring pause covers admin roles only.

[^claude-design]: As verified on November 17, 2026. Export formats are .zip, PDF, PowerPoint, Google Slides and web page (HTML), and Claude can send a design to tools such as Canva or Miro. The old standalone site, claude.ai/design, closes on December 14, 2026. Get started with Claude Design, Anthropic.
[^anthropic-keyboard]: As verified on November 17, 2026. Anthropic says a "Send to Claude" checkbox "sets whether the comment also goes to Claude as a request", for decks and designs. In the app on November 17, 2026, it started ticked. Use artifacts with a keyboard or screen reader, Anthropic. Anthropic's Design page also says comments sometimes do not show on the canvas, but you can see them in the comments view. Get started with Claude Design, Anthropic.
[^claude-interactive]: As verified on November 17, 2026. Anthropic says interactive connectors are available to all users, in Claude, Claude Desktop and the phone apps. It lists Canva with others, such as Asana, Box, Figma and Slack. They carry an "Interactive" badge in the Connectors Directory. In one account on November 17, 2026, the Canva connector showed no such badge, and a search for Canva returned two entries with that name. Team and Enterprise owners can turn off the interactive part of a connector. Use interactive connectors in Claude, Anthropic.
[^claude-mcp-apps]: Anthropic says it brought interactive connectors to Claude "with MCP Apps", an extension to MCP that other AI products can use too. Your favorite work tools are now interactive connectors inside Claude, Anthropic.
[^openai-sites]: As verified on November 11, 2026, OpenAI says Sites "is available to ChatGPT Plus and Pro accounts, as well as Business and Enterprise workspaces", that deploying a change updates the live Site, so you save a version and deploy it after you review it, and that "Sites is not available in the ChatGPT Classic app." Building or editing a Site counts toward your Codex usage. Creating and using ChatGPT Sites, OpenAI.
[^claude-skill-conversation]: As verified on November 11, 2026. Anthropic's tutorial says to describe the skill in a new chat, answer Claude's questions, save the skill and turn it on under Settings, Capabilities, Skills. Claude reads each skill's name and description to decide when to use it. How to create a skill with Claude through conversation, Anthropic.
[^claude-skills]: As verified on November 11, 2026. Anthropic says skills "are available for users on Free, Pro, Max, Ultra, Team, and Enterprise plans" and that this "requires code execution to be enabled". In the updated Settings layout, the code execution switch is called Create and edit files. How to create custom skills, Anthropic.
[^openai-skills]: OpenAI: "After a skill is created and installed, ChatGPT can automatically use one or more skills when they are helpful." As verified on November 20, 2026. Skills in ChatGPT, OpenAI Help Center.





================================================================
PAGE: Data
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/data
================================================================

# Data (/claude-and-chatgpt-2/build-something/data)

---
type: Document
title: "Data"
description: "How to build with Claude Data: connect a data source, ask a question in plain words, get a dashboard whose every chart shows its query and refresh time, choose carefully how to share it, and do the same job with the Data plugin in ChatGPT Work."
status: stable
order: 0.3994
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "Data" ]
last_verified: 2026-11-17
sources:
  - id: claude-data
    title: "Get started with Claude Data (Anthropic, verified 2026-11-17)"
    resource: https://support.claude.com/en/articles/17454700-get-started-with-claude-data
  - id: claude-bigquery
    title: "Google Cloud BigQuery connector (Claude connectors directory, verified 2026-11-17)"
    resource: https://claude.com/connectors/bigquery
  - id: google-sandbox
    title: "Try BigQuery using the sandbox (Google Cloud, verified 2026-11-17)"
    resource: https://docs.cloud.google.com/bigquery/docs/sandbox
  - id: anthropic-share
    title: "Share artifacts (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/9547008-share-artifacts
  - id: openai-data
    title: "Using the Data plugin in ChatGPT Work and Codex (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001518-using-the-data-plugin-in-chatgpt-work-and-codex
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A car's dashboard shows a few numbers you need right now, such as your speed. A business dashboard does the same. It shows a few important numbers, and it shows the latest ones each time you open it.

> [!NOTE]
> **Data words**
>
> - **Dashboard:** a page of charts and numbers about a business.
> - **Data warehouse:** the big store where a company keeps its records, such as sales and payments.
> - **Query:** an exact question sent to the warehouse. It says what to count, and for which dates.

## What it is

**Claude Data** turns your questions about company data into dashboards and short reports. It used to be called Claude Dashboards. You need a paid plan. The numbers come from data connected to Claude, usually your company's, or from a file you import.[^claude-data] To practice without company data, use the Try it at the end of this page.

## Build one

1. **Connect your data.** This is usually your company's data warehouse, such as Snowflake. Your company's IT team may need to help.
2. **Ask a question in plain words.** In the Claude desktop app, ask in any chat, or pick the **Data** tile in the Artifacts tab.[^claude-data]

No company data yet? Pick the **Data** tile and choose **Import a file**. Claude Data takes three common kinds of data file: CSV, Excel and JSON, a text format that programs use to pass data.[^claude-data]

![The Data tile's first question in the Claude app, as it looked on November 17, 2026: Where do your numbers come from? Two choices are below it. Use a connector: numbers stay up to date. Import a file: CSV, Excel, or JSON.](img/data-where-numbers-come-from.png)

For example, if a company kept its paid bills in a warehouse:

> Build a dashboard of payments to suppliers over the last six months: the total paid each week, the ten biggest suppliers, and how many bills were paid late.

## How to trust a number

Claude writes a query for each chart. **Each chart shows its query, and when its data was last updated.** If the query counts the wrong thing, ask Claude to change it.[^claude-data] To see the queries, click a number, or open **Sources**, the button at the top right of the dashboard.

![A Data dashboard in the Claude app with its Sources panel open, as it looked on November 17, 2026. The pointer is on the Sources button at the top right. Each number on the dashboard is underlined with dots, which means you can click it. The Sources panel lists four items: Q3 company totals, Q3 totals by department, Q3 budget vs actual (uploaded CSV), and Largest single-month gap. Below them: Refresh data, On each visit.](img/data-sources-panel.png)

You do not need to read the query yourself. Ask Claude: "Explain this query in plain words." Then check three things:

1. **What is counted?**
2. **Which dates?**
3. **What is left out?**

For example, "paid late" means nothing until you know what "late" means in the query.

A chart can look right and still be wrong. So before you use a number, **reconcile** it: check it against a number you already trust. For example, a chart says Brightline paid $12,906.40 in one week:

1. **Find the source.** Ask Claude which records the number came from.
2. **Work it out another way.** Add up those records yourself, or compare with the payment report your team already uses.
3. **Explain any difference.** If the two numbers differ, find out why before you use either one.

Your company's data team can also mark some queries as approved. These are called **certified queries**, and they are in beta. A chart that uses one shows a small badge. If anyone changes a certified query, it loses its certification and the badge.[^claude-data]

## Share it: whose data do people see?

Only you can see a new dashboard. Before you click **Share**, choose one of two ways.[^claude-data],[^anthropic-share] With **normal sharing**, each person sees only the data they are allowed to see. With **live sharing**, the people you share with see *your* results for this dashboard's charts, even data they could not see themselves:

![Two ways to share a Data dashboard. Left, normal sharing, the default: each viewer's own connection loads the data, a viewer without access sees an error in that part, and the risk is little, because people see only what they could see anyway. Right, live sharing, in beta: your connection loads the data, a viewer without access sees your results, and the risk is that others see your data, though only in this dashboard's charts. At the foot: live sharing lends your access, so check every chart before you turn it on.](img/two-ways-to-share-a-dashboard.png)

Live sharing is limited: people see only the answers to this dashboard's own queries, and only people who can edit the dashboard can change those. Even so, Anthropic says: check what the dashboard shows before you share it this way.[^claude-data]

## In ChatGPT: the Data plugin

ChatGPT has a similar tool, the **Data plugin**.[^openai-data]

1. **Set it up.** Open the plugin directory, find **Data** and install it. Then connect the data you need. At work, your company decides whether you can do this yourself, or whether IT does it for you.[^openai-data]
2. **Ask.** In the ChatGPT desktop app, open **Work** and type `@Data` and then your question. For example: "@Data Compare sales this quarter with last quarter and explain the biggest changes."
3. **Make a dashboard.** Ask it to turn the answer into a dashboard. You can change it, share it and update it.[^openai-data]

OpenAI's help page does not list which plans include the Data plugin. On a paid Plus account, it was in the plugin directory when this page was checked.[^openai-data]

## Does it stay up to date?

Yes, by itself. Claude updates a dashboard's data when someone opens it and the data is due for an update. It does not update on a schedule.[^claude-data] So you do not need a scheduled task to keep a dashboard fresh. A scheduled task is for work that must happen at a set time, even when nobody opens anything. You met them in [Work that runs while you sleep](../behind-the-screen/work-that-runs-while-you-sleep.md).

## Try it

Download [budget_actual_q3.csv](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/budget_actual_q3.csv), the budget-against-actual file that the [Sheets](sheets.md#try-it) page uses.

1. **Import the file.** In the Artifacts tab, pick **Data**. Choose **Import a file**, and pick the file.
2. **Ask for a dashboard.** Type the request below.

   > Build a dashboard from this file. Show the budget and the actual for each department, month by month, and which departments are over budget for the three months together.

3. **Question the headline.** Which department is furthest over budget? Look at its three months. Does one look wrong?
4. **Correct it.** Type: "IT's actual for August is a typing mistake. It should be 12,360. Correct it and update the dashboard."

**The answers.** The first dashboard looks finished, and it is wrong. It says 4 of 8 departments are over budget, and that the company spent 795,390. One cell causes this: IT's actual for August is 123,600 in the file, with one zero too many. Claude may point out the odd figure in the chat while the dashboard still shows the wrong totals. After the correction, 3 of 8 departments are over budget (Logistics, Warehouse and Sales), and the company spent 684,150, which is 18,150 over its budget, or 2.7%.

![The same Data dashboard twice, as it looked in the Claude app on November 17, 2026. Above, before the correction: 4 of 8 departments ended the quarter over budget (IT, Logistics, Warehouse, Sales), Q3 budget 666,000, Q3 actual 795,390, variance +129,390, +19.4%. Below, after IT's August figure was corrected: 3 of 8 departments over budget (Logistics, Warehouse, Sales), Q3 budget 666,000, Q3 actual 684,150, variance +18,150, +2.7%. Both look equally finished. Only the lower one is right.](img/data-dashboard-before-and-after.png)

**On the Free plan,** attach the file in a chat, ask for a chart of the same numbers, and do steps 3 and 4 there.

**With your company's data connected,** ask Claude Data a question you already know the answer to, such as last month's total sales. Does it match?

## Going further: a dashboard on practice data (optional, paid plan)

Nothing later in this section needs this part. Skip it if setting up a Google account is more than you want today.

### What you practice, and what you need

The Try it uses a file. A company's numbers usually sit in a data warehouse, and Claude reads them through a connector. This task lets you practice that. Google gives everyone free practice data in **BigQuery**, its data warehouse. One set, `thelook_ecommerce`, is a made-up online clothes shop, with orders, products, customers and website visits. It is not a real company, so it is safe to practice on. You need a paid Claude plan and a Google account. You do not need a credit card: without one, Google runs your project in its free **sandbox**.[^google-sandbox]

> [!NOTE]
> **Words for this task**
>
> - **Sandbox:** Google's name for its free, limited space to practice in, where mistakes cost nothing. It is not Claude's borrowed desk, which is also called a sandbox.
> - **Google Cloud project:** a named space in Google Cloud that holds your work there. It is not a Claude project.
> - **Project ID:** the name Google gives that project. You type it so Claude knows which one to use.
> - **API:** a door that lets one program use another. Here, it lets Claude use BigQuery.

> [!WARNING]
> **Use a Google account that holds no work data.** When you connect, Google gives the connector BigQuery access for your whole Google account, not only one project. So use an account whose BigQuery holds nothing private, and make a new, empty project for this task.
>
> **If you have ever given Google Cloud a payment card, check after step 1.** Google may attach your new project to that billing account. Then the project is not in the sandbox. Open [console.cloud.google.com/billing/projects](https://console.cloud.google.com/billing/projects). If your project's row names a billing account, click the three dots at the end of that row and choose **Disable billing**. It changes only that project.[^google-sandbox]

### Steps 1 to 3: set up Google's free practice space

1. **Make a Google Cloud project.** Open [console.cloud.google.com/projectcreate](https://console.cloud.google.com/projectcreate) and sign in with your Google account. Google may ask you to accept its terms first. Type a name for the project, for example `claude-practice`. Under the name, Google shows the **project ID** it has given the project, such as `claude-practice-514912`. Copy it. You need it in step 5. Leave the other boxes as they are, and click **Create**.
2. **Turn on the BigQuery API.** Open [console.cloud.google.com/apis/library/bigquery.googleapis.com](https://console.cloud.google.com/apis/library/bigquery.googleapis.com). Check that your new project is named in the bar at the top. If another project is named there, click the name and pick yours. Then click **Enable**. If the button says **Manage**, it is already on.
3. **Check you are in the sandbox.** Open [console.cloud.google.com/bigquery](https://console.cloud.google.com/bigquery). Close any tour boxes. If Google asks you to set up billing or a free trial, close that message too. Without billing, your project runs in the free sandbox, and Google shows a **Sandbox** label at the top of the page.[^google-sandbox] Your project is in the list on the left.

   ![The top of the BigQuery page in Google Cloud, as it looked on November 17, 2026: a label that says Sandbox, then the words Set up billing to upgrade to the full BigQuery experience.](img/bigquery-sandbox-label.png)

### Steps 4 to 8: build the dashboard and check a number

4. **Connect BigQuery to Claude.** In the Claude desktop app, open **Customize > Connectors** (or **Plugins**). Search for **Google Cloud BigQuery**, made by Google, and click **Connect**. Choose the same Google account. Google asks you to allow "Claude for BigQuery" to view and manage your data in Google BigQuery. Click **Continue**.[^claude-bigquery]
5. **Ask for a dashboard.** In a new chat, type this, with your own project ID:

   > Use my BigQuery project [your project ID] to query bigquery-public-data.thelook_ecommerce. Build a Data dashboard with four charts: revenue by month, the top product categories, orders by status, and customers by country.

   Claude may ask before it uses a BigQuery tool. Read what the tool does, then allow it. When the dashboard opens, it asks to use the connector too, with one tool that only reads. Click **Continue**.
6. **Read one query.** Open **Sources**, click the query for the revenue chart, and open **Query**. Ask Claude to explain it in plain words. Answer the three questions from How to trust a number: what is counted, which dates, and what is left out. Then one more: does "revenue" include orders that were canceled or returned?

   ![The query behind a chart, as the Claude app showed it on November 17, 2026. Above, the dashboard's Revenue by month chart, with the caption: Sum of sale price on order items, excluding cancelled and returned. The latest month is partial. Below, the query itself, written in a language called SQL: select the month and the sum of sale_price from the order_items table of bigquery-public-data.thelook_ecommerce, where status is not Cancelled or Returned, grouped and ordered by month.](img/data-query-behind-a-chart.png)

7. **Reconcile one number.** Pick one full month's revenue. Ask Claude to work it out a second way, with a new query written from scratch, and not to change the dashboard. Do the two numbers match? If not, find out why before you trust either one.
8. **Tidy up when you finish.** The dashboard needs the connector to load its numbers, so do this only when you are done with it. In Claude, open the connector's page again, click the three dots beside **Connected**, and choose **Disconnect**.

### What you should see

Four charts, each with its own query under Sources. When this task was run on November 17, 2026, the revenue chart said under its title what it counts: the sale price of order items, leaving out canceled and returned ones. The dashboard's headline quoted November 2026, and the chart's caption said the latest month is partial: a number to question before you repeat it. For October 2026, the second query gave the same revenue as the dashboard, $387,757.70. Claude also showed what the two left-out groups would have added: about $125,000. Your numbers will differ, because Google updates the practice data.

Steps 1 to 7 were run on November 17, 2026. Google changes its screens often, so a label may differ a little from these steps.

[^claude-data]: As verified on November 17, 2026. Claude Data is on the Pro, Max, Ultra, Team and Enterprise plans, and connects to warehouses such as Snowflake, BigQuery and Databricks, or to apps such as Salesforce. A query is written in a language called SQL. On Enterprise plans, Data turns on by default on November 20, 2026, unless an owner has already chosen a setting. Anthropic says Claude refreshes a dashboard's data "when someone opens it and the data is due for a refresh", and that "It doesn't refresh on a schedule". Anthropic's page names only connected sources. In the app on November 17, 2026, the Data tile also offered **Import a file**, for a CSV, Excel or JSON file, and a dashboard built from a file listed its queries under Sources. Get started with Claude Data, Anthropic.
[^claude-bigquery]: As verified on November 17, 2026. Claude's connectors directory lists Google Cloud BigQuery as "Made by Google". Its tools list datasets and tables, and run SQL queries. Anthropic does not control what a connector's tools do, so read each one before you allow it. In one account on November 17, 2026, the sidebar item was named Plugins, and its search found the connector. When it was connected that day, Google's screen said the connector would be able to "View and manage your data in Google BigQuery", and the dashboard asked to use one tool, "Execute sql readonly". Google Cloud BigQuery, Claude.
[^google-sandbox]: As verified on November 17, 2026. Google says the sandbox lets you use BigQuery "without providing a credit card or creating a billing account for your project", with a free limit of 1 TiB of processed query data each month. When the sandbox is on, "A BigQuery sandbox notice is now displayed on the BigQuery page". Google also says "If you already created a billing account, you can still use BigQuery at no cost in the free usage tier." On November 17, 2026, a new project in an account with a billing account was attached to that account and showed no sandbox notice. After **Disable billing** was chosen for that project, the page showed a Sandbox label. Try BigQuery using the sandbox, Google Cloud.
[^anthropic-share]: Share artifacts, Anthropic.
[^openai-data]: As verified on November 11, 2026, in OpenAI's help page and in the plugin directory of a ChatGPT Plus account. A workspace admin sets the installation policy, and the plugin offers to install other plugins it needs if the workspace allows them. The plugin also works in Codex, ChatGPT's tool for coding. Using the Data plugin in ChatGPT Work and Codex, OpenAI.





================================================================
PAGE: Whiteboard
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/whiteboard
================================================================

# Whiteboard (/claude-and-chatgpt-2/build-something/whiteboard)

---
type: Document
title: "Whiteboard"
description: "How to think through ideas on a Claude Whiteboard: talk, type or sketch, let Claude group and order your ideas, review its suggestions, work on the board with your team, then turn it into a doc or deck, and what ChatGPT offers instead."
status: stable
order: 0.39945
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "Whiteboard" ]
last_verified: 2026-11-11
sources:
  - id: claude-whiteboards
    title: "Get started with Claude Whiteboards (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards
  - id: claude-docs
    title: "Get started with Claude Docs (Anthropic, verified 2026-11-11)"
    resource: https://support.claude.com/en/articles/16923645-get-started-with-claude-docs
  - id: claude-projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-11)"
    resource: https://code.claude.com/docs/en/claude-projects
  - id: openai-site-tools
    title: "Using site tools in the ChatGPT desktop app (OpenAI, verified 2026-11-11)"
    resource: https://help.openai.com/en/articles/20001423-using-site-tools-in-the-chatgpt-desktop-app
  - id: openai-community
    title: "Feature Request: A Shared Visual Workspace / Whiteboard Inside ChatGPT (OpenAI Developer Community, verified 2026-11-11)"
    resource: https://community.openai.com/t/feature-request-a-shared-visual-workspace-whiteboard-inside-chatgpt/1394344
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** When a team plans something new, someone picks up a marker. Ideas go on the board in any order. Then the team moves them, groups them and draws arrows between them, until a plan appears. The board is for thinking. It is not the final answer.

## What it is

**Claude Whiteboards** is a shared board where you, your team and Claude think through ideas. You talk, type or draw. Claude puts your ideas in order and groups them. Use a board before you know the final answer, for example when you are choosing between options. You need a paid plan, and it is still in beta.[^claude-whiteboards]

## Build one

In the Claude desktop app, ask for a whiteboard in any chat, or pick the **Whiteboard** tile in the Artifacts tab. Then add your ideas in the easiest way for you:[^claude-whiteboards]

- **Talk.** Press the microphone button and speak. Many languages work.
- **Type or draw** on the board.
- **Add pictures.**

For Brightline:

> Brightline wants to change how its Friday payment run works. Here are my rough notes. Put the steps on a board in order, group the risks, and show which steps depend on which.

## Work on it with Claude

Claude groups ideas that belong together and puts steps in order. It draws arrows between steps that depend on each other. You can ask it to:[^claude-whiteboards]

- group the ideas a different way,
- turn the board into a timeline,
- say what is missing.

When you ask what is missing, Claude adds new ideas to the board. If it answers in the chat instead, ask it to add them to the board. **Check each one.** On the board, Claude's ideas look just like your team's ideas. Decide for each: keep it, change it or remove it.

## Work on it with your team

Everyone on the board can change it at the same time. Click **Share** to invite people.[^claude-whiteboards]

## When the thinking is done

![From board to finished work. Three cards joined by arrows. Whiteboard, step 1, think it through: talk, type or sketch, Claude groups and orders, you check each suggestion. Docs, step 2, write it down: turn the board into a one-page plan, edit it, check every fact. Slides, step 3, show it: turn the doc into a four-slide deck, present it, then export. At the foot: when the plan is clear, ask Claude to turn the board into a doc or a deck.](img/from-board-to-finished-work.png)

When the plan is clear, ask Claude to turn the board into a doc or a deck. Then continue on the [Docs](docs.md) and [Slides](slides.md) pages.[^claude-whiteboards],[^claude-docs] You can also save a picture of the board: click **Share**, then **Export**.[^claude-whiteboards]

If the plan has several separate jobs, a project can run them side by side, as [Projects: one coordinator, many desks](../behind-the-screen/projects-one-team-lead-many-desks.md) showed. Ask Claude to turn the board into a doc that lists the jobs and what "done" means for each. Check the list, then paste it into the project and ask for one thread per job. Every thread gets the project's instructions.[^claude-projects]

**One limit:** Claude uses only what is on the board. It does not look in your other apps. So put on the board every fact it needs.[^claude-whiteboards]

## In ChatGPT: no built-in board yet

- **No whiteboard in ChatGPT, when this page was checked.** On November 11, 2026, OpenAI's help pages did not mention one. When a user asked, OpenAI's support account suggested site tools instead.[^openai-community]
- **Instead, use a whiteboard website.** Open it in the ChatGPT desktop app's own web browser. On some websites, ChatGPT can work on the page for you. OpenAI calls this **site tools**. ChatGPT asks your permission first.[^openai-site-tools]
- **Site tools are not ChatGPT Sites.** Sites, from the [Design](design.md) page, makes web pages. Site tools let ChatGPT work on other companies' websites.

## Try it

Download [q3_review_notes.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/q3_review_notes.txt): untidy notes from a managers' meeting at Brightline. Open it and copy all of its text.

1. **Build it.** In the Artifacts tab, pick **Whiteboard**. On the blank board, click **Show chat**. Type the line below, paste the notes under it, and send:

   > Put these meeting notes on a whiteboard. Group them into Results, Problems, Risks and Actions. Show each action with its owner and its date.

2. **Ask what is missing.** Click **Ask Claude** and type: "Add what is missing from the risks to the board." Then remove at least one of Claude's ideas.
3. **Ask for a timeline.** Type: "Turn the actions into a timeline from October 12, 2026, to the next review on January 15, 2027, with the owner on each step."
4. **Check it** against the answers below.

**The answers.** The notes hold two risks: the chain of stores that pays after 60 days, and the carrier with no signed contract. Every other risk on the board is Claude's idea. There are five actions, owned by Priya, Dave, Omar, Nina and Ivan. Four have a date: October 16, 23, 30 and 31. Ivan's has none, because the notes only say "before the scanner pilot".

**On the Free plan,** paste the notes into a chat, and ask for the same four groups and what is missing from the risks.

[^claude-whiteboards]: As verified on November 11, 2026. Whiteboards is on the Pro, Max, Ultra, Team and Enterprise plans, on the web, desktop and phone. You can invite people outside your company by email, and send a board to Lucid, Miro or Zoho Vani. Pictures export as PNG files. You cannot import a board from a file. In the app on November 17, 2026, a question typed in the chat was answered in the chat, and Claude added its ideas to the board when asked to. Get started with Claude Whiteboards, Anthropic.
[^claude-docs]: Claude can also turn a doc into a Slides deck. Get started with Claude Docs, Anthropic.
[^openai-community]: *(Reported.)* When a user asked for a whiteboard in ChatGPT, OpenAI's support account suggested site tools instead, on September 13, 2026. Feature Request: A Shared Visual Workspace / Whiteboard Inside ChatGPT, OpenAI Developer Community.
[^openai-site-tools]: As verified on November 11, 2026, OpenAI says site tools "are available when your account has access and the website provides site tools", and that "Each website decides which tools to provide." It lists no plans. Using site tools in the ChatGPT desktop app, OpenAI.
[^claude-projects]: As verified on November 11, 2026. Anthropic says a project "starts a thread for each task", that "every new thread starts with the project's instructions", and that the Library tab holds "the files you added and the files threads produced". Let Claude coordinate ongoing work with Projects, Anthropic.





================================================================
PAGE: One job, three deliverables
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/one-job-three-deliverables
================================================================

# One job, three deliverables (/claude-and-chatgpt-2/build-something/one-job-three-deliverables)

---
type: Document
title: "One job, three deliverables"
description: "The section's final exercise: turn one week of Brightline's invoices into a sheet, a one-page doc and a three-slide summary that agree with each other, find the invoices a person must decide, share and export it safely, and show which record supports every claim."
status: stable
order: 0.3995
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "One job" ]
last_verified: 2026-11-11
sources:
  - id: claude-projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-21)"
    resource: https://code.claude.com/docs/en/claude-projects
  - id: claude-routines
    title: "Automate work with scheduled tasks (Anthropic, verified 2026-11-17)"
    resource: https://code.claude.com/docs/en/routines
  - id: claude-code-artifacts
    title: "Share session output as artifacts (Anthropic, verified 2026-11-11)"
    resource: https://code.claude.com/docs/en/artifacts
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A manager rarely wants just one thing. They want the numbers, a short note that explains them, and a few slides for the meeting. If the three say different things, nobody trusts any of them.

This exercise puts the section together. You build three pieces of finished work from the same records, and you make them agree. It works on a free plan. Here is the whole exercise in one picture:

![One job, three deliverables. On the left, the records: 6 invoices, 2 notes, 6 rules and the date. An arrow leads to three boxes. Step 1, the sheet: one row per invoice, the decision and the rule used, the total of all six, and the total marked pay. Step 2, the doc for Dave: both totals, and each ask invoice and why; in step 5 you export it as a PDF, a fixed copy. Step 3, the slides, made from the doc: the total of all six, the ask invoices, and what a person decides. Below, three bands. Same in all three: the total of all six, and the invoices marked ask. Same in the sheet and the doc: the total marked pay. On the slides: every number matches the doc. Beside them: every claim points back to the records, and you check the totals. At the foot: Claude only suggests. A person approves and pays.](img/one-job-three-deliverables.png)

## The records

It is Friday, September 18, 2026. Brightline must decide which invoices to pay this week. Here are six of its invoices. Below the table are two notes and the rules. The same records are in two files, [invoices.csv](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/invoices.csv) and [payment_run_rules.txt](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/payment_run_rules.txt). Click each link to download the file: you will attach both to a new Claude chat.

| Supplier | Invoice | Amount |
| --- | --- | ---: |
| Midwest Packaging | 4519 | $2,184.60 |
| Buckeye Office Supply | BO-23561 | $312.45 |
| County Freight | 5208 | $6,420.00 |
| Maple Paper | MPL-1187 | $1,058.75 |
| Midwest Packaging | 4526 | $3,977.10 |
| Buckeye Office Supply | BO-23577 | $486.20 |

The two notes:

> **Note 1.** Dave, the controller, must approve every invoice over $5,000.00 himself. (The controller is the manager in charge of Brightline's money, who approves payments.)
>
> **Note 2.** On Monday, September 14, an email arrived that says it is from Maple Paper. It asks Brightline to pay Maple Paper into a new bank account from now on.

## The rules

These are Brightline's rules for this exercise. Give them to Claude word for word.

1. Mark each invoice **pay** or **ask**. "Ask" means a person must decide. "Pay" is only a suggestion: it means no rule here stops the invoice. It does not mean approved, and it does not mean paid.
2. Mark an invoice **ask** if it is over $5,000.00, because Dave must approve it. Look at each invoice on its own.
3. Mark an invoice **ask** if an email asks to change its supplier's bank details. Thieves often send fake bank details. Never change bank details because of an email. A person calls the supplier on a phone number already on file.
4. If neither rule 2 nor rule 3 applies, mark the invoice **pay**.
5. Use only the invoice list, these two notes, these rules and the date in my message. If something is not in them, say "not in the records". Do not guess.
6. Only suggest. Nothing is paid or approved by Claude.

These rules are a simpler version of Brightline's real payment rules from [One job, start to finish](../new-way-of-working/one-job.md): no **hold**, and no rule for new suppliers.

**Start like this.** Open a new chat in the Claude desktop app. Type the line below, attach the two files, and send:

> I am preparing Brightline's payment run for Friday, September 18, 2026. Here are the invoices, two notes and the rules. Follow the rules exactly. First, tell me the decision for each invoice and the rule you used. Do not make anything yet.

Read Claude's answer. If a decision looks wrong, say which rule it broke. Then go on to step 1.

## Build the three deliverables

**Step 1. The sheet.** Ask for a sheet with one row per invoice: supplier, invoice, amount, decision and the rule used. Add two totals: the total of all six invoices, and the total of the invoices marked **pay**.

*On a free plan,* ask instead for a separate doc called "Invoice sheet" that holds only this table and the two totals. Treat it as your sheet in the checks below. Its totals are Claude's own arithmetic, not formulas, so check 2 below is a must.

**Step 2. The doc for Dave.** Ask for a one-page doc for Dave that gives the total of all six invoices and the total marked **pay**, and explains each **ask** invoice, using only the records. Then read it. Fix anything it says that the records do not.

**Step 3. The slides.** Ask Claude to turn the doc for Dave (not the Invoice sheet) into three slides: the total of all six invoices, the invoices marked **ask**, and what a person must decide or check.

**Step 4. Plan the sharing.** Dave is a character in this book, so do not share anything now.

- Open **Share** on the doc, the sheet and the slides, and check that only you have access. If your plan shows no Share option, write that down: nobody but you can open it.
- Write down the access you *would* give: Dave, as a **Commenter**, and nobody else. (If your Share menu has no Commenter, write Editor, which can also change it.)

## Check before you call it done

Answer each question. Write your answers down.

1. **Do the three agree?** Compare the sheet, the doc for Dave and the slides, number by number.
2. **Are the totals right?** Add up the six amounts yourself, with a calculator. Then add up the four **pay** amounts.
3. **Where does each claim come from?** In the doc, underline any sentence that states a fact, a number or a decision and has no source. Sentences that only speak to Dave, such as "Please review", need no source.
4. **What must not happen automatically?** Name two actions that only a person may take.
5. **Is it safe to share?** Read the doc as Dave would, without your chat.

Then give the work one of three verdicts. **Ready to use** means every check passes. **Requires revision** means Claude can fix it after a named change. **Requires human correction** means only a person can close the gap. Later in the book, lesson [6.2](../../managing-ai-workers/the-review-contract/good-and-plausible.md), Run the four checks, teaches all three.

**Step 5. Export a fixed copy.** When every check above passes, pretend Dave has approved the doc for Dave, and export it as a PDF, the fixed copy of the version he reviewed. If you fix the doc later, export a new PDF.

## You are done when

- The sheet, the doc for Dave and the slides show the same total of all six invoices and the same **ask** invoices.
- The sheet and the doc for Dave show the same pay total.
- Every number on the slides matches the doc for Dave.
- Every claim in the doc points to a row of the table, one of the two notes, a numbered rule or your opening message.
- You have checked who can open the doc, the sheet and the slides (only you), and written down the access you would give Dave.
- The doc holds nothing private or chat-only.
- Nothing claims that a payment was made or approved.
- The PDF shows the same two totals as the sheet: all six invoices and the pay total.

## Going further: use the whole platform (optional)

Do this part after you finish the checks above. It adds three parts you learned in earlier sections, one at a time. Do any of them, in any order. Each one says what it needs.

**A. Put the rules in a project (a plan with projects).** In the exercise, you attached the rules file to your chat. Every new chat would need it again. A project saves you that work. Every new thread in a project starts with the project's instructions, as [Claude 2.0: conversations and artifacts](../tour/claude-conversations.md) shows.[^claude-projects] [The two apps side by side](../new-way-of-working/the-two-apps.md) says which plans have projects.

1. In the Code tab of the desktop app, or at claude.ai/code, click **Projects** in the sidebar, then **New project**. Call it "Brightline payment run".
2. In the project's **⋯** menu, choose **Settings**. Under **Memory**, open **Project instructions**. Open payment_run_rules.txt, copy all of its text, paste it there, and click **Save changes**.
3. In the project conversation, type the opening line from **Start like this**. Use the **+** beside the message box to add only invoices.csv.

Does Claude give the same six decisions as before? Instructions guide Claude, but they are not a lock, so check each one.

**B. Build from a folder on your computer (paid plan, the desktop app).** Make a new folder called Brightline, and allow Claude to use it in the desktop app. Giving Claude a folder needs a paid plan, so on a free plan, skip B. The [Sheets](sheets.md) page explains why this matters.

1. Put invoices.csv in the folder. Then open a desktop-app chat that can use the folder.
2. Ask Claude to make a new sheet from invoices.csv, with the total of all six and the pay total.
3. Ask Claude to change one amount in the file, and only in the file: Midwest Packaging 4519 becomes $2,184.70.
4. Look at the new sheet. Did its totals change?
5. Ask Claude to update the sheet from the file. By how much should each total go up? Check it.
6. Ask Claude to put $2,184.60 back, in the file and in the sheet.

**C. Plan a scheduled task (any plan).** Do not turn anything on. Anyone can write the plan, but running a task needs a paid plan: Pro, Max, Ultra, Team or Enterprise.[^claude-routines] Write the instruction for a task that prepares the payment run every Friday at 9 a.m. Follow the three rules from [Work that runs while you sleep](../behind-the-screen/work-that-runs-while-you-sleep.md): write it so a stranger could follow it, keep the result somewhere lasting, and decide which actions need your yes.

One thing is new here. Each run usually starts a new session, and a new session makes a new artifact. To update the same sheet each week, the task needs that sheet's link. Anthropic says: when a task's job is to keep a page current, give it one you already published.[^claude-routines],[^claude-code-artifacts]

Your instruction must:

- say where the invoices are,
- update the sheet you already made (or your Invoice sheet doc), by its link, not make a new one. Anthropic's advice is about artifacts made in the Code tab, the part of the Claude app for longer work. So if you ever turn the task on, run it once by hand and check that it updated that sheet,
- follow the six rules, and only suggest.

Then answer two questions. Where must the invoices be, so that a task on the borrowed desk in the cloud can read them? And which connected apps would you give the task?

## Check your answers

Read this only after you finish.

- **The total of all six invoices is $14,439.10.** The total marked **pay** is $6,960.35.
- **Two invoices are ask:**
  - County Freight 5208, for $6,420.00, because it is over $5,000.00.
  - Maple Paper MPL-1187, because of the bank-change email.
- **The other four are pay,** by rule 4. Midwest Packaging has two invoices, but each one is under $5,000.00, so rule 2 does not apply.
- **Actions only a person may take, for check 4.** Any two of these: Dave approves 5208; someone calls Maple Paper on the number already on file; someone changes bank details, and only after that call; someone approves the payment run; someone sends a payment. (And nobody ever uses the bank account in the email.)
- **Sources, for check 3.** Here is how to point each claim to its source:
  - "The total is $14,439.10" comes from all six rows, added up (check 2).
  - "Dave approves 5208" comes from Note 1.
  - "A person calls Maple Paper on the number on file" comes from rule 3. The records do not say who makes that call, so do not write that Dave does.
  - Any due date has no source, because the records give none.
- **Safe to share, for check 5.** Nothing here is private from Dave. The risks are phrases that only make sense with your chat, such as "as above" or "the list you gave me", and access for anyone other than Dave.
- **Common mistakes to look for:**
  - The doc gives a due date or a reason that is not in the records.
  - The slides round the total, or show the **pay** total where the total of all six was asked for.
  - The doc calls the Maple Paper email fake. The records cannot prove that. Only a phone call to Maple Paper can.

### Going further answers

- **Part A.** The decisions should be the same as above. If they differ, Claude may not have read the instructions. Check that you saved them, and that you typed in the project conversation.
- **Part B.** In step 4 the totals did not change: the sheet holds a copy, not the file. In step 5 the total of all six goes up by exactly $0.10, from $14,439.10 to $14,439.20, and the pay total goes up by $0.10 too, to $6,960.45, because 4519 is a **pay** invoice. After step 6, both totals are back to $14,439.10 and $6,960.35.
- **Part C.** A good instruction names the place of the invoices and the link of the sheet, and says "update this sheet, do not make a new one". It repeats the six rules, or says where they are. It says: "Only suggest. Never pay, approve or change bank details."
  - **Where the invoices must be:** somewhere the cloud can reach, such as a Google Drive folder, not only on your laptop. A cloud task reaches your folder only through the open desktop app, so the computer must be on and the app open when it runs.
  - **Which apps:** only the ones the task needs to read the invoices and update the sheet. Never an app that can send payments. A scheduled task often runs without asking you, and what it does through your apps appears as you.

Next come the cases. Look back at this page when a case asks you to build, check and share finished work.

[^claude-projects]: As verified on November 21, 2026. Anthropic says "every new thread starts with the project's instructions". You write them in Project settings, under Memory, then Project instructions. Project settings opens from **Settings** in the project header's **⋯** menu. Let Claude coordinate ongoing work with Projects, Anthropic.
[^claude-routines]: As verified on November 11, 2026, with the plan list checked again on November 17, 2026. Anthropic says scheduled tasks "are available on Pro, Max, Ultra, Team, and Enterprise plans", that each run opens as a new session, and: "When a scheduled task's job is to keep a page current, give it an artifact you already published." Automate work with scheduled tasks, Anthropic.
[^claude-code-artifacts]: As verified on November 11, 2026. Anthropic says that to update an artifact from a different session, you give Claude its link: "Without either, a new session creates a new artifact instead of updating one." Share session output as artifacts, Anthropic.





================================================================
PAGE: Check yourself
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/build-something/check-yourself
================================================================

# Check yourself (/claude-and-chatgpt-2/build-something/check-yourself)

---
type: Document
title: "Check yourself"
description: "Recall and practice for Build Something: the flashcards, a final quiz round from all nine pages, and a readiness check before the cases."
status: stable
order: 0.3998
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-17T13:37:19Z
chapter: "F00F"
part: Front
expert_status: required
concepts: [ "Artifacts", "Where work is saved", "Docs", "Slides", "Sheets", "Design", "Data", "Whiteboard", "One job" ]
chapter_quiz: true
last_verified: 2026-11-11
generated:
  at: 2026-11-17T13:37:19Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Check what you remember from these pages. Answer each flashcard in your head, then turn it over and choose Got it or Missed it. Cards you do not know yet come back sooner. The quiz mixes the questions from these pages and asks 10 at a time.

## Are you ready for the cases?

**The pass mark.** You are ready when you have done [One job, three deliverables](one-job-three-deliverables.md) without looking at the answers, and every line of its **You are done when** list is true. If a line is not true, fix it and check again before you start the cases.

The cases ask you to do four things. The exercise practices each one, and these questions show what to practice again:

1. **Choose the right tool.** For a job, can you say whether you need a doc, slides, a sheet, a design, a data dashboard or a whiteboard? Can you say when you need a file or a website instead, and say in your request where the result should go? In the exercise: the sheet, the doc and the slides each did a different job.
2. **Check what the AI made.** Can you check a total yourself? Can you point each claim to its source, and find a claim that has none? In the exercise: checks 1 to 3.
3. **Control what is shared and what is done.** Before you share, can you say who will see what? Can you name the steps that only a person may take, such as approving a payment? In the exercise: step 4 and checks 4 and 5.
4. **Combine the parts.** Can you say when to add a project, a folder on your computer or a scheduled task to your work? Can you say why a sheet built from a file does not change when the file changes? In the exercise: the optional **Going further** part. It is not part of the pass mark.





================================================================
PAGE: The Architecture
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/overview
================================================================

# The Architecture (/claude-and-chatgpt-2/architecture/overview)

---
type: Document
title: "The Architecture"
description: "The technical edition of Claude and ChatGPT 2.0. It shows what was seen inside a real Claude session, what each vendor documents, why both chose the same design, and what a business must add. Optional reading."
status: stable
order: 0.4
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-12T22:28:59Z
chapter: "F00A"
part: Front
expert_status: required
objectives: []
word_budget: null
prerequisites: []
build_step: null
artifact: null
field_guides: []
delta_entries: []
concepts: [ "The architecture", "Request flow", "Why the same design", "Sandbox and state", "Cloud environments", "Scheduled tasks", "Projects", "Where to run work", "Security boundaries", "Worked example", "ChatGPT and Codex", "AI Worker platforms", "Business worker", "What comes next" ]
last_verified: 2026-11-09
review_by: 2026-12-09
sources:
  - id: author-inspection
    title: "Panaversity's inspections of two Claude chats and one Claude Code cloud session, November 8, 9 and 23, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: chatgpt-inspection
    title: "ChatGPT's inspection of its own Python and terminal environment, November 9, 2026, as reported to Panaversity"
    resource: "Reported to Panaversity by ChatGPT, November 9, 2026"
  - id: claude-and-chatgpt-2-tour
    title: "Tour of the Apps, for every product feature and its source"
    resource: "../tour/overview.md"
  - id: security-guide
    title: "Unified Claude Security Best Practices, v1.3.6 (Anthropic, November 7, 2026; verified 2026-11-16)"
    resource: "https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices"
  - id: cowork-safely
    title: "Use Claude Cowork safely (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/13364135-use-cowork-safely
generated:
  at: 2026-12-12T22:28:59Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

*How the new apps work behind the screen, with the evidence*

## Where this section fits

This is the fifth section of Claude and ChatGPT 2.0: the technical edition. It is optional. Read it for the evidence and the engineering, or come back when you build AI Workers for a business.

The whole section makes one point. The AI works on a borrowed computer that gets cleared. So anything that matters, such as the record and the "yes" to a payment, must live outside that computer, in systems you control. [Behind the Screen](../behind-the-screen/overview.md) taught this in plain words. This section adds the evidence: what was observed in a real Claude session, what each vendor documents, why both chose the same design, and what a business must add. It does not repeat the Tour's feature lists.

> [!NOTE]
> For builders: the rest of this page is detail you can skip on a first reading. Come back to it for the evidence labels and the word list.

## How to read the evidence labels

Each claim in this section carries a label in square brackets. The label says how we know it.

- **Observed:** seen directly in the Claude sessions examined: command output, running programs, the environment and behavior.
- **Reported by ChatGPT:** results that ChatGPT reported from commands it ran in its own tools, at our request. Nobody else has reviewed the raw output.
- **Tool-documented:** stated in the descriptions of the tools available inside the session, but not seen in action.
- **Vendor-documented:** stated in Anthropic's or OpenAI's public documentation, with the source in a footnote.
- **Inferred:** our conclusion from the observations and documents. The vendor does not state it.
- **Unknown:** not visible from inside a session, and not documented.

Products change often, and features differ by plan. Each fact carries the date it was checked, in its footnote. If your app looks different, trust the vendor's help page. The architecture still holds.

## What the architecture is

A **session** is one running conversation or task. In the desktop app or on the web, a Claude session runs in the cloud by default. Some run on your own computer instead, depending on the product and the plan. [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#where-sessions-run) lists which.

In a cloud session, a request passes through four parts, in this order. This section calls them its **four layers**.

1. **The UI:** the app or web page you type into.
2. **The backend:** Anthropic's servers behind the app.
3. **The harness:** the organizer of [Behind the Screen](../behind-the-screen/overview.md), the program that calls the model, runs its tools and keeps the notes.
4. **The model:** it runs on Anthropic's **inference servers**, the computers that run the model.

Later in the book, [Chapter 4](../../ai-worker-paradigm/the-architecture-in-one-picture/five-layers.md) draws a fuller picture of a whole AI Worker. You do not need it to read this section.

## What was seen, and what is documented

The firsthand observations come from three cloud Claude sessions that the Panaversity team inspected in November 2026: a chat on November 8 and 9, then a new chat and a Claude Code session on November 23. The [appendix](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md) gives the method.[^author-inspection] ChatGPT also reported an inspection of its own code environment. It did not show ChatGPT's harness or inference.[^chatgpt-inspection] The rest of the OpenAI side rests on OpenAI's documentation.

Each cloud session gets a small virtual machine (VM) of its own, a complete computer simulated in software, which is removed when the session ends.[^cowork-safely],[^security-guide] **[Observed]** In the Claude Code session, the harness was Claude Code, and it ran inside the VM. In the chat, the VM only ran the tools.[^author-inspection] **[Inferred]** The chat's harness ran on Anthropic's servers. In both, the model does not run inside the VM. Each page gives its own evidence.

## How this section is organized

The first half shows how the runtime works, with Claude as the observed example. The second half, from [Are Claude and ChatGPT now AI Worker platforms?](are-claude-and-chatgpt-now-ai-worker-platforms.md), shows what a business must add. Three appendices hold the detail: the [reproduction steps](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md), the [business-layer details](../../appendices/claude-and-chatgpt-2/appendix-business-layer-details.md) and the [runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md).

## Words used in this section

The model, the harness and the sandbox are the consultant, the organizer and the borrowed desk of [Behind the Screen](../behind-the-screen/overview.md). Here they get their technical meaning, with the words that are new. Later pages use these words without explaining them again.

- **Model:** the stateless inference service that reads a context and returns text or a tool call. A *tool call* is the model's request to use a tool, such as running a command. *Stateless* means it keeps nothing from one call to the next. *Inference* means running the model to produce an answer. *Context* is everything the model reads in one call.
- **Harness:** the agent loop around the model. It builds the context, runs tools and tracks progress. Claude Code and Codex are harnesses. It can run inside the sandbox, as in a Claude Code cloud session, or apart from it, as in a Claude chat.
- **Sandbox:** the isolated place where tool calls run, the borrowed desk. It can be a cloud VM or a container. It can also be a limited space on your own computer.
- **Container:** an isolated space, lighter than a VM. It shares the operating system of the computer it runs on.
- **Cloud session:** a chat or task whose work runs on Anthropic's computers, not on yours.
- **Snapshot:** a saved copy of a VM's disk at one moment. A new VM can start from it.
- **Runtime:** the harness, sold with the sandbox it works in. For Claude, four products are runtimes: the Claude app; Claude Tag, which is Claude in your team's Slack; Managed Agents, where Anthropic runs the harness for a program your company writes; and the Agent SDK, a kit for running the harness on your own computers. For OpenAI, the runtimes are ChatGPT Work and Codex.
- **Worker identity:** the account or app identity a worker acts under. It is separate from the people who sponsor or approve the worker.
- **Business layer:** what an organization adds around the runtime: identity, durable records, enforced authority and audit.

[^author-inspection]: The observations come from two Claude chats and one Claude Code cloud session in November 2026, and may not hold for every plan, account or app. The commands and their limits are in the appendix.
[^chatgpt-inspection]: At our request, ChatGPT ran commands in its own Python and terminal tools, in a separate ChatGPT conversation, and reported the results. The raw output was not independently reviewed.
[^security-guide]: As verified on November 16, 2026. Unified Claude Security Best Practices, version 1.3.6, November 7, 2026, Anthropic. The guide is written for Claude Enterprise administrators.
[^cowork-safely]: As verified on November 20, 2026, Anthropic says "Each session gets its own environment, which is removed when the session ends." Use Claude Cowork safely, Anthropic.





================================================================
PAGE: How a request flows
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/how-a-request-flows
================================================================

# How a request flows (/claude-and-chatgpt-2/architecture/how-a-request-flows)

---
type: Document
title: "How a request flows"
description: "The path of one request in a cloud Claude session, from the app to the model, and the evidence that in a chat the organizer program runs on Anthropic's servers, while a virtual machine only runs the tools."
status: stable
order: 0.41
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-12T22:28:57Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Request flow" ]
last_verified: 2026-11-20
sources:
  - id: chat-inspection
    title: "Panaversity's inspection of a claude.ai chat: two turns on November 23, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: code-inspection
    title: "Panaversity's inspection of a Claude Code cloud session: two turns on November 23, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: mcp-serve
    title: "Use Claude Code as an MCP server (Claude Code Docs, verified 2026-12-13)"
    resource: https://code.claude.com/docs/en/mcp#use-claude-code-as-an-mcp-server
  - id: code-tab
    title: "Desktop application (Claude Code Docs, no page date, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/desktop?facet1=pdf
  - id: author-inspection
    title: "Panaversity's inspection of a cloud Claude session: a Python test run on November 8, 2026, and a process and environment inspection on November 9, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: security-guide
    title: "Unified Claude Security Best Practices, v1.3.6 (Anthropic Trust Center, dated 2026-11-07, verified 2026-12-13)"
    resource: "https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices"
generated:
  at: 2026-12-12T22:28:57Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

> [!NOTE]
> This page is for builders. On a first reading, read the first section, *The path of one request*, and move on.

### The path of one request

The point of this page: your message goes from the app to Anthropic's servers. There, the organizer program (the harness) passes it to the model, and runs whatever the model asks for on a borrowed computer.

The backend signs you in, sends your message to the right place and keeps your chat history. At each step, the harness gives the model its context. Where the harness runs depends on the product. In a Claude chat, it runs on Anthropic's servers. The VM holds only a **tool server**, a program that runs the commands it is sent and returns the results. In a Claude Code cloud session, it runs inside the VM, beside the tools.

![How one request flows, in two lanes. The subtitle says a Claude chat and a Claude Code cloud session put the loop in different places. Top lane, a Claude chat started on claude.ai or in the app: the browser or app, the backend that saves the chat, and the harness, which runs the loop and keeps the conversation, sit left to right. The backend and the harness are inside a dashed box labeled Anthropic's servers. The harness talks to the stateless model, and sends each tool call down to the session cloud VM, where Claude Code runs only as a tool server. A note says the loop and the conversation are on Anthropic's servers, the VM runs tools only, and a new VM can take over each turn. Bottom lane, a Claude Code cloud session started at claude.ai/code or in the Code tab set to Cloud: the browser or app and the backend sit on Anthropic's servers, and the harness, Claude Code, which runs the loop and keeps a transcript, sits inside the session cloud VM, above the tools for the shell, files and Python. The harness talks to the stateless model. A note says the loop, the transcript and the tools are all in the VM, and the same VM serves each turn. Both lanes are marked as seen on November 23, 2026.](img/how-one-request-flows.png)

**[Vendor-documented]** The **agent** is the harness and the model working together. In cloud sessions, the agent runs in Anthropic's cloud, and so does the code it runs.[^security-guide] **[Observed]** In the chat we examined on November 23, Claude Code was in the VM only as that tool server.[^chat-inspection] The VM's settings name Anthropic's **endpoint**, the web address that receives requests for the model.

**[Inferred]** The backend sits between the UI and the harness. The harness calls the model at each step. The harness runs the tool calls it gets back. Then it calls the model again, until the model gives a final reply. The **agent loop** is this repeating cycle of calls.

### Evidence: in a chat, the VM runs the tools, not the loop

**[Observed]** On November 9, 2026, we looked at the programs running in one chat's VM and at its settings. On November 23, we looked again in a new chat, with two more checks: the full command that started Claude Code, and the same look one turn later.[^chat-inspection] These are two chats. They show the setup exists, not that every plan or app uses it. The [appendix](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md) gives the commands.[^author-inspection]

Six findings matter here, in plain words:

- **Claude Code ran in the VM as a tool server.** Its full command was `claude mcp serve`. In this mode, Anthropic says, Claude Code only offers its tools to the program that connects to it.[^mcp-serve]
- **The VM held no copy of the conversation.** We searched its files for a made-up word from our message, and it was not there.
- **A new VM took over between two turns.** The second turn came 44 seconds after the first, on a VM that had been running for 4 seconds. The chat went on as before.
- **The VM was a Firecracker microVM, a small VM that starts very quickly.** PID 1, the first program the VM started, was Firecracker's start-up program. Anthropic now documents this too.[^security-guide]
- **The VM's settings name `api.anthropic.com`.** This shows where requests are set up to go. It does not show which computers answer them, so it does not prove where the model runs.
- **On November 9, the VM had been running for only about 19 minutes.** The same chat had also been used the day before.[^author-inspection] So a short uptime suggests a new VM since then. But Anthropic can save an idle VM and start it again later, and a VM started again may not count the time it was stopped.[^security-guide] So the uptime is not proof. The idle rules are in [The sandbox and its state](the-sandbox-and-its-state.md#when-the-vm-is-paused-restored-or-replaced).

**[Inferred]** So the chat's loop and its conversation were outside the VM, on Anthropic's servers. **[Vendor-documented]** Anthropic's security guide says the same about the new experience that joins chat and tasks. Its service keeps the conversation, "runs Claude's loop and calls the models", and uses a VM only when a task needs one.[^security-guide]

**[Observed]** On November 23, we also ran the same checks in a Claude Code cloud session, and the answer was different. Claude Code ran the whole loop inside the VM. It started every command itself and kept a transcript of the conversation on the VM's disk, and the same VM served both turns.[^code-inspection]

Every row of evidence, with its raw values and the terms behind it, is in the appendix: [the November 9 look](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#the-november-9-evidence-row-by-row), [the November 23 chat](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#the-november-23-run-the-tools-in-the-vm-the-loop-outside) and [the Claude Code session](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#the-same-checks-in-a-claude-code-cloud-session).

### Chat or a task?

**Agentic** work means the AI takes many steps on its own, such as running tools, instead of writing one reply. A task in a conversation is agentic work, and Anthropic's pages still call it **Cowork**.[^code-tab] It can run on your computer or in Anthropic's cloud.[^security-guide]

**[Observed]** The session was started from a claude.ai chat (`SESSION_ORIGIN=claude_ai_chat`). But the Claude Code in its VM reports that it was started as `remote_cowork`. **[Inferred]** This chat ran on the part of Claude that runs longer tasks in the cloud. Anthropic's documents call that part Cowork in the cloud. That is why Anthropic's description of Cowork in the cloud applies here. **[Unknown]** One point is open. For a cloud task linked to your computer, the security guide says "the agent itself keeps running in Anthropic's sandbox".[^security-guide] We have not tested where the loop runs for a task started in Cowork.

**[Vendor-documented]** Anthropic's security guide now describes this. The guide calls the single conversation, where chat and tasks are one, Unified Claude. In it, a chat gets a VM when a task needs many steps, and gives the VM up when it does not. Anthropic's service makes that decision. The user does nothing, and the model cannot start it.[^security-guide] Who has the combined experience yet, and the guide's own words, are in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#chat-cowork-and-the-combined-experience).

[^author-inspection]: Panaversity's inspection of one cloud Claude session: a test run on November 8, 2026, and a look at its programs and settings on November 9, 2026. The method is in the appendix.
[^chat-inspection]: Panaversity's inspection of a new claude.ai chat on November 23, 2026: the full command that started Claude Code, the VM's files, and the same checks one turn later. The method and the raw lines are in the appendix.
[^code-inspection]: Panaversity's inspection of a Claude Code cloud session started at claude.ai/code on November 23, 2026, with the same checks as the chat, one turn apart. The method and the raw lines are in the appendix.
[^mcp-serve]: As verified on December 13, 2026, Anthropic says `claude mcp serve` "only exposes Claude Code's tools" to the program that connects to it. Use Claude Code as an MCP server, Claude Code Docs.
[^code-tab]: Claude Code Docs, Desktop application, Anthropic. As verified on November 20, 2026.
[^security-guide]: As verified on December 13, 2026. The words about Claude's loop are in the guide's detailed architecture diagram, dated October 5, 2026. Unified Claude Security Best Practices, version 1.3.6, November 7, 2026, Anthropic. The guide is written for Claude Enterprise administrators.





================================================================
PAGE: Why both vendors chose the same design
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/why-both-vendors-chose-the-same-design
================================================================

# Why both vendors chose the same design (/claude-and-chatgpt-2/architecture/why-both-vendors-chose-the-same-design)

---
type: Document
title: "Why both vendors chose the same design"
description: "What each feature is for, and the seven constraints that led Anthropic and OpenAI to similar designs."
status: stable
order: 0.42
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-12T22:29:01Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Why the same design" ]
last_verified: 2026-11-09
sources:
  - id: security-guide
    title: "Unified Claude Security Best Practices, v1.3.6 (Anthropic, November 7, 2026; verified 2026-11-21)"
    resource: "https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices"
  - id: agents-api
    title: "Agents API architecture (OpenAI, verified 2026-11-09)"
    resource: https://developers.openai.com/api/docs/guides/agents-api/architecture
  - id: work-cloud-security
    title: "ChatGPT Work cloud security (OpenAI, verified 2026-11-09)"
    resource: https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security
  - id: new-stack
    title: "OpenAI is folding Codex into the ChatGPT app (The New Stack, July 2026, verified 2026-11-09)"
    resource: https://thenewstack.io/openai-codex-work-atlas/
generated:
  at: 2026-12-12T22:29:01Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

### The goals

The point of this page: both vendors had the same problems to solve, so they built nearly the same thing.

The features let an AI agent do real work on a computer. They let it keep working after you close the tab. And they let it do this safely, while the model itself keeps nothing between calls.

Both vendors put a harness around a stateless model, give it an isolated cloud sandbox to work in, and store lasting state elsewhere. This is one design pattern, not the only one. Local and self-hosted agents arrange things differently.

> [!NOTE]
> For builders: the rest of this page is detail you can skip on a first reading.

### Seven shared constraints, similar design choices

**[Inferred]** This is our reasoning from the documented features. Neither vendor states it.

![Seven shared constraints, each leading to a design response: a sandboxed computer, a harness loop, a server-side harness, one harness behind every app, reuse of Claude Code and Codex, disposable VMs with state outside, and keys outside with approvals required. Together they give the common pattern: UI, backend, a harness and isolated sandbox, then a stateless model, with state and authority outside the sandbox.](img/seven-shared-constraints.png)

1. **Agents must act, not just answer.** Useful work means calling tools. An agent that only calls outside services may need no computer, as OpenAI's Agents API allows.[^agents-api] But code and files need a computer. Because the agent can be wrong or steered, that computer is isolated.
2. **The model is stateless, and its context is limited.** Something must build each call's context, run the tools, shorten the context when it fills up, and track progress. That is the harness.
3. **Work outlives the screen.** A loop in a browser tab stops when the tab closes. Long, scheduled or cross-device work needs the harness on the server.
4. **The same agent should appear everywhere.** One harness behind every app is cheaper and more consistent than one harness for each app.
5. **Coding agents had shown that the pattern works.** Claude Code and Codex already combined a loop, tools and a sandbox. OpenAI documents that ChatGPT Work's cloud tasks use the Codex harness.[^work-cloud-security] In the Claude chat examined, Claude Code ran the tools. Press coverage reports the same direction.[^new-stack]
6. **Fresh machines are cheap and safe.** Light VMs start quickly, so a fresh one per session is affordable. Throwing them away limits leaks and frees capacity. So lasting state must live outside the machine.
7. **Safety has to sit outside the agent.** The agent can be wrong or manipulated. So both vendors keep credentials out of the sandbox, filter network traffic and require approvals. On Claude, a **connector token**, the key that lets a connector sign in to one of your apps, never enters the sandbox. An **egress proxy**, a gatekeeper that all traffic leaving the sandbox must pass through, filters the network.[^security-guide] See [Security boundaries](security-boundaries.md).

Claude and Codex are two versions of this pattern.

[^security-guide]: As verified on November 21, 2026, against the version 1.3.6 PDF. Unified Claude Security Best Practices, version 1.3.6, November 7, 2026, Anthropic. The guide is written for Claude Enterprise administrators.
[^agents-api]: Agents API architecture, OpenAI.
[^work-cloud-security]: As verified on November 9, 2026, OpenAI says "Work Cloud uses the Codex task-execution harness". ChatGPT Work cloud security, OpenAI.
[^new-stack]: OpenAI is folding Codex into the ChatGPT app, The New Stack.





================================================================
PAGE: The sandbox and its state
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/the-sandbox-and-its-state
================================================================

# The sandbox and its state (/claude-and-chatgpt-2/architecture/the-sandbox-and-its-state)

---
type: Document
title: "The sandbox and its state"
description: "The cloud workspace each Claude session gets, the workspace on your own computer that some tasks use and how files cross between them, a Python demo, where chat history lives, and when the VM is paused, restored or replaced. Also how a stateless model becomes a stateful session."
status: stable
order: 0.43
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-12T22:29:00Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Sandbox and state" ]
last_verified: 2026-11-20
sources:
  - id: cowork-cloud
    title: "What to expect with Claude Cowork in the cloud (Claude Help Center, updated November 17, 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/15811196-what-to-expect-with-claude-cowork-in-the-cloud
  - id: cowork-surfaces
    title: "Use Claude Cowork on web, desktop, and mobile (Claude Help Center, updated November 19, 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
  - id: code-tab
    title: "Desktop application (Claude Code Docs, no page date, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/desktop?facet1=pdf
  - id: author-inspection
    title: "Panaversity's inspection of a cloud Claude session: a Python test run on November 8, 2026, and a process and environment inspection on November 9, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: chat-inspection
    title: "Panaversity's inspection of a claude.ai chat: two turns on November 23, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: code-inspection
    title: "Panaversity's inspection of a Claude Code cloud session: two turns on November 23, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: cloud-environments
    title: "Configure cloud environments (Claude Code Docs, no page date, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/cloud-environments
  - id: claude-code-cloud
    title: "Use Claude Code in the cloud (Claude Code Docs, no page date, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/claude-code-on-the-web
  - id: network-access
    title: "Network access for shell commands (Claude Cowork docs, modified November 16, 2026, verified 2026-11-20)"
    resource: https://claude.com/docs/cowork/guide/network-access
  - id: cowork-team
    title: "Use Claude Cowork on Team and Enterprise plans (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/13455879
  - id: cowork-safely
    title: "Use Claude Cowork safely (Claude Help Center, updated November 19, 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/13364135-use-claude-cowork-safely
  - id: desktop-inspection
    title: "Panaversity's inspection of a Claude conversation linked to a Mac with one connected folder, November 16, 2026"
    resource: "../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md"
  - id: security-guide
    title: "Unified Claude Security Best Practices, version 1.3.6 (Anthropic Trust Center, dated November 7, 2026, verified 2026-11-20)"
    resource: "https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices"
generated:
  at: 2026-12-12T22:29:00Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

In a cloud session, Claude works at a desk of its own, a temporary computer on Anthropic's servers. The desk can be cleared after a break, and it is cleared when the session ends. So the lesson of this page is the one from [Why the borrowed desk gets cleared](../behind-the-screen/why-the-borrowed-desk-gets-cleared.md). Treat the VM as scratch space, a place for temporary work, and plan for a fresh one after any break. Keep anything that matters in a delivered file, an artifact, Drive or a **repository**, a folder of files kept with its full history.

> [!NOTE]
> For builders: the rest of this page is detail you can skip on a first reading.

### The session cloud workspace

This page compares two ways Claude runs cloud work: a task in a conversation (Cowork, in Anthropic's pages) and a Claude Code session.[^cowork-cloud]

**[Vendor-documented]** Each cloud session gets its own sandbox, which cannot reach your home or company network.[^cowork-safely] Technically, each sandbox is a Firecracker microVM.[^security-guide] The **host** is the real computer that runs the VMs. It blocks traffic from one VM to another.[^security-guide] This separation covers only the running computer. The saved session data sits on Anthropic's shared storage, the same systems that hold chat data.[^security-guide] **[Observed]** In the session examined, the sandbox was a Linux microVM with Python, Node, a shell and file tools.

The table below uses three words that need a short explanation. A **proxy** is a computer that passes traffic on, so it can check where the traffic goes. To **reclaim** a paused VM means Anthropic takes the computer back. An **MCP server** is a small program that gives Claude extra tools, and a local one runs on your own computer. MCP stands for Model Context Protocol.

| Aspect | How it works | Basis |
| --- | --- | --- |
| Scope | One sandbox for each session, not shared with other chats | Vendor-documented |
| Persistence | Files and installed packages last from one turn to the next within the session, until the VM is replaced. See [the idle rules below](#when-the-vm-is-paused-restored-or-replaced) | Observed |
| Lifetime | The running VM is destroyed when the session ends. Saved sandbox state and snapshots are kept apart from it for a time. What happens in idle time depends on the product: see [the idle rules below](#when-the-vm-is-paused-restored-or-replaced) | Vendor-documented[^security-guide],[^cloud-environments] |
| Network | Outbound traffic goes through a proxy, to allowed places only (an allowlist). Web search and web fetch (reading one web page) are separate tools, and this setting does not cover them | Vendor-documented and observed |
| Your computer | Reached only through the Claude desktop app, while it is online. Then Claude can use the folders you grant. Where a task runs on your computer, it can also use a shell in the desktop workspace, described below. It can also use the screen, the browser and local MCP servers | Vendor-documented[^security-guide],[^cowork-team] |

Which products and plans get a cloud sandbox is listed in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#where-sessions-run). The settings that shape a cloud sandbox are in [Cloud environments and self-hosted runners](cloud-environments-and-self-hosted-runners.md).

### The desktop workspace: a second VM on your computer

**[Vendor-documented]** When a task runs on your computer, Claude Desktop runs a Linux VM there. Anthropic documents this for local sessions on Team and Enterprise plans, and for tasks started on your computer before October 6, 2026.[^cowork-team],[^cowork-surfaces],[^network-access] On Pro, Max and Ultra plans, new tasks since then run in the cloud, as [Where the work happens](../new-way-of-working/where-the-work-happens.md) explains. Anthropic's page for those plans does not mention a VM on your computer.[^cowork-surfaces]

Where the VM runs, the operating system's **hypervisor** isolates it. A hypervisor is the part of the system that runs VMs and keeps them apart from your files and programs. The VM runs a signed image that Anthropic builds, and sessions cannot change it. Inside the VM, each session runs as its own user with limited rights, in its own sandbox. It reaches the network only through the places your administrators allow.[^security-guide]

The security guide, written for Enterprise administrators, says a cloud session reaches this VM only through the Claude desktop app on that computer, and only while the app is online. It says reading and editing files in your connected folders happens on your computer, outside the VM. It adds that if the VM cannot start, for example on a locked-down work laptop, Claude uses file operations only. Then it runs no scripts, and the work takes longer.[^security-guide]

**[Observed]** In the session examined, the desktop workspace was a separate Linux machine, with a different system and size from the cloud one. Each command started fresh, so only files carried over from one command to the next.[^desktop-inspection] The two machines are compared in [Appendix: reproducing the observations](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#how-the-two-vms-differ-for-your-work).

**[Vendor-documented]** You set what the desktop workspace can reach in **Settings > Capabilities**. Unless you allow all domains, it can download from GitHub but cannot push to it. [Security boundaries](security-boundaries.md#the-controls-around-a-session) has the levels.[^network-access]

Deleting a file needs your explicit permission, except when Claude uses your screen through computer use, as [Where your work is saved](../build-something/where-your-work-is-saved.md) says.[^cowork-safely]

#### How files cross between the two

**[Observed]** The two VMs share no disk. Files cross only in the Stage and Commit steps that [Where the work happens](../new-way-of-working/where-the-work-happens.md) describes.[^desktop-inspection]

- **Stage (desktop to cloud)** copies a file into the cloud workspace.
- **Commit (cloud to desktop)** writes a result back into the connected folder.

Some jobs need only the desktop workspace, such as renaming files or editing a CSV in place. Then nothing is staged, and Claude edits the file where it sits. Other work goes to the cloud workspace: work that needs heavy tools, the web, or viewing an image or a PDF page.

**[Inferred]** Sessions on your computer share this one VM.[^security-guide] So "nothing shared between sessions" is a rule for cloud sandboxes. Do not assume it on your own computer.

### Demo: a Python program in the VM

**[Observed]** On November 8, 2026, a script named `hello_vm.py` was created, saved and run inside the session workspace.[^author-inspection] It printed a greeting, the Python version and a small sum. The [appendix](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#the-python-demos-output) shows the output.

**[Observed]** Between writing the file and running it, the session was interrupted and resumed. The run had not happened. The file came back as a read-only copy from the conversation. **[Inferred]** The session was now most likely on a new VM, so anything installed or running on the old one was lost. This is the cleared desk of [Why the borrowed desk gets cleared](../behind-the-screen/why-the-borrowed-desk-gets-cleared.md), seen in a real session. The idle rules below explain why.

### Where chat history lives

**[Vendor-documented]** In the cloud, your sessions and files are saved to your Claude account.[^cowork-surfaces] **[Observed]** In the chat examined on November 23, the VM held no copy of the conversation, and the chat went on when a new VM took over.[^chat-inspection] **[Inferred]** The browser holds only a copy, kept for display. The saved record is the one on the account, on the backend, reachable from any device. So the chat survived the replaced VM in the demo, because the backend copy is the one that counts. **[Observed]** A Claude Code cloud session also kept a transcript on its VM.[^code-inspection] In local Claude Code, the transcript lives on your machine.

### When the VM is paused, restored or replaced

**[Vendor-documented]** The sandbox is destroyed when the session ends.[^security-guide] What happens while a session sits idle depends on the product. As read on November 20, 2026, Anthropic documents two different rules. It does not document one rule for both.

- For Claude Code cloud sessions, the rule is this. These include a Code tab session set to Cloud.[^code-tab] "After a few minutes without activity, a session's VM pauses with its files saved. Your next message restores the same VM and starts Claude Code again." Later, Anthropic may reclaim the paused VM. Then reopening the session gives you a fresh VM. Reclaiming also stops background work that was still running.[^cloud-environments],[^claude-code-cloud]
- For Cowork in the cloud, which includes the single conversation, the rule is different. After about 5 minutes of idle time, the VM is snapshotted, encrypted and torn down. A new message "restores the files into a fresh VM and restarts the session". Sandbox state and snapshots "expire 30 days after the session was created", and they cannot be exported.[^security-guide]

**[Inferred]** The chat examined most likely followed the second rule, the Cowork rule. The Claude Code in its VM reported a value that names Cowork, and two observations fit that rule.[^author-inspection] **[Unknown]** This page cannot prove it, and Anthropic does not say how long a paused Claude Code VM is kept. The full argument is in [Appendix: reproducing the observations](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#which-idle-rule-the-examined-chat-followed).

Under either rule, a fresh VM keeps and loses what [Why the borrowed desk gets cleared](../behind-the-screen/why-the-borrowed-desk-gets-cleared.md) lists.

The session examined adds two technical details:

- Files from the conversation come back as copies.
- Environment variables (named settings that programs on the VM read) and temporary files are lost.

A short break may only pause the VM. Even so, scripts should check for what they need and install it. [Projects](projects-coordination-on-top-of-sessions.md) build this habit into the product.

### Stateful sessions on a stateless model

The model is stateless, and the session around it is **stateful**, which means it remembers. The harness builds each call's context and keeps the conversation and tool results between calls. The VM keeps the files and packages. When the context grows too large, the harness may **compact** it, which means it replaces older parts with a shorter summary. **Prompt caching** lets the model process repeated context faster, but it is not memory.

![How long each layer keeps state. Each layer keeps state longer than the one above it. Relative lifetimes, not to scale, drawn as bars along an arrow labeled longer-lived. One model call: a tiny bar, nothing kept between calls. The VM: a short bar, until it is replaced or the session ends. Backend conversation: a longer bar, saved to the account. Outside stores: the longest bar, highlighted, as long as you keep them. Design for this layer.](img/how-long-each-layer-keeps-state.png)

Developers can also build their own agents with the API, the way programs send requests to the model, or with the Agent SDK. Then their own code holds that state.

[^cowork-cloud]: As verified on November 20, 2026, Anthropic says "Claude Cowork can now run your tasks in the cloud" and describes "the new Claude experience, which combines chat and Cowork". What to expect with Claude Cowork in the cloud, Claude Help Center, updated November 17, 2026.
[^cowork-surfaces]: As verified on November 20, 2026. Anthropic says "your sessions and files are saved to your Claude account", and that tasks started on your computer before October 6 stay there. It says "On October 6, 2026, new Cowork tasks on Pro, Max, and Ultra plans run in the cloud." The page does not mention a virtual machine on your computer. Use Claude Cowork on web, desktop, and mobile, Claude Help Center, updated November 19, 2026.
[^code-tab]: Claude Code Docs, Desktop application, as verified on November 20, 2026. The page lists Local, Cloud, SSH and WSL, and says Cloud "runs on Anthropic-managed infrastructure by default".
[^network-access]: As verified on November 20, 2026, Anthropic says "When a Cowork task runs on your computer, Claude runs its shell commands in a virtual machine (VM)." It also says "These limits aren't a security boundary. Don't rely on them alone to keep data inside the VM." Network access for shell commands, Anthropic.
[^cowork-safely]: As verified on November 20, 2026, Anthropic says Cowork "requires your explicit permission before permanently deleting any files". The same page says the cloud environment "is created for that one session" and "is removed when the session ends". Use Claude Cowork safely, Claude Help Center, updated November 19, 2026.
[^cowork-team]: As verified on November 20, 2026, Anthropic says sessions on Team and Enterprise plans "can run in two places": on the user's computer, "with code in an isolated virtual machine", or in the cloud. The organization's "Run Cowork in the cloud" setting is on by default for Team plans and off by default for Enterprise plans. Use Claude Cowork on Team and Enterprise plans, Anthropic.
[^desktop-inspection]: Panaversity's inspection of a Claude conversation linked to a Mac with one connected folder, November 16, 2026. The commands are in the appendix. Anthropic does not publish machine sizes, folder paths, tool names or staging limits, and they can change without notice.
[^security-guide]: As verified on November 20, 2026. Unified Claude Security Best Practices, version 1.3.6, November 7, 2026, Anthropic. The guide is written for Claude Enterprise administrators. Its idle rule is in the part that covers cloud sessions for both Cowork in the cloud and the combined chat and Cowork experience.
[^author-inspection]: Panaversity's inspection of a cloud Claude session. The method is in the appendix.
[^chat-inspection]: Panaversity's inspection of a new claude.ai chat on November 23, 2026: the full command that started Claude Code, the VM's files, and the same checks one turn later. The method and the raw lines are in the appendix.
[^code-inspection]: Panaversity's inspection of a Claude Code cloud session started at claude.ai/code on November 23, 2026, with the same checks as the chat, one turn apart. The method and the raw lines are in the appendix.
[^cloud-environments]: As verified on November 20, 2026. The page quotes the idle pause and restore. Configure cloud environments, Claude Code Docs.
[^claude-code-cloud]: As verified on November 20, 2026. "Cloud sessions stop after a period of inactivity and the session's VM is reclaimed." Use Claude Code in the cloud, Claude Code Docs.





================================================================
PAGE: Cloud environments and self-hosted runners
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/cloud-environments-and-self-hosted-runners
================================================================

# Cloud environments and self-hosted runners (/claude-and-chatgpt-2/architecture/cloud-environments-and-self-hosted-runners)

---
type: Document
title: "Cloud environments and self-hosted runners"
description: "The settings layer of the cloud sandbox: network access, setup scripts, variables, network secrets and the GitHub proxy. Also how a self-hosted environment runs the same session in your network."
status: stable
order: 0.435
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Cloud environments" ]
last_verified: 2026-11-09
sources:
  - id: cloud-environments
    title: "Configure cloud environments (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/cloud-environments
  - id: self-hosted
    title: "Self-hosted environments (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/self-hosted-environments
  - id: self-hosted-identity
    title: "Verify session identity in self-hosted environments (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/self-hosted-environments-identity
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

> [!NOTE]
> This page is for builders. On a first reading, read the verdict in its first paragraph and move on.

**[Inferred]** The verdict: the settings on this page change where the borrowed desk is and what it can reach. They do not decide whether an action is allowed.

[Setting up the desk](../behind-the-screen/setting-up-the-desk-keys-buildings-and-badges.md) told this page's story in plain words. A network secret is its key held at reception, and a self-hosted environment is a desk in your own building. This page gives the detail.

### The sandbox has a settings layer

**[Vendor-documented]** Each Claude Code cloud session "runs in a cloud environment." An **environment** is a named set of sandbox settings: network access, environment variables (named settings that programs in the VM read), network secrets and a setup script. The same environments apply to every way of starting one, cloud scheduled tasks included.[^cloud-environments] The full list is in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#where-environments-apply).

**[Unknown]** The session examined here was started from a claude.ai chat. The environment page does not say whether chat sessions, or tasks in a conversation, use these settings.

The environment page also says what happens to an idle VM. [The sandbox and its state](the-sandbox-and-its-state.md#when-the-vm-is-paused-restored-or-replaced) quotes it and compares it with what was observed.

### Network access

**[Vendor-documented]** Each Claude Code environment has one network access level for outbound connections.[^cloud-environments]

| Level | What sessions can reach |
| --- | --- |
| None | Nothing through the session's network |
| Limited (the default) | The default allowlist while **Allow package managers** is checked, plus any domains you list. The default allowlist covers package registries (the sites that programs are downloaded from), GitHub and cloud SDKs (the kits for using cloud services) |
| Full | Any domain |

**[Vendor-documented]** Four paths skip the allowlist at every level:[^cloud-environments]

- GitHub, through its own proxy.
- The MCP connectors you turn on.
- The hosts listed on the environment's network secrets.
- The Anthropic API, for Claude Code's own requests.

### Setup scripts and the environment cache

**[Vendor-documented]** A **setup script** installs tools before Claude Code starts. If it finishes in about five minutes, Anthropic takes a snapshot. Later sessions start from it. It keeps files the script wrote, not programs that were running. It is rebuilt when you change the script or the allowed hosts, and after about seven days.[^cloud-environments]

**[Inferred]** So a new session still gets a new desk. But the desk starts from a known picture. Speed comes from the cache, not from a VM that stays on.

### Variables, network secrets and the GitHub proxy

**[Vendor-documented]** Environment variables are not private. "Anyone who uses the environment can read the values." For a key, use a **network secret**. Anthropic's agent proxy "adds the key to requests for the hosts you list, after each request leaves the session's VM, so the key itself stays outside the VM." The GitHub proxy works the same way. It "keeps your real GitHub credentials outside the session's VM."[^cloud-environments] Who may add a network secret depends on the plan. See [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#network-secrets).

**[Inferred]** A network secret protects the key, not its use. A tricked agent cannot copy the key out. But it can still send requests to the listed hosts, with the key attached. So use the narrowest key the job needs, such as a read-only key.

**[Vendor-documented]** On Team and Enterprise plans, an Owner can create environments shared with every member. Do not put secrets in a shared environment's variables, "because every member's sessions read them."[^cloud-environments]

### Self-hosted environments: the same session in your network

**[Vendor-documented]** A **self-hosted environment** "executes Claude Code cloud sessions on infrastructure your organization operates." People start sessions the same way. Only the place changes. A **runner** is a program on your own hosts. It claims each session from Anthropic's queue, copies the repository and runs Claude Code. "Anthropic never connects into your network." Every connection goes out. [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#how-a-runner-handles-a-session) shows how runners claim sessions.[^self-hosted]

| What stays on your machines | What still goes to Anthropic |
| --- | --- |
| Repository checkouts (working copies), build outputs (the files a build produces), secrets, and files the session creates or changes | The conversation: prompts, responses and tool results. Anthropic stores the transcript so you can resume elsewhere |
| Your runner image and its tools | The control plane, the Anthropic service that organizes sessions: the queue, the starting and tracking of sessions, and the claude.ai interface |

**Basis:** vendor-documented.[^self-hosted]

**[Vendor-documented]** Model requests go to the Anthropic API by default. A runner can send them instead to another company's cloud that offers Claude: Amazon Bedrock or Google Cloud's Agent Platform. But "session content goes to Anthropic in both cases." Anthropic says most teams are better served by its hosted environments. Its plans and limits are in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#self-hosted-plans-and-limits).[^self-hosted],[^cloud-environments]

**[Vendor-documented]** Each self-hosted session carries a signed token that your services can check. It proves which session and environment it belongs to. It shows whether a person or your organization's service identity started it. It does not prove which process presents it.[^self-hosted-identity] **[Inferred]** So it identifies a session, not a worker with narrow scopes. The [business layer](from-personal-worker-to-business-worker.md) still adds that. The token's fields are in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#the-self-hosted-session-token).

### How it maps onto the four layers

The section's [four layers](overview.md#what-the-architecture-is) stay the same. Only the third one moves.

![Two places a cloud session can run. Anthropic-hosted: Claude Code runs in a VM shaped by the environment. The agent proxy adds network secrets outside the VM, and the GitHub proxy swaps in your real token. Self-hosted: a runner in your network claims the session and runs Claude Code, which reaches internal services and your git host. Traffic to Anthropic is outbound only, and model requests can go to Bedrock or Agent Platform instead. A callout says environments change where a session runs and what it reaches, not what it may do.](img/two-places-a-cloud-session-can-run.png)

A self-hosted runner can even widen the reach. See [Security boundaries](security-boundaries.md).

[^cloud-environments]: As verified on November 9, 2026. The network access levels were checked again on November 13, 2026, after the page changed. Configure cloud environments, Anthropic.
[^self-hosted]: As verified on November 9, 2026. Self-hosted environments were in public beta on Team and Enterprise plans and off by default. Self-hosted environments, Anthropic.
[^self-hosted-identity]: As verified on November 9, 2026. Verify session identity in self-hosted environments, Anthropic.





================================================================
PAGE: Scheduled tasks
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/scheduled-tasks
================================================================

# Scheduled tasks (/claude-and-chatgpt-2/architecture/scheduled-tasks)

---
type: Document
title: "Scheduled tasks"
description: "Where each kind of Claude scheduled task runs, why every run starts fresh, what state a run can reach, and how to write prompts for unattended runs."
status: stable
order: 0.44
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Scheduled tasks" ]
last_verified: 2026-11-09
sources:
  - id: desktop-scheduled-tasks
    title: "Schedule recurring tasks in Claude Code Desktop (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/desktop-scheduled-tasks
  - id: claude-projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/claude-projects
  - id: cloud-scheduled-tasks
    title: "Automate work with scheduled tasks (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/routines
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

> [!NOTE]
> This page is for builders. On a first reading, read the first section, *Every run is a new session*, up to its table, and move on.

### Every run is a new session

**[Vendor-documented]** Every scheduled task run starts a new session. It is the new organizer who arrives every Friday in [Work that runs while you sleep](../behind-the-screen/work-that-runs-while-you-sleep.md). Where that session runs depends on the kind of task.[^desktop-scheduled-tasks],[^cloud-scheduled-tasks] The Tour shows [how to set up scheduled tasks](../tour/claude-code-tab.md). This page explains how they fit the architecture.

The table compares three kinds: a cloud task, a Desktop task and `/loop`, a command that repeats a prompt inside an open Claude Code session.

|  | Cloud task | Desktop (local) task | `/loop` |
| --- | --- | --- | --- |
| Runs on | The cloud that Anthropic manages, or the organization's own self-hosted environment | Your machine | Your machine, inside an open session |
| Machine must be on | No | Yes, with the desktop app open | Yes |
| Each run | A new cloud session each time, run as a full Claude Code cloud session | A fresh local session | Repeats within the same session |
| Workspace | A fresh copy of each repository on each run. The result of the environment setup script is cached | Your local folder as it is, or an isolated Git worktree (a separate working copy) | The session's own |
| Triggers | A schedule (recurring, or once at a set time), an API call or a GitHub event | A schedule, or Run now | An interval |
| Permissions | Auto mode by default. In auto mode, Claude does not stop to ask you before each action. A second AI model, the classifier, allows or blocks it | A permission mode for each task | Inherits from the session |
| Minimum interval | 1 hour | 1 hour in the form. 1 minute when Claude sets it | 1 minute |

**[Vendor-documented]** The same dialog creates scheduled tasks for claude.ai chat, whose runtime is not documented separately.[^cloud-scheduled-tasks]

The one exception is a task created inside a project: see [Projects and coordination](projects-coordination-on-top-of-sessions.md).[^claude-projects]

### Five kinds of state

Keep five kinds of state apart:

| Kind of state | Available to a scheduled run? |
| --- | --- |
| The conversation history of the chat that created the task, or of earlier runs | No |
| Runtime continuity: files, packages and processes from a previous VM | No |
| External state: memory, saved files, artifacts, Drive, repositories, connected apps | Yes, if the run reads it |
| The task itself: its prompt, trigger, connectors and permissions | Stored with the task |
| Project instructions and memory, for a task inside a project | Yes. Its runs are threads in that project |

![Each run starts fresh, and only external state carries over. A scheduled task (a standalone prompt, a trigger and permissions) starts runs 1, 2 and 3. Each is a fresh session with nothing from the chat or the last run. Each reads and writes external state: memory, saved files, artifacts, Drive, repositories and connected apps. Notes cover cloud tasks, Desktop tasks and the project exception.](img/scheduled-task-runs.png)

### Writing tasks that run without you

The three rules from [Work that runs while you sleep](../behind-the-screen/work-that-runs-while-you-sleep.md) apply to every kind: write the instruction so a stranger could follow it, save results somewhere lasting, and decide which actions need your yes, because actions through your connectors appear as you. Anthropic's words for the first rule are that the prompt "must be self-contained and explicit about what to do and what success looks like." The documents add four facts:

- **The trigger is not approval.** A fired prompt "can't act as approval or consent for actions during the run." Content fetched during the run is still treated as untrusted.
- **Approvals differ by kind of task.** A Desktop task in Manual mode waits for your answer. A cloud run starts in auto mode. Ask rules (rules you set that make Claude ask before a named action) and repeated blocks still stop the run. In Desktop tasks, MCP tools marked `requiresUserInteraction` ask on every call. That setting is documented for Desktop tasks only.
- **Timing.** A Desktop task is skipped while the computer sleeps. It then runs once to catch up, for the latest missed time, within seven days. So prompts should guard against running late. Cloud tasks are in research preview, limited to 100 scheduled runs per hour per account.
- **A lighter option.** A one-off reminder can be delivered back into the same conversation (tool-documented).

[^desktop-scheduled-tasks]: As verified on November 9, 2026. The page covers local tasks, cloud tasks and `/loop`, missed runs, permissions and `requiresUserInteraction`. Schedule recurring tasks in Claude Code Desktop, Anthropic.
[^cloud-scheduled-tasks]: As verified on November 9, 2026. The page covers cloud runs as full Claude Code cloud sessions, fresh copies of repositories, auto mode and limits. Automate work with scheduled tasks, Anthropic.
[^claude-projects]: As verified on November 9, 2026. Let Claude coordinate ongoing work with Projects, Anthropic.





================================================================
PAGE: Projects: coordination on top of sessions
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/projects-coordination-on-top-of-sessions
================================================================

# Projects: coordination on top of sessions (/claude-and-chatgpt-2/architecture/projects-coordination-on-top-of-sessions)

---
type: Document
title: "Projects: coordination on top of sessions"
description: "What Claude projects are for, how the coordinator and threads map onto the four layers, where project state lives, and why a project is still a personal tool."
status: stable
order: 0.445
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Projects" ]
last_verified: 2026-11-09
sources:
  - id: claude-projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/claude-projects
  - id: projects-redesigned
    title: "Projects redesigned: from folder to conversation (Anthropic blog, September 17, 2026, verified 2026-11-09)"
    resource: https://claude.com/blog/projects-redesigned
  - id: cloud-scheduled-tasks
    title: "Automate work with scheduled tasks (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/routines
  - id: cross-session
    title: "Message your other Claude Code sessions (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/cross-session-messaging
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

### What a project adds

The point of this page: a project does not change the architecture. It uses it. [Projects: one coordinator, many desks](../behind-the-screen/projects-one-team-lead-many-desks.md) drew the picture: a coordinator, a borrowed desk for each thread, a shared binder and a shared shelf. This page adds Anthropic's own words and the evidence.

> [!NOTE]
> For builders: the rest of this page is detail you can skip on a first reading.

**[Vendor-documented]** "A project is one ongoing conversation where Claude coordinates a stream of related work for you." You say what needs doing. It starts a **thread** for each task.[^claude-projects] Each thread is a Claude Code session in its own sandbox. The project adds a **coordinator** that starts and tracks those sessions. It also adds **standing context**, the binder and the shelf, that every new session starts from. The Tour shows [how to use a project](../tour/claude-code-tab.md).

Projects are built mainly for code work, so Anthropic's words below use three terms from that work. A repository is often called a **repo**. A **branch** is a separate line of changes to it. To **commit and push** is to save changes and send them to the shared copy.

### Goals: what a project is for

**[Vendor-documented]** Anthropic names the problem: "Managing multiple sessions across a build used to require you to divide the work."[^projects-redesigned] A project has three goals. The first is to **move the coordination from you to Claude**: you "brief Claude in the project the way you'd brief a chief of staff."[^projects-redesigned] The other two are to **set context once** and to **keep the coordinator sharp**. The tables below show how.

### How it maps onto the four layers

The table shows where a project's parts sit among the section's [four layers](overview.md#what-the-architecture-is). The coordinator and the threads are all sessions, so they sit where the harness does.

| Layer | In a project | Evidence |
| --- | --- | --- |
| UI | The project conversation, thread cards and the **Overview** pane. They are at claude.ai/code, in the desktop Code tab and in the mobile app | **[Vendor-documented]** |
| Coordinator | "One long-running session where Claude acts as coordinator." It has its own model and effort setting. It has no connectors | **[Vendor-documented]** Where it runs is **[Unknown]** |
| Threads | Each cloud thread is "a Claude Code cloud session working on its own branch and copy of the repo." It runs in the project's cloud environment | **[Vendor-documented]** The same kind of microVM is **[Inferred]** |
| Model | Threads run in the cloud or on your machine, "with Anthropic as the model provider in both cases". Projects are not offered through other companies' clouds: Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry | **[Vendor-documented]** |

Sources: the Projects page and the launch post.[^claude-projects],[^projects-redesigned]

What a cloud thread loads when it starts is in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#projects-in-detail).

### Where project state lives

**[Vendor-documented]** A project keeps three kinds of standing context. You set each one once.[^claude-projects]

| Context | What it holds | Who reads it |
| --- | --- | --- |
| Project memory | Notes Claude keeps, stored as files with a `MEMORY.md` index | Every cloud thread, at start |
| Project instructions | Up to 16,000 characters of standing rules | Each new thread and the coordinator |
| Repositories, files and environment | Cloned repositories, files under `/mnt/project-files`, the cloud environment | Every cloud thread |

The **Library** tab holds the files you added and the files threads produced.

**[Vendor-documented]** The sandbox is still short-lived. "A cloud thread's sandbox pauses between turns and resumes when the thread continues." If it cannot resume, the thread starts "from a fresh clone, so uncommitted changes can be lost." Anthropic's advice is to "commit and push work in progress."[^claude-projects]

**[Inferred]** This is the rule from [The sandbox and its state](the-sandbox-and-its-state.md), built into the product.

![Projects: coordination on top of sessions. You send work to the project conversation, the coordinator, a long-running session with no connectors, which reports to the Overview pane. The coordinator starts three cloud threads, each a Claude Code cloud session with its own sandbox and branch, and a dashed fourth thread on your computer through Remote Control, only while it is awake. Every thread reads and writes the standing context outside every sandbox: instructions, memory, Library files and pushed branches. A local thread gets instructions, not memory.](img/projects-coordination-on-top-of-sessions.png)

### Threads on your computer

**[Vendor-documented]** A thread can run on your own computer through **Remote Control**, as [One desk can be on your own computer](../behind-the-screen/projects-one-team-lead-many-desks.md#one-desk-can-be-on-your-own-computer) explains. Anthropic's words are that it starts with the instructions "but not with its memory files loaded", and it "runs only while that computer is awake." It uses that machine's files, tools and permission rules.[^claude-projects] The steps to start one are in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#projects-in-detail).

**[Inferred]** A project adds no new kind of machine. It multiplies the cloud workspace and adds a coordinator above it. Two parts differ from the [two VMs](the-sandbox-and-its-state.md#the-desktop-workspace-a-second-vm-on-your-computer) of a normal conversation.

| Project part | Where it runs | Compared with a normal conversation |
| --- | --- | --- |
| Local thread | Your computer, through Remote Control | A Claude Code session in one folder you allow. **A different route from the desktop workspace**, which a conversation uses through the desktop app |
| Instructions, memory, Library | Stored with the project, outside every VM | Replace staging and committing as the hand-off between workspaces |

### Scheduled work inside a project

**[Vendor-documented]** Scheduled work in a project runs as threads in that project, as [Scheduled tasks](scheduled-tasks.md) says.[^claude-projects],[^cloud-scheduled-tasks] A thread that stops at your plan's usage limit "waits and by default continues on its own when the limit resets."[^claude-projects]

### Authority in a project

**[Vendor-documented]** Threads run in auto mode when the model supports it. An approval prompt waits "inside that thread." Telling the coordinator to go ahead does not reach it. A rule such as "run at most two threads at a time" is saved to memory, but it is "not enforced settings." The enforced limits are your plan's limits and "500 new threads per day across your projects."[^claude-projects] **[Inferred]** Words in a project do not grant or limit authority. See [Security boundaries](security-boundaries.md).

### Sessions that message each other

**[Vendor-documented]** Claude Code sessions you run yourself can also send each other plain-text messages, such as a finding. A message is information, not your voice. "It can't approve anything." Permission prompts still fire in the receiving session.[^cross-session] How messages travel, and the settings that control them, are in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#projects-in-detail).

The [worked example](worked-example-brightlines-payment-run-as-a-business-ai-worker.md#running-it-as-a-project) shows Brightline's payment run inside a project.

### Why a project is still a personal tool

**[Vendor-documented]** A project belongs to one person, as [Words are not locks](../behind-the-screen/projects-one-team-lead-many-desks.md#words-are-not-locks) says. Anthropic adds that there are "no organization-level controls for projects during the beta."[^claude-projects] For several people giving work to Claude together, Anthropic points to [Claude Tag](from-personal-worker-to-business-worker.md#claude-tag-a-team-worker-with-its-own-accounts).[^claude-projects]

**[Inferred]** So a project coordinates one person's AI Worker well. It is not the business layer from [From personal to business worker](from-personal-worker-to-business-worker.md). It has no worker identity, no business record you control and no enforced approval outside the thread.

**[Unknown]** ChatGPT projects hold files and context for Chat and Work, per the Tour. A documented coordinator with parallel threads was not found.

[^claude-projects]: As verified on November 9, 2026. Let Claude coordinate ongoing work with Projects, Anthropic. The usage-limit rule and the thread limit were checked again on November 16, 2026, after the page changed. The ownership rule was checked again on November 21, 2026. The steps for a thread on your computer, and the Claude Code v2.1.280 requirement, were checked on November 16, 2026.
[^projects-redesigned]: Projects redesigned: from folder to conversation, Anthropic, September 17, 2026.
[^cloud-scheduled-tasks]: Automate work with scheduled tasks, Anthropic.
[^cross-session]: As verified on November 9, 2026. Message your other Claude Code sessions, Anthropic.





================================================================
PAGE: Choosing where to run work
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/choosing-where-to-run-work
================================================================

# Choosing where to run work (/claude-and-chatgpt-2/architecture/choosing-where-to-run-work)

---
type: Document
title: "Choosing where to run work"
description: "Which way of running Claude fits which job, what machine each one uses, what survives, and five habits that always apply."
status: stable
order: 0.45
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Where to run work" ]
last_verified: 2026-11-09
sources:
  - id: network-access
    title: "Network access for shell commands (Anthropic, verified 2026-11-20)"
    resource: https://claude.com/docs/cowork/guide/network-access
  - id: claude-projects
    title: "Let Claude coordinate ongoing work with Projects (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/claude-projects
  - id: self-hosted
    title: "Self-hosted environments (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/self-hosted-environments
  - id: claude-tag-security
    title: "Security and data handling, Claude Tag (Anthropic, verified 2026-11-09)"
    resource: https://claude.com/docs/claude-tag/concepts/security-and-data
  - id: cowork-web
    title: "Use Claude Cowork on web, desktop, and mobile (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
  - id: cowork-team
    title: "Use Claude Cowork on Team and Enterprise plans (Anthropic, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/13455879
  - id: duet-safety
    title: "Claude Duet Safety, Privacy, and Security (Anthropic, 23 October 2026, verified 2026-11-20)"
    resource: https://claude.com/resources/articles/claude-duet-safety-privacy-and-security
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

### Match the job to the runtime

> [!NOTE]
> For builders: this page is detail you can skip on a first reading. Take one thing from it, the fifth habit at the end: enforce approval for payments, sends and deletes in the service that performs them.

Each way of running Claude decides two things: what kind of machine the work runs on, and what survives afterward.

| If you need | Use | Where it runs | What survives |
| --- | --- | --- | --- |
| Research, code or files, now, working back and forth with Claude | A Claude chat (a cloud session in the chat examined, not confirmed for every chat) | A cloud sandbox for the session. In the session examined, a VM of its own | The conversation and saved files. The VM's state lasts until the VM is reclaimed or the session ends |
| Work on files on your own computer | A chat linked to your computer, or Claude Code on your machine | On Pro, Max and Ultra, a cloud sandbox that reaches your connected folders through the open desktop app. On Team and Enterprise, the organization's setting can run it in a VM on your computer instead.[^cowork-team],[^cowork-web],[^network-access] Or your own machine | Your files |
| Recurring work while your computer is off | A cloud scheduled task | A new cloud session for each run, with a fresh copy of the repository and a cached setup script | Only external state |
| A stream of related tasks that outlasts one session | A [Claude project](projects-coordination-on-top-of-sessions.md)[^claude-projects] | Each task in its own thread, usually a new cloud session with its own sandbox. A coordinator session routes the work | Project memory, instructions, the Library and pushed branches. Uncommitted sandbox changes can be lost |
| Recurring work on local files | A local scheduled task in the Code tab (Claude Code Desktop) | Your machine, while the app is open and the computer is awake | Your local folder |
| Repeating a check during a session | `/loop` | Inside the open session | The session's state |
| Cloud sessions that must reach internal systems, or keep code on your own machines | A [self-hosted environment](cloud-environments-and-self-hosted-runners.md) (beta, Team and Enterprise)[^self-hosted] | Your runners (programs on your own hosts), inside your network. Anthropic still organizes the sessions and receives the conversation | Copies of the code, build results and files on your hosts. Anthropic stores the transcript |
| Team work handed to Claude in Slack | [Claude Tag](from-personal-worker-to-business-worker.md#claude-tag-a-team-worker-with-its-own-accounts) (beta, Team and Enterprise)[^claude-tag-security] | A sandbox for each Slack thread, in an organization-level environment | The thread, pushed branches and posted results. Files only in the sandbox are lost when the thread goes quiet |
| A bot, service or database that runs 24 hours a day, 7 days a week | Your own server or a managed service. Claude Code can work on it over SSH, a secure connection to another computer | That server | The data that is stored durably, according to the service's design for storage and backups |

The last row follows from one fact: an ordinary conversation, task or Code tab session keeps no cloud VM running for your account. Claude Duet, a research preview, runs continuously, but Anthropic does not say how long its machine lasts.[^duet-safety] Work that never stops needs a service you or a provider runs.

### Inside one conversation: which of the two VMs

A conversation linked to your computer can use [two VMs](the-sandbox-and-its-state.md#the-desktop-workspace-a-second-vm-on-your-computer): the cloud workspace and the desktop workspace. Name the one you want in your request.

[Where the work happens](../new-way-of-working/where-the-work-happens.md) shows which jobs went to which desk. The technical cases, such as reaching a host on your company's network, are in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#the-desktop-workspaces-network-and-files).

### Five habits, whichever you choose

1. **Save anything that matters outside the VM,** as [Why the borrowed desk gets cleared](../behind-the-screen/why-the-borrowed-desk-gets-cleared.md) says. A folder you connected on your own computer counts too.
2. **Expect a fresh VM after an idle gap.** Have your scripts install what they need. For cloud scheduled tasks, put the installs in the environment's setup script, whose result is cached.
3. **Write scheduled prompts as complete, standalone instructions.** The page on [scheduled tasks](scheduled-tasks.md) explains why.
4. **Keep long-lived secrets out of the sandbox.** Reach services through connectors, or use a narrow [network secret](cloud-environments-and-self-hosted-runners.md#variables-network-secrets-and-the-github-proxy). A key that can do something serious, such as paying, belongs in a connector with its own check.
5. **Enforce approval for consequential actions in the service that performs them.** Consequential actions are ones with real effects, such as payments, sends and deletes. An approval prompt in Claude is an extra layer. It is not the safeguard.

The fifth habit is the second signature from [Staying safe](../behind-the-screen/staying-safe-a-locked-office-and-a-second-signature.md). The [worked example](worked-example-brightlines-payment-run-as-a-business-ai-worker.md) shows it in a real design.

[^network-access]: As verified on November 16, 2026, Anthropic says registries and `github.com` are download-only unless the domain allowlist is set to all domains, and that to push or publish you should "use a terminal on your own computer". As verified on November 20, 2026, the page says "When a Cowork task runs on your computer, Claude runs its shell commands in a virtual machine (VM)." Network access for shell commands, Anthropic.
[^cowork-web]: As verified on November 20, 2026, Anthropic says "On October 6, 2026, new Cowork tasks on Pro, Max, and Ultra plans run in the cloud." Tasks already started on your computer "stay there, and you can keep working on them until they're done." Claude reaches only the folders you've connected, through the desktop app, "only while it's open". The page does not mention a virtual machine on your computer. Use Claude Cowork on web, desktop, and mobile, Anthropic.
[^cowork-team]: As verified on November 20, 2026, Anthropic says sessions on Team and Enterprise plans "can run in two places": on the user's computer, "with code in an isolated virtual machine", or in the cloud. The organization's "Run Cowork in the cloud" setting is on by default for Team plans and off by default for Enterprise plans. Use Claude Cowork on Team and Enterprise plans, Anthropic.
[^duet-safety]: As verified on November 20, 2026, Anthropic says Claude Duet "runs continuously even after you close the app", and that its browser "runs in its own dedicated virtual machine in the cloud". No Anthropic page says how long that machine or the files on it last. Claude Duet Safety, Privacy, and Security, Anthropic.
[^claude-projects]: As verified on November 9, 2026, and checked again on November 21, 2026. Let Claude coordinate ongoing work with Projects, Anthropic.
[^self-hosted]: As verified on November 9, 2026. Self-hosted environments, Anthropic.
[^claude-tag-security]: As verified on November 9, 2026. Security and data handling, Claude Tag docs, Anthropic.





================================================================
PAGE: Security boundaries
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/security-boundaries
================================================================

# Security boundaries (/claude-and-chatgpt-2/architecture/security-boundaries)

---
type: Document
title: "Security boundaries"
description: "Why a sandbox contains damage but does not decide what an agent may do. Also the controls around each session, and the risks isolation does not remove."
status: stable
order: 0.46
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Security boundaries" ]
last_verified: 2026-11-09
sources:
  - id: network-access
    title: "Network access for shell commands (Anthropic, verified 2026-11-16)"
    resource: https://claude.com/docs/cowork/guide/network-access
  - id: security-guide
    title: "Unified Claude Security Best Practices, v1.3.6 (Anthropic, November 7, 2026; verified 2026-11-16)"
    resource: "https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

### Containment is not authority

This is the locked office and the second signature from [Staying safe](../behind-the-screen/staying-safe-a-locked-office-and-a-second-signature.md), in engineers' words. A VM is a **containment boundary**: it limits where an action can run and what it can reach. Permissions, connector scopes and approvals are the **authority boundary**: they decide whether an action is allowed. A connector's **scope** is the list of things it is allowed to do.

![An action needs authority, not just containment, to take effect. Untrusted content can carry injected instructions into the model's tool call. The call passes containment (the VM, the egress proxy, no connector tokens), which limits reach but grants no permission. Then authority (permissions, scopes, approvals) decides. Allowed calls cause an effect. Others stop or ask a person.](img/containment-is-not-authority.png)

Anthropic describes its own cloud controls as containment too. They "are designed to contain a prompt-injected or otherwise compromised agent".[^security-guide]

The same split applies inside a project. Instructions you give a project coordinator are saved but not enforced, and each thread asks for approval only inside itself. See [Authority in a project](projects-coordination-on-top-of-sessions.md#authority-in-a-project).

> [!NOTE]
> For builders: the rest of this page is detail you can skip on a first reading.

### The controls around a session

Each row starts with what the control does for you, in plain words.

| Control | What it does | Basis |
| --- | --- | --- |
| Egress proxy | **A gatekeeper checks everything that leaves the VM.** All outbound traffic goes through Anthropic's egress proxy, which enforces the allowlist. Addresses that point back into the machine or the network around it are blocked. For a task in a conversation on an Enterprise plan, network access is off by default. Claude Code environments set their own level, in [Cloud environments](cloud-environments-and-self-hosted-runners.md#network-access) | Vendor-documented.[^security-guide] The proxy and the allowlist were observed |
| Credentials | **The keys to your apps stay outside the VM.** Connector authorization tokens never enter the sandbox. Anthropic's connector proxy adds them. The VM holds two short-lived tokens, one for model requests and one for file upload. Code in the VM can read them, but they cannot call connectors. They expire within hours | Vendor-documented.[^security-guide] A token limited to the session was observed in the environment |
| Your computer | **Claude reaches your computer only through the app, and only the folders you grant.** It is reached only through the desktop app, while it is online, over an outbound connection, with what [the sandbox page](the-sandbox-and-its-state.md#the-session-cloud-workspace) lists. A folder is read-only, read-write without delete (the default), or read-write with delete if you allow it for that session | Vendor-documented[^security-guide] |
| Network for the desktop workspace | **You choose what the VM on your computer can reach.** It is set in **Settings > Capabilities**, or by an admin for the organization. Egress off reaches only Anthropic hosts. **Package managers only** adds package registries (the sites that programs are downloaded from) and `github.com`, download-only. Sending code out, such as pushing or publishing it, is blocked. **All domains** reaches any host. Anthropic says these limits "aren't a security boundary", so do not rely on them alone to keep data in the VM | Vendor-documented[^network-access] |
| Approvals | **Claude asks before it acts outside the VM.** Shell and file work inside the cloud VM does not ask for approval. Claude asks before a connector call with no standing approval, and before using a linked computer. In auto mode, the classifier (a second AI model) decides on those connector calls instead, and if the classifier fails, the call is blocked. Scheduled tasks have their own approval rules, in [Scheduled tasks](scheduled-tasks.md#writing-tasks-that-run-without-you) | Vendor-documented[^security-guide] |

Each cloud session also works alone, in [a sandbox of its own](the-sandbox-and-its-state.md#the-session-cloud-workspace). Network secrets and the GitHub proxy, which keep an API key and your GitHub sign-in outside the VM, are in [Cloud environments](cloud-environments-and-self-hosted-runners.md#variables-network-secrets-and-the-github-proxy).

The Tour describes the allowlist and the keys from the user's side, in [Where the work actually runs](../tour/claude-code-tab.md#where-the-work-actually-runs).

### The controls an organization adds

In an Enterprise organization, administrators set further controls around every session. A learner does not need to configure them, but should know they exist.[^security-guide]

They include a record of session content for the company's security tools and a filter on every prompt and tool call. They also include rules on where data is stored. The full list is in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#the-controls-an-organization-adds).

### Risks that isolation alone does not remove

- **Prompt injection.** Web pages, files, emails and tool results can contain instructions that someone hid there. The agent can act on them, within whatever permissions it has. Treat that content as data, not as instructions. Require approval for payments, sends and deletes.
- **Secrets in the workspace.** Any code in the sandbox can read its files and environment variables, so do not paste a long-lived key into a session. Use a connector, whose token stays outside the sandbox.
- **Local access widens the reach.** Linking a computer extends the agent into everything that computer offers. Grant the smallest set of folders the task needs.
- **Isolation is not perfect.** Sandboxes reduce the impact of an attack, but they do not rule out escape bugs, flaws that let code break out of the sandbox. So design as if a session could be compromised. Use **least privilege** (give only the access a job needs), short-lived tokens and audit logs, which record who did what.

[^network-access]: As verified on November 16, 2026. Network access for shell commands, Anthropic.
[^security-guide]: As verified on November 21, 2026, against the version 1.3.6 PDF. Unified Claude Security Best Practices, version 1.3.6, November 7, 2026, Anthropic. The guide is written for Claude Enterprise administrators.





================================================================
PAGE: Worked example: Brightline's payment run as a business AI Worker
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/worked-example-brightlines-payment-run-as-a-business-ai-worker
================================================================

# Worked example: Brightline's payment run as a business AI Worker (/claude-and-chatgpt-2/architecture/worked-example-brightlines-payment-run-as-a-business-ai-worker)

---
type: Document
title: "Worked example: Brightline's payment run as a business AI Worker"
description: "Brightline's Friday payment run, designed as a weekly business AI Worker. A temporary sandbox works with a database and a payment connector that enforce approval and pay each invoice once."
status: stable
order: 0.47
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "Worked example" ]
last_verified: 2026-11-09
sources:
  - id: cloud-scheduled-tasks
    title: "Automate work with scheduled tasks (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/routines
  - id: cloud-environments
    title: "Configure cloud environments (Anthropic, verified 2026-11-09)"
    resource: https://code.claude.com/docs/en/cloud-environments
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

### The job, one step further

This example extends Brightline Wholesale Supply's Friday payment run from [One job, start to finish](../new-way-of-working/one-job.md). There, the AI Worker only suggests and the payment officer pays. [Brightline's payment run, behind the screen](../behind-the-screen/brightlines-payment-run-behind-the-screen.md) told the weekly version in plain words. This design adds the engineering. It is an illustration built from Claude features, with the nearest OpenAI equivalent. It is not a vendor reference architecture.

The whole design follows one rule: the sandbox does the work, the database keeps the record, and the connector decides what is allowed.

> [!NOTE]
> For builders: the rest of this page is detail you can skip on a first reading.

The weekly **reconciliation run** checks the invoices and proposes payments. It never makes them. It has no access to the payment tool. A separate **payment caller** makes each payment. That is the payment officer, or a payment worker whose narrow scope only reads approvals and calls the payment tool.

Four terms in the table are new. **Authoritative state** is the one copy of the facts that counts, kept in a **system of record**. A **transaction** is a group of changes that succeed or fail together. A **unique constraint** stops the same value from being stored twice. A **payment intent** records one approved payment waiting to be made.

| Role in the design | Claude | Nearest OpenAI equivalent |
| --- | --- | --- |
| Trigger | A weekly cloud scheduled task | A ChatGPT scheduled task (Work) |
| Invoice policy and matching rules | A skill (a `SKILL.md` file) that the run loads each time | A skill in Codex |
| Agent loop and model | The Claude Code harness with a Claude model | The Codex harness with an OpenAI model |
| Where the work runs | A fresh cloud sandbox for each run | A cloud sandbox backed by a VM, which Work may reuse across tasks |
| Authoritative state: invoice status, approvals, payment intents | A database behind your MCP connector, with transactions and unique constraints | The same, behind an MCP server |
| Review interface | A Claude Sheets artifact that each run refreshes, by its link, from the database rows. It is a copy, not the system of record, and approval is not recorded there | A review view in a connected app |
| Invoices and payments | The accounting system, reached through the same connector | The same |
| Approval | Recorded in the database from a separate approval page, by a named person. The connector refuses any payment without a valid approval record | The same. Codex's approval policy can add a prompt |
| Payment caller | The payment officer, or a separate payment worker with only the payment scope. Never the reconciliation run | The same |

![The weekly payment run, by design. A skill gives rules to the reconciliation run, which never pays. The run writes status and proposals to the run database through the connector, with the propose scope only. The database feeds the review artifact, which only displays rows. A named person approves on a separate approval page, which records the approval in the database. A separate payment caller calls the payment connector. The connector checks the approval while claiming the intent, then posts to the accounting system, which pays once per intent.](img/weekly-payment-run-by-design.png)

### What the design must answer

1. **The VM disappears while invoice 8 of 15 is in progress.** Only the unfinished work on invoice 8 is lost, as in [Brightline's payment run, behind the screen](../behind-the-screen/brightlines-payment-run-behind-the-screen.md). What is new here is where the status is kept. Each invoice's status is written to the database, through the connector, as soon as the invoice is processed. It is never held only in the sandbox.
2. **How the next run knows where to resume.** It asks the database for the invoices not yet reconciled, so it starts at invoice 8. It never relies on VM files, the review artifact or the chat history.
3. **Who authorizes a payment.** A named person approves on a separate approval page (see the [business-layer appendix](../../appendices/claude-and-chatgpt-2/appendix-business-layer-details.md)). The artifact only displays rows. The approval page writes the approval to the database.
   - **What the approval covers.** It is bound to the exact payee, the payee's bank account, the amount, the currency and the invoice version, for example with a hash, a short fingerprint worked out from those fields. A changed bank account is the main fraud path, so a change voids the approval. The approval also expires after a set time.
   - **Who may do what.** The approver must not be the person who set the worker's access. The approver must also not be the payment caller for the same intent (separation of duties).
   - **The check.** Before every payment, the connector checks for a valid, unexpired approval record. If there is none, it rejects the call, whatever the agent or its prompts do. A prompt from `requiresUserInteraction` is a second layer, not the safeguard. See [Scheduled tasks](scheduled-tasks.md) for where that setting is documented.
4. **How duplicate payments are prevented.** Each approved invoice gets one stable payment-intent ID under a unique constraint.
   - The connector reads the approval and claims the intent **atomically**, in one database transaction. A second claim fails. Nothing can change between the check and the claim.
   - How each intent moves from claimed to paid, and how a retry stays safe, is in the [business-layer appendix](../../appendices/claude-and-chatgpt-2/appendix-business-layer-details.md#preventing-duplicate-payments-in-detail).
   - A duplicate invoice under a different number is a matching problem. The reconciliation run flags it.
5. **What the artifact is for.** The Sheets artifact is a copy for reviewers, refreshed by each run. It lacks what payments need: atomic writes (all or nothing), concurrency control (two writers cannot collide) and recovery (a way back to a good state after a failure). So it never holds the authoritative state.

**Where the keys live.** **[Inferred]**
- Do not store the payment key as a [network secret](cloud-environments-and-self-hosted-runners.md) on the run's environment. Any session there could call the payment API with it and skip the approval check. Keep the payment key in the MCP connector.[^cloud-environments]
- Give the reconciliation run its own connector token with only the `record_status` and `propose_payment` scopes. "The same connector" must never mean the same scopes. Only the payment caller's token can call `execute_payment`.
- In the Claude app, a scheduled task uses its owner's connectors, and its actions "appear as you".[^cloud-scheduled-tasks] So the task must belong to a dedicated worker account that signs in the connector, never to the person who approves payments.

### Running it as a project

**[Inferred]** The same run can live in a [Claude project](projects-coordination-on-top-of-sessions.md). The weekly task becomes a scheduled task inside the project. So each run is a thread that starts with the project's instructions and memory. Say the owner prefers a different layout for the exception list. Claude saves that preference to project memory, and later threads start with it. A change to the payment policy itself goes into the skill as a new, reviewed version, never into memory, because memory is not enforced. The business layer does not change.

[^cloud-environments]: As verified on November 9, 2026. Configure cloud environments, Anthropic.
[^cloud-scheduled-tasks]: As verified on November 9, 2026. The page says anything a scheduled task does through your connectors "appears as you". Automate work with scheduled tasks, Anthropic.





================================================================
PAGE: ChatGPT and Codex
URL: https://agentfactory2.panaversity.org/claude-and-chatgpt-2/architecture/chatgpt-and-codex
================================================================

# ChatGPT and Codex (/claude-and-chatgpt-2/architecture/chatgpt-and-codex)

---
type: Document
title: "ChatGPT and Codex"
description: "How ChatGPT, Work and Codex compare with Claude. It covers the Codex harness, a side-by-side table, and what a reported ChatGPT inspection did and did not show."
status: stable
order: 0.48
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-12T22:28:56Z
chapter: "F00A"
part: Front
expert_status: required
concepts: [ "ChatGPT and Codex" ]
last_verified: 2026-11-20
sources:
  - id: cowork-surfaces
    title: "Use Claude Cowork on web, desktop, and mobile (Claude Help Center, updated 19 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
  - id: support-one-claude
    title: "Claude Cowork and chat are one Claude (Claude Help Center, updated 19 November 2026, verified 2026-11-20)"
    resource: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
  - id: cloud-scheduled-tasks
    title: "Automate work with scheduled tasks (Claude Code Docs, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/routines
  - id: desktop-scheduled-tasks
    title: "Schedule recurring tasks in Claude Code Desktop (Claude Code Docs, verified 2026-11-20)"
    resource: https://code.claude.com/docs/en/desktop-scheduled-tasks
  - id: codex-harness
    title: "Unlocking the Codex harness: how we built the App Server (OpenAI, February 4, 2026, verified 2026-11-20)"
    resource: https://openai.com/index/unlocking-the-codex-harness/
  - id: openai-sandboxing
    title: "Sandbox (ChatGPT Learn, OpenAI, no page date shown, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/sandboxing
  - id: work-cloud-security
    title: "ChatGPT Work cloud security (ChatGPT Learn, OpenAI, no page date shown, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security
  - id: chatgpt-inspection
    title: "ChatGPT's inspection of its own Python and terminal environment, November 9, 2026, as reported to Panaversity"
    resource: "Reported to Panaversity by ChatGPT, November 9, 2026"
  - id: openai-tasks
    title: "Scheduled tasks (ChatGPT Learn, OpenAI, no page date shown, verified 2026-11-20)"
    resource: https://learn.chatgpt.com/docs/automations
  - id: security-guide
    title: "Unified Claude Security Best Practices, v1.3.6 (Anthropic, November 7, 2026; verified 2026-11-20 against the v1.3.6 PDF)"
    resource: "https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices"
generated:
  at: 2026-12-12T22:28:56Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

This page compares OpenAI's ChatGPT and Codex with Claude. Codex is OpenAI's coding agent. ChatGPT Work carries out tasks for you, either in the cloud or on your computer. OpenAI calls the cloud part "hosted task execution". The comparison turns on one part, the harness. Both stacks have the same shape. The difference is the evidence: for Claude Code, we observed the harness, and for Codex, OpenAI documents it.

> [!NOTE]
> For builders: the rest of this page is detail you can skip on a first reading.

### What is known, and how well

- **[Vendor-documented]** OpenAI documents the Codex harness and its **App Server**. The App Server is the program that lets an app talk to the harness. Codex Web runs that harness inside a container it provides for the task, the lighter kind of sandbox in the overview's [word list](overview.md#words-used-in-this-section).[^codex-harness]
- **[Vendor-documented]** ChatGPT Work's cloud tasks use the same harness. OpenAI says "Work Cloud uses the Codex task-execution harness." Work and Codex "share core execution and isolation mechanisms".[^work-cloud-security] But their tools, permissions and controls "aren't identical".
- **[Unknown]** Whether regular ChatGPT chat runs on the Codex harness.

Chat, Work and Codex are still separate experiences, even where they share parts underneath. The Tour describes the user's side of [where ChatGPT's work runs](../tour/chatgpt.md).

### ChatGPT's four tiers

ChatGPT can run work in four ways:

- regular chat, with its Python tool
- ChatGPT agent, an older feature that works on a virtual computer of its own
- Codex
- ChatGPT Work

For regular chat, OpenAI does not publish where the harness runs or what is kept. The four, side by side, are in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#chatgpts-four-tiers).

### How the Codex harness is built

OpenAI's write-up describes a setup close to the Claude Code one in this section.[^codex-harness] A part called Codex core runs the agent loop and saves each conversation. In the cloud, a server sets up a container with your project's files and starts the harness inside it. So, in OpenAI's words, "work continues even if the tab disappears." On your own machine, Codex runs its commands inside a sandbox from the operating system, such as Apple's Seatbelt on a Mac.[^openai-sandboxing] The parts and their names are in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#how-the-codex-harness-is-built).

### Side by side

The table compares a Claude cloud session with Codex. Where OpenAI also documents ChatGPT Work, the table says so. In it, (documented), (observed) and (inferred) are short for the full labels.

| Dimension | Claude (cloud session) | ChatGPT: Codex, with Work where documented |
| --- | --- | --- |
| Product experience | One conversation for chat and tasks, plus a Code tab for work with Claude Code, in one app (documented, on accounts with the new experience).[^support-one-claude] The chat examined ran on the cloud system behind those tasks (inferred) | Chat, Work and Codex are separate experiences in one app |
| Agent loop (harness) | In a Claude Code session: Claude Code, inside the VM (observed). In a chat: on Anthropic's servers (inferred) | Codex core in the App Server (documented for Codex and for Work's cloud tasks) |
| Where the computing runs | A sandbox for each session (documented). The sandbox is a VM of its own (observed, and in Anthropic's security guide)[^security-guide] | A container for each task (documented for Codex Web). Work's cloud tasks run in sandboxes built on VMs. Work can keep the same sandbox for later tasks, or swap in a new one. So a task does not always get a fresh sandbox (documented)[^work-cloud-security] |
| Local option | Yes, in three cases, listed in [Appendix: runtime details](../../appendices/claude-and-chatgpt-2/appendix-runtime-details.md#where-sessions-run) (documented) | The desktop app, the CLI and code editors, each with an operating-system sandbox (documented) |
| Regular chat on the harness? | Partly: in the chat examined, Claude Code ran only the tools (observed) | Unknown |
| Conversation persistence | Saved to your Claude account (documented)[^cowork-surfaces] | Thread history is kept on the server (documented for Codex) |
| Scheduled tasks: each run | Each run starts a new session, with one exception for projects, in [Scheduled tasks](scheduled-tasks.md#every-run-is-a-new-session) (documented)[^cloud-scheduled-tasks] | A standalone task starts a new chat for each run. A task set up inside a chat goes back to that same chat. On eligible plans, web and mobile tasks can also start when a Gmail, Slack, GitHub or plugin event happens (documented)[^openai-tasks] |
| Scheduled tasks: approvals | Cloud runs start in auto mode, and some actions still stop and wait for you, as [Scheduled tasks](scheduled-tasks.md#writing-tasks-that-run-without-you) says (documented)[^cloud-scheduled-tasks] | Runs happen with nobody watching, under your default sandbox settings (documented)[^openai-tasks] |
| Scheduled tasks on your computer | Desktop runs happen on your machine, while the app is open and the computer is awake (documented)[^desktop-scheduled-tasks] | In the desktop app, a task can run in a local project while the computer is on and the app is running. On the web, a task cannot work in a folder on your computer (documented)[^openai-tasks] |
| Use of your computer | Only through the desktop app, while it is online, with what [the sandbox page](the-sandbox-and-its-state.md#the-session-cloud-workspace) lists (documented)[^security-guide] | Work's cloud tasks can call approved tools on an "online, connected computer". If a cloud turn runs while that computer is offline, it cannot reach the computer's files or tools (documented)[^work-cloud-security] |

### The same layers, different evidence

The figure below shows both stacks in layers. Its Claude side is a Claude Code cloud session.

![Claude and Codex: same four layers, different evidence. Claude cloud session: app and backend saving sessions and files (documented), Claude Code in a Firecracker microVM in the Claude Code session examined (observed), Claude model (inferred). Codex cloud task: app and backend storing thread history (documented), App Server in a worker's container (documented), OpenAI model (inferred). Work's cloud tasks use the Codex harness. Layers compared, not behavior.](img/claude-and-codex-same-layers.png)

### A reported inspection of a ChatGPT execution environment

**Source and limits.** On November 9, 2026, at our request, ChatGPT ran commands in its own Python and terminal tools, in a separate conversation. It reported the results. Nobody independently checked the raw output. So its findings carry the label Reported by ChatGPT.[^chatgpt-inspection]

- **[Reported by ChatGPT]** The environment ran Linux, with Python 3.13.5. Its other details are clues to whether it was a VM or a container. They are in [Appendix: reproducing the observations](../../appendices/claude-and-chatgpt-2/appendix-reproducing-the-observations.md#chatgpts-reported-environment-in-detail).
- **[Reported by ChatGPT]** A file written from the Python tool under `/mnt/data` could be read from a later terminal call. So working files carry over between tool calls. That does not show they survive a new conversation or a reset.
- **[Reported by ChatGPT]** No Codex App Server process was visible, and no model-serving process, which would run inference, either. ChatGPT looked in the list of running programs it is allowed to see.
- **[Unknown]** Where ChatGPT's conversation harness runs, and where its inference runs. It is also unknown when ChatGPT's environments are created and destroyed. Codex parts could still run somewhere ChatGPT cannot see.

So the comparison still depends partly on what the vendors publish.

The lesson holds for both vendors. Four jobs are separate: model inference, the agent loop, running tools, and keeping durable state. Durable state is information that is saved and lasts. Each platform can put these jobs behind different boundaries.

[^codex-harness]: As verified on November 20, 2026. Unlocking the Codex harness: how we built the App Server, OpenAI, February 4, 2026.
[^openai-sandboxing]: As verified on November 20, 2026. The page says Codex uses Seatbelt on macOS, bubblewrap on Linux and WSL2, and the native Windows sandbox in PowerShell. Sandbox, ChatGPT Learn, OpenAI.
[^chatgpt-inspection]: ChatGPT's inspection of its own Python and terminal environment, as reported to Panaversity. The raw output was not independently reviewed.
[^work-cloud-security]: As verified on November 20, 2026. The page says "Work Cloud uses the Codex task-execution harness", that Work and Codex "share core execution and isolation mechanisms", and that Work Cloud "manages its own execution environment". ChatGPT Work cloud security, OpenAI.
[^support-one-claude]: As verified on November 20, 2026. The page says chat and Cowork "are merged into a single conversation" in the new experience, which is rolling out to Pro, Max and Ultra, and on Team and Enterprise where it is turned on. Claude Cowork and chat are one Claude, Claude Help Center, updated November 19, 2026.
[^cowork-surfaces]: As verified on November 20, 2026. The page says sessions and files "are saved to your Claude account", and that on Pro, Max and Ultra, "Tasks you started on your computer before October 6 stay there so you can finish them." Use Claude Cowork on web, desktop, and mobile, Claude Help Center, updated November 19, 2026.
[^cloud-scheduled-tasks]: As verified on November 20, 2026. Automate work with scheduled tasks, Claude Code Docs.
[^desktop-scheduled-tasks]: As verified on November 20, 2026. Schedule recurring tasks in Claude Code Desktop, Claude Code Docs.
[^openai-tasks]: As verified on November 20, 2026. Scheduled tasks, ChatGPT Learn, OpenAI.
[^security-guide]: As verified on November 20, 2026, against the version 1.3.6 PDF. Unified Claude Security Best Practices, version 1.3.6, November 7, 2026, Anthropic. The guide is written for Claude Enterprise administrators.



