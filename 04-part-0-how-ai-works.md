# The AI Agent Factory v2 — Part 0. How AI Works

32 pages, extracted 2026-12-18 from the official full-text feed (llms-full.txt). Each page begins with PAGE: and URL:.



================================================================
PAGE: Part 0. How AI Works
URL: https://agentfactory2.panaversity.org/how-ai-works/overview
================================================================

# Part 0. How AI Works (/how-ai-works/overview)

---
type: Document
title: "Part 0. How AI Works"
description: "What Part 0 teaches about how AI works and the skills to work with it, and who can skip it."
status: stable
order: 10
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-11T14:40:41Z
part: "0"
expert_status: null
objectives: []
word_budget: null
prerequisites: [ "F2" ]
build_step: null
artifact: null
field_guides: []
delta_entries: []
concepts: []
chapters: [ "A", "C", "D" ]
running_project: "The AP Worker at Brightline Wholesale Supply"
alignment:
  anthropic: "Supporting coverage of CCAO-F Domains 1, 2, 3, 4 and 6, and the first introduction to CCDV-F D5.S1"
  openai_competencies: [ OAI.1.1, OAI.1.2, OAI.1.5 ]
next_exam: "PCAO-F, after Part II"
last_verified: null
sources:
  - id: anthropic-ccao-f-guide
    title: "Claude Certified Associate: Foundations Exam Guide, version 1.1 (Anthropic, effective December 7, 2026, verified 2026-11-19)"
    resource: https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946609/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf
generated:
  at: 2026-12-11T14:40:41Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

> [!NOTE]
> **You are here: Part 0. How AI Works**
>
> | Journey | Where you are |
> | --- | --- |
> | Capability | In Claude and ChatGPT 2.0 you used both apps on real jobs. This part explains the machine inside them and names the four skills you need, so the rest of the book makes sense. |
> | Certification | Both exams of PCAO-F, Panaversity's certification, test this part. [Appendix C](../appendices/exams/associate-foundations/overview.md#the-pcao-f-exams) describes them. |
> | Economic | You can explain to a colleague why AI sometimes sounds right and is wrong, and what a fluent user does about it. Everyone who earns from AI work needs that first. |
>
> - Portfolio artifacts: four short pieces of work, one from each chapter.
> - Who reads it: every route. It is optional only on the leader route.
> - Bootcamp: steps 1, 2, 11 and 12 of [The CCAO-F Bootcamp](https://github.com/panaversity/learn-ai-at-work) practise Chapters 0.1 to 0.4, one step for each chapter. Chapters 0.1 and 0.2 come first in the bootcamp, before its first whole job, and step 12 ends with the Basic Concepts sample exam. [Why a bootcamp?](../how-to-use-this-book.md#practise-in-a-bootcamp)
> - Before you start: [Claude and ChatGPT 2.0](../claude-and-chatgpt-2/overview.md) and the opening pages, especially [How to Use This Book](../how-to-use-this-book.md).
> - What comes next: Part I shows how AI went from answering questions in a chat to taking on whole tasks, like a worker you manage. Part II teaches each of Chapter 0.3's four skills in depth.

## What this part is about

Why can AI now take on whole tasks, like a worker? Part 0 answers that by showing what happens inside the apps while they work. It is written for everyone, and you need no technical background. It has four chapters, numbered 0.1 to 0.4.

Chapters 0.1 and 0.2 explain the machine and the language it reads and writes. Chapters 0.3 and 0.4 cover the human side, the skills and the judgment that working with it takes.

## Who can skip it

Only readers on the leader route who can already explain why AI sometimes sounds right and is wrong, and what to do about it. They start with [Part I](../ai-worker-paradigm/overview.md). Everyone else starts with [Chapter 0.1](what-ai-actually-is/overview.md).

## The four chapters

Each chapter has a hands-on lab and one piece of work for you to keep. The labs for all four chapters use Brightline Wholesale Supply, the company you met in [One job, start to finish](../claude-and-chatgpt-2/new-way-of-working/one-job.md). Its work of recording, checking and paying suppliers' invoices is called accounts payable (AP).

| Chapter | What it teaches | What you make |
| --- | --- | --- |
| 0.1 [What AI Actually Is](what-ai-actually-is/overview.md) | What happens behind the AI text box. For example, AI predicts text instead of looking facts up, and nothing in it checks the truth. | AI field notes: a table of what each test showed, and where each answer came from |
| 0.2 [Markdown: The Language AI Reads and Writes](markdown/overview.md) | The AI writes markdown's marks, and the app turns them into headings and lists. You learn why the shape helps AI, and why a neat page is only as right as its lines. | A markdown page of Brightline's AP notes, each rule checked against its policy line |
| 0.3 [AI Fluency: The 4Ds](ai-fluency/overview.md) | Four skills for working with AI well: Delegation, Description, Discernment and Diligence, the 4Ds. They come from the AI Fluency Framework, by Rick Dakan and Joseph Feller with Anthropic. | A 4D plan for one Brightline AP task |
| 0.4 [Critical Thinking and Judgment in the AI Era](critical-thinking/overview.md) | Why judgment became the core skill once AI writes the first draft, and the checkpoint habit that keeps it. | A Brightline decision note: the recommendation, its evidence and assumptions, what would change it, and who decides |

## How Part 0 connects to Parts I and II

Part 0 gives you the ideas that Parts I and II build on.

- Chapter 0.1's last group of ideas shows how AI can use tools and work in steps. [Chapter 1](../ai-worker-paradigm/from-chatbots-to-ai-workers/overview.md), which opens Part I, starts from that idea.
- Chapter 0.3 ends with a map. For each of the 4Ds, it names the chapters in Part II that teach it in more depth.
- Anthropic's CCAO-F exam guide says the four Ds of [Chapter 0.3](ai-fluency/overview.md) underpin the objectives in every domain of the exam.[^anthropic-ccao-f-guide]

[^anthropic-ccao-f-guide]: Claude Certified Associate: Foundations Exam Guide, version 1.1, Anthropic, effective December 7, 2026.





================================================================
PAGE: Chapter 0.1. What AI Actually Is
URL: https://agentfactory2.panaversity.org/how-ai-works/what-ai-actually-is/overview
================================================================

# Chapter 0.1. What AI Actually Is (/how-ai-works/what-ai-actually-is/overview)

---
type: Document
title: "Chapter 0.1. What AI Actually Is"
description: "What a model works from when it answers you: what it learned in training and the context window built for each reply, and why that explains memory, sure-sounding guesses, tokens and tools."
status: stable
order: 11
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-30T06:34:50Z
chapter: "0.1"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
objectives:
  - { id: CCAO-F.D2.O2, label: supporting } # Hallucination detection and verification. Primary: Chapter 6. Here: ideas 3 and 6
  - { id: CCAO-F.D3.O2, label: supporting } # Model and effort selection. Primary: Chapter 2. Here: 0.1.4
  - { id: CCAO-F.D3.O3, label: supporting } # Context and memory management. Primary: Chapter 8. Here: idea 5 shows the limit, not the four moves
  - { id: OAI.1.2, label: supporting } # Choose a model and reasoning effort. Primary: Chapter 2. Here: idea 9 and 0.1.4
  - { id: CCDV-F.D5.S1, label: supporting } # LLM fundamentals and model options. Introduced here, primary Chapter 29. Here: ideas 1, 2 and 4
word_budget: 4000
prerequisites: [ "F2" ]
artifact: "AI field notes: a table of what each test showed, and where each answer came from"
lab_data: "https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-lab-ch0-1.zip"
delta_entries: [] # D-001 and D-004 are planned. Their notes are proposed in the README, not approved
concepts: [ "0.1.1", "0.1.2", "0.1.3", "0.1.4", "0.1.5" ]
last_verified: 2026-10-16
generated:
  at: 2026-11-30T06:34:50Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

## The point

When you ask an AI chat a question, where does its answer come from, and can you trust it?

Ask it a question, and a tidy, sure answer comes back. Open yesterday's chat, and it carries on where you left off. Neither is quite what it seems. The app is what you see and type into. Inside it is a model, the trained engine that writes each reply. It was trained once, before you ever used it, and nothing you type changes it. Every answer comes from two places: what the model learned in training, and the text the app puts in front of it for this one reply, called the context window. That is not a window on your screen. It is all the text the model can see for this reply.

![The app around the model: remembering, fetching and acting belong to the app, and the model only predicts. A large box is labeled "The app, for example Claude or ChatGPT". On its left, under "It keeps", are four cards: "Your chats, stored in your account", "Saved memory, notes about you, if it is on", "Projects and files, what you uploaded" and "Standing instructions, the system prompt". In the middle, a dashed box reads "The context window for this one reply, built by the app from what it keeps, what it fetched and your new message". An arrow leads down from it to a dark box, "The model, frozen weights: reads the window, predicts the next words", and another arrow leads down to "The reply, which the app shows you and stores with the chat". On the right, under "It can do", are four cards: "Web search, fetches pages into the window", "Run code, calculates outside the model", "Connectors, reach your email, drive or other apps" and "Memory search, finds past chats, on plans that offer it". A banner reads: "Remembering, fetching and acting belong to the app. The model only predicts."](img/app-around-model.png)

*Figure 0.1.1. The app keeps, fetches and acts. The model inside it only predicts from the context window.*

[Behind the Screen](../../claude-and-chatgpt-2/behind-the-screen/overview.md) called the model a consultant with no memory. This chapter shows why it forgets, and what remembers instead.

After this chapter you can look at any answer and say which of the two it came from. You can explain why a new chat forgets you, and what really remembers you when a chat seems to. You can say why a sure answer can still be a guess, and why the check is yours, not the AI's. And you can see how the same model, given tools, carries out work in steps. That is where Part I begins. Four properties then sum the chapter up, so you can name what went wrong in an answer and choose the fix.

## Why it matters

On Monday you ask an AI chat about Brightline Wholesale Supply, the book's example company. Does a $7,800 invoice from Midwest Packaging need the controller's approval? The answer comes back at once, calm and sure. Approval is needed only for invoices over $10,000, it says, so this one can be paid. It is wrong. Brightline's accounts payable policy, version 3, approved on September 1 by Dave, the controller, sets the limit at $5,000. If you had trusted the answer, the invoice would have been paid without Dave's approval. The AI had never seen that policy. It gave the limit that sounds right, and nothing inside it checked.

So you attach the policy and ask again. This time the answer is right, and it quotes the policy's line. On Tuesday you open a new chat and ask once more. The answer is back to $10,000. The AI did not forget the policy overnight, because it never learned it. Monday's chat had the policy in front of it. Tuesday's new chat did not.

Maria, Brightline's office manager in the [Preface](../../preface.md), lost $4,850 in the same way. Each new chat saw only its own batch of invoices, so nothing compared the two batches, and one invoice was paid twice.

Neither mistake was about how clever the AI was. Both came from not knowing what it was working from. This chapter teaches you to ask that of every answer: did it come from training, or from the context window?





================================================================
PAGE: 0.1.1 The machine
URL: https://agentfactory2.panaversity.org/how-ai-works/what-ai-actually-is/the-machine
================================================================

# 0.1.1 The machine (/how-ai-works/what-ai-actually-is/the-machine)

---
type: Document
title: "0.1.1 The machine"
description: "What an AI chat does when you press send, the only two things it works from, and why nothing inside it checks an answer."
status: stable
order: 11.1
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-11T14:40:41Z
chapter: "0.1"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.1.1" ]
last_verified: 2026-10-16

sources:
  - id: v1-what-ai-actually-is
    resource: https://agentfactory1.panaversity.org/docs/what-ai-actually-is-crash-course
    title: "What AI Actually Is: A Crash Course (Panaversity, first edition, read in full 2026-10-16)"
  - id: hf-text-generation
    resource: https://huggingface.co/docs/transformers/en/llm_tutorial
    title: "Text generation (Hugging Face Transformers documentation, read 2026-11-29)"
  - id: hf-generation-strategies
    resource: https://huggingface.co/docs/transformers/en/generation_strategies
    title: "Generation strategies (Hugging Face Transformers documentation, read 2026-11-29)"
  - id: meta-llama-3
    resource: https://ai.meta.com/blog/meta-llama-3/
    title: "Introducing Meta Llama 3 (Meta AI, 18 April 2024, read 2026-11-30)"
  - id: deepseek-r1
    resource: https://arxiv.org/abs/2501.12948
    title: "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (DeepSeek-AI, arXiv 2501.12948, Nature 645, 2025, read 2026-11-30)"
  - id: academy-character
    resource: https://academy.claude.com/courses/ai-capabilities-and-limitations/how-ai-gets-its-character
    title: "How AI gets its character, in AI capabilities and limitations (Claude Academy, read 2026-11-30)"
  - id: anthropic-models-overview
    resource: https://platform.claude.com/docs/en/about-claude/models/overview
    title: "Models overview (Claude Platform Docs, read 2026-11-30)"
  - id: sbp-oct-2026
    resource: https://www.sbp.org.pk/assets/documents/press-release/PR-26-Oct-2026.pdf
    title: "Monetary Policy Statement, State Bank of Pakistan, 26 October 2026 (read 2026-11-30)"
  - id: anthropic-training-data
    resource: https://support.claude.com/en/articles/8114494-how-up-to-date-is-claude-s-training-data
    title: "How up-to-date is Claude's training data? (Claude Help Center, read 2026-11-30)"
  - id: anthropic-messages-api
    resource: https://platform.claude.com/docs/en/build-with-claude/working-with-messages
    title: "Using the Messages API (Claude Platform Docs, read 2026-11-30)"
  - id: anthropic-memory
    resource: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context
    title: "Use Claude's chat search and memory to build on previous context (Claude Help Center, read 2026-11-30)"
  - id: wei-emergent
    resource: https://arxiv.org/abs/2206.07682
    title: "Emergent Abilities of Large Language Models (Wei and others, Transactions on Machine Learning Research, 2022, read 2026-12-11)"
  - id: schaeffer-mirage
    resource: https://arxiv.org/abs/2304.15004
    title: "Are Emergent Abilities of Large Language Models a Mirage? (Schaeffer, Miranda and Koyejo, Stanford, NeurIPS 2023, read 2026-12-11)"
  - id: openai-why-hallucinate
    resource: https://openai.com/index/why-language-models-hallucinate/
    title: "Why language models hallucinate (OpenAI, 5 September 2025, read 2026-11-30)"
  - id: anthropic-reduce-hallucinations
    resource: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations
    title: "Reduce hallucinations (Claude Platform Docs, read 2026-11-30)"
  - id: register-deloitte
    resource: https://www.theregister.com/2025/10/06/deloitte_ai_report_australia/
    title: "Deloitte refunds Aussie gov after AI fabrications slip into $440K welfare report (The Register, 6 October 2025, read 2026-11-30)"
generated:
  at: 2026-12-11T14:40:41Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A friend starts to sing "Happy birthday to", and you know the next word is "you". You did not look it up. You continued a pattern you learned long ago. Now try to finish a line from a song you have never heard. You still think of a word that fits. It sounds just as right, but it is a guess.

**What you will learn.** The answers to these questions, among others:

- Does the AI look facts up, and why does the same question get a different answer?
- How was the model made, and why can't it learn from you as you talk?
- Why can a bigger model do things a smaller one couldn't?
- Why did yesterday's chat seem to remember you?
- What is a hallucination, and why does the model guess instead of saying "I don't know"?

You try them in [Lab 0.1](lab.md), Steps 1, 2 and 5.

**Why it matters.** The same tidy answer can come from a fact or from a guess. When you know what the AI works from, you know which one to suspect and what to look at.

## Prediction, not lookup

Every AI chat has a **model** inside it. The model is the trained engine that turns the text in front of it into a reply. A **large language model (LLM)** is the kind of model inside today's AI chats. Each word of the name tells you something:

- *Large:* what it learned is stored as billions of numbers, learned from trillions of small pieces of text, called tokens. Meta's Llama 3 models, for example, hold 8 billion or 70 billion of these numbers, learned from more than 15 trillion tokens.[^meta-llama-3]
- *Language:* it reads and writes language, cut into those tokens ([0.1.2](why-it-behaves.md)).
- *Model:* it is a trained engine that predicts the next piece of text. It does not look answers up.

When you send a message, the model does one thing. It continues the text in front of it with the most likely next pieces of text, one small piece at a time.

The model works from exactly two things. The first is what it learned in **training**, the long process that made it before it was released. What it learned is stored inside it as a huge set of numbers, called its **weights**. Here a weight is simply a number the model learned, not a weight you put on a scale. The second is the context window, everything the app puts in front of it for this one reply. Nothing else exists for the model.

### Does the AI look facts up?

No. It is natural to imagine a librarian who finds the fact in a huge book and reads it back, but that picture is wrong. A lookup points to a source. A prediction has no source to point to. Ask for the capital of France, and "Paris" comes back because those words appeared together very often in the text the model learned from. Ask about a small business it never read about, and a reply still comes back, the one that sounds most likely. When neither of its two sources holds the fact, the answer is a guess. So the more often a fact appeared in its training text, the more reliable the prediction. A rare topic gets a guess in the same fluent words.

Some apps also search the web, and a search does look things up. The model still only predicts, now from what the search put in its window, as [0.1.3](from-predictor-to-worker.md) shows.

### Why does the same question get a different answer each time?

The model does not pick one fixed next piece. It scores many likely pieces, then picks one of them, with some chance in each pick.[^v1-what-ai-actually-is] So the same question can come back in different words, or even with a different answer. A different answer does not mean the model changed its mind.

```yaml interactive="next-piece"
title: Watch it write, one piece at a time
intro: The model continues your text with a likely next piece. Press the button and watch it pick. Then pick again.
note: The chances here are made up to show the idea. A real model scores many thousands of pieces at every step.
prompts:
  - label: A pattern it has seen often
    text: Happy birthday to
    choices:
      - piece: you
        chance: 96
      - piece: me
        chance: 2
      - piece: your
        chance: 1
      - piece: everyone
        chance: 1
    lesson: One piece is far more likely than the rest, so it comes back almost every time. A pattern it saw often is a reliable prediction.
  - label: Something it never read about
    text: The best bakery on Elm Street is
    choices:
      - piece: Rosie's
        chance: 24
      - piece: Sweet Crumb
        chance: 21
      - piece: the
        chance: 20
      - piece: Golden Crust
        chance: 18
      - piece: Elm Street Bakery
        chance: 17
    lesson: Several pieces are about as likely, so the picks scatter. Each one sounds just as sure, but the answer is a guess.
```

### How does it write a whole reply?

One token at a time, in a loop. For each token, the model reads the whole window and scores the possible next tokens, as above. The pick with chance is called **sampling**.[^hf-generation-strategies] The pick is added to the end of the window, and the loop runs again on everything, now one token longer. The reply ends when the model picks a special end token.[^hf-text-generation]

```yaml interactive="token-loop"
title: Watch the loop write a reply
intro: "Your message is “Say hello to the team.” Each step runs one part of the loop. Press Play, or Next to go one step at a time."
note: The chances are made up to show the idea. A real model gives a chance to every token it knows.
message: Say hello to the team.
window: "instructions + the chat + “Say hello to the team.”"
end: "[end]"
repeat: repeat, until the pick is the end token
stages:
  - name: The window
    does: your message + the reply so far
    lead: Read.
    say: "The model reads the whole window: the instructions, the chat, your message, and the reply so far."
  - name: The model
    does: gives every token a chance
    lead: Predict.
    say: It gives a chance to every token it knows. Here are the top three.
  - name: Sampling
    does: picks one, weighted by chance
    lead: Sample.
    say: Sampling draws one token at random, weighted by the chances.
  - name: Feed back
    does: adds the pick to the window
    lead: Feed back.
    say: "{token} is added to the end of the window, and the loop starts again with everything before it."
stop:
  lead: Stop.
  say: The end token ends the loop. The app shows the reply, without the end token.
columns:
  reads: The window it reads
  chances: Chances for the next token
  picks: Sampling picks
runs:
  - reply: Hello, team!
    note: "Ask again, and sampling may draw “everyone” at pass 3."
    done: Press Ask again to run the same message once more.
    passes:
      - choices:
          - { token: Hello, chance: 62 }
          - { token: Hi, chance: 30 }
          - { token: Good, chance: 5 }
        pick: Hello
        sample: "It draws “Hello”, the most likely one."
      - choices:
          - { token: ",", chance: 58 }
          - { token: "!", chance: 31 }
          - { token: everyone, chance: 6 }
        pick: ","
        sample: "It draws “,”, the most likely one."
      - choices:
          - { token: everyone, chance: 52 }
          - { token: team, chance: 41 }
          - { token: all, chance: 4 }
        pick: team
        tag: not the top one
        sample: "It draws “team”, the second most likely. A likely token usually wins, but not always."
      - choices:
          - { token: "!", chance: 72 }
          - { token: ".", chance: 24 }
          - { token: and, chance: 2 }
        pick: "!"
        sample: "It draws “!”, the most likely one."
      - choices:
          - { token: "[end]", chance: 91 }
          - { token: Let, chance: 5 }
          - { token: I, chance: 2 }
        pick: "[end]"
        tag: the reply is done
        sample: "It draws the special end token, “[end]”. It is by far the most likely now."
  - reply: Hello, everyone!
    note: Same message, same chances. Only the draw at pass 3 changed.
    done: Different words, from the same model and the same chances.
    passes:
      - choices:
          - { token: Hello, chance: 62 }
          - { token: Hi, chance: 30 }
          - { token: Good, chance: 5 }
        pick: Hello
        sample: "It draws “Hello”, the most likely one."
      - choices:
          - { token: ",", chance: 58 }
          - { token: "!", chance: 31 }
          - { token: everyone, chance: 6 }
        pick: ","
        sample: "It draws “,”, the most likely one."
      - choices:
          - { token: everyone, chance: 52 }
          - { token: team, chance: 41 }
          - { token: all, chance: 4 }
        pick: everyone
        tag: the top one, this time
        sample: "It draws “everyone”, the most likely one."
      - choices:
          - { token: "!", chance: 75 }
          - { token: ".", chance: 22 }
          - { token: and, chance: 2 }
        pick: "!"
        sample: "It draws “!”, the most likely one."
      - choices:
          - { token: "[end]", chance: 92 }
          - { token: Let, chance: 4 }
          - { token: I, chance: 2 }
        pick: "[end]"
        tag: the reply is done
        sample: "It draws the special end token, “[end]”. It is by far the most likely now."
```

## Trained once, then frozen

### How was the model made, and why does it answer you instead of just continuing your text?

Before release, the AI vendor, the company that makes the model, trained it in three stages.[^v1-what-ai-actually-is] First, the model read a huge amount of text, such as public web pages, books and code. Again and again, it guessed the next piece of a passage, and it was adjusted to guess a little better. Next, it learned from examples of instructions paired with good answers, so the most likely text after a question became an answer. Then people rated its answers, which shaped its manner, as [0.1.2](why-it-behaves.md) shows.

Newer reasoning models, such as DeepSeek-R1, add one more stage. They practice on tasks whose answers can be checked, such as math problems and code with tests, and they are rewarded when the final answer is right. In this practice they learned to write out their working before they answer ([0.1.3](from-predictor-to-worker.md)).[^deepseek-r1]

The stages also give the model its character. Claude Academy's course groups them in two, as Figure 0.1.2 does. Pretraining, the first stage, makes a document completer: it continues text, and it has no idea of helping you. Fine-tuning, the next two stages, makes it an assistant that treats what you type as a request.[^academy-character] People's ratings also leave marks on its manner, listed at the bottom of the figure. [0.1.2](why-it-behaves.md) explains the two that matter most: a sure tone, and a lean toward agreeing with you.

![How AI gets its character, in three boxes joined by arrows. "Stage 1, Pretraining": it reads a huge amount of text, such as web pages, books and code, and learns to guess the next piece. Result: a document completer, with no concept of helping you. "Stage 2, Fine-tuning" holds two parts. "Instruction tuning": instructions paired with good answers, so the likely text after a question becomes an answer. "Human ratings (RLHF)": people rate answers, and it is adjusted toward the ones they rate highly. Result: an assistant that treats your input as a request. "Today, Checkable tasks": it practices on math and code, and is rewarded when the final answer is right. Result: it writes out its working first. A dashed row below, "Fingerprints that human ratings leave", lists four: a pull toward agreeing with you, a default toward long answers, occasional over-caution, and confidence that does not match reliability. A banner reads: "Training ends before release, and the weights are frozen. Nothing you type adds a stage."](img/character.png)

*Figure 0.1.2. How AI gets its character: pretraining makes a document completer, fine-tuning makes an assistant, and practice on checkable tasks teaches it to write out its working.*

When training ends, its weights are frozen, which means they never change again. The date when its training text stops is the model's **knowledge cutoff**. Nothing that happened after that date is in what it learned.

![Trained once, in the past. Used forever, unchanged. A long bar is split in two. The left half, "Training: the weights are being shaped", is marked "once, in the past". The right half, "Inference: the weights never change again", is marked "every time you use it". A padlock between the halves is labeled "frozen here = the knowledge cutoff". An arrow labeled "your correction" points up at the right half and stops at a red cross, with the note "bounces off the weights, it helps this chat only". A banner reads: "Educated once, then frozen. Every later use reads those frozen weights and changes nothing in them. You cannot change it."](img/frozen.png)

*Figure 0.1.3. Trained once, in the past. Every later use, called inference, reads the same frozen weights.*

### Why can a bigger model do things a smaller one couldn't?

As vendors trained models on more text, with more computing, the models got better at almost everything, little by little. Some skills, though, seemed to appear all at once. A 2022 study tested GPT-3 models of different sizes on three-digit addition. The smaller ones scored close to zero. Then, at about 13 billion parameters (the numbers that make up its weights), the score jumped well above chance. The researchers called skills like this **emergent abilities**: not present in smaller models, but present in larger ones. Nobody wrote a rule for addition into the model. The skill came from guessing the next piece of far more text.[^wei-emergent]

Researchers still argue about how sudden the jump really is. A Stanford team found that many jumps shrink or disappear when a test gives partial credit instead of all-or-nothing marks: the skill grew steadily, and a strict test only showed it once whole answers came out right.[^schaeffer-mirage] Either way, two things hold for your work. A newer, larger model may do a task that an older one could not, so try your task again when a new model comes out. And a skill that grew this way is uneven: a model that adds well can still slip on a longer sum. That is why [0.1.2](why-it-behaves.md#the-jagged-frontier) calls its skill a jagged frontier, and why exact arithmetic belongs to a tool ([0.1.3](from-predictor-to-worker.md)).

### What does the cutoff mean for your work?

Anthropic gives its current Claude models a reliable knowledge cutoff of June 2026, the date through which their knowledge is most extensive and reliable ([0.1.5](both-ai-vendors.md)).[^anthropic-models-overview] Close to a cutoff, less had yet been written about the latest events, so the model read less about them. Anthropic's help center says that about more recent events, the model "may not have accurate information".[^anthropic-training-data] So a recent rate change, rule or court decision may be missing, or known only in part.

Try it with a figure that changes often. First, ask without a search:

```text
Tell me the State Bank of Pakistan's current policy rate and when it last changed. Do not search the web. Then tell me your knowledge cutoff.
```

Then ask with one:

```text
Search the web and answer the same question. Name the page you used and its date.
```

The first answer comes from training, so it may be out of date. If it also warns that it may be out of date, that warning is not a check either. It may come from the app's standing instructions, the rules the app sets for every chat, or simply from the model's trained manner ([0.1.2](why-it-behaves.md)). The second answer comes from the page the search found, which can itself be old or wrong. Check the figure against the State Bank's own latest statement.

![Trained up to a date, used long after. An example: the State Bank of Pakistan's policy rate, asked about in November 2026. A timeline runs left to right. "Training text" runs up to a line marked "June 2026: knowledge cutoff", with the note "The policy rate in its training text: 11.5%". After the line, in "After the cutoff", a dot marks "27 October 2026: the rate rises to 12%", and the timeline ends at "You ask". Two cards sit below. "Without search: the answer comes from training, so it gives the last rate it read about. It may add that it could be out of date." It shows 11.5%. "With web search: the app fetches a page into the window, and the model answers from it. Check the page: it can be old too." It shows 12%. A banner reads: "After the cutoff, the world reaches the model only through the window."](img/after-the-cutoff.png)

*Figure 0.1.4. After the knowledge cutoff, the world reaches the model only through the context window. The State Bank raised its rate from 11.5% to 12% on October 26, 2026, effective the next day.*[^sbp-oct-2026]

### Why can't it learn from you as you talk?

Because the weights are frozen, and that is a choice, not a fault.[^v1-what-ai-actually-is] Training takes months of computing and costs a great deal, while answering you is fast and cheap. A frozen model can be tested once, and then it behaves the same way for millions of people. A model that changed with every chat could drift, and people could push it off course on purpose. So the model keeps nothing of its own from one reply to the next.

If you correct it, it may reply "You're right." But it has only predicted the words that usually follow a correction. Inside this chat the correction helps, because it is now in the context window. In a new chat, the model starts again from the same frozen weights. A separate setting decides whether the AI vendor may use your chats to train a later model, and [Set up the apps](../../claude-and-chatgpt-2/new-way-of-working/set-up-the-apps.md#step-2-make-two-choices-before-your-first-message) shows where it is.

So the model is **stateless**: every reply is computed from scratch, from the frozen weights and the text in front of it. Whatever it should know about the chat so far has to be in front of it again, for every reply.[^anthropic-messages-api]

Brightline's AP policy is the company's own document, so it was never in any training text. With nothing about Brightline in the window, whatever the model says about Brightline's approval limit comes from what it learned about other companies.

### Then why did yesterday's chat seem to remember you?

The app did the remembering, not the model. The app remembers in two ways.

- *Continuing a chat.* The app stores each chat. When you continue one, it puts the conversation so far back into the context window before every reply.
- *A memory feature.* Some apps save short notes about you from your chats. If the feature is on, the app puts those notes into the window of a new chat.

In both cases, the model learned nothing. Open a new chat with memory off, and the "memory" is gone. So keep two things apart: frozen weights, which no chat changes, and saved notes, which are text that the app puts back into a window.

> [!NOTE]
> **Memory in Claude.** Memory is on by default on the Free, Pro, Max and Ultra plans. On Team and Enterprise plans, the organization's owners decide. In Settings you can pause memory or reset it, and each project has its own memory.[^anthropic-memory] Saved memory is text that travels into later chats, so check what it keeps before you discuss someone's private matters. [Set up the apps](../../claude-and-chatgpt-2/new-way-of-working/set-up-the-apps.md#step-2-make-two-choices-before-your-first-message) shows where the switch is, and [8.4](../../managing-ai-workers/context-memory-knowledge-and-state/both-ai-vendors.md) shows how to keep a project's memory to itself.

![What the model works from: two sources only, and nothing else exists for it. An arrow runs into "The model" from "What it learned in training", which is fixed at the knowledge cutoff. Another arrow runs in from "The context window", which is built for this one reply. The window holds six tiles: your message, standing instructions, files you attached, saved memory notes, tool results, and the conversation so far. One arrow runs out, to "The next pieces of text". A dashed arrow from "Your chats" toward training is crossed out with a red X and labeled "does not change what it learned". A banner reads: "When it seems to remember you, the app put your old text back in."](img/two-sources.png)

*Figure 0.1.5. The model's two sources. Nothing you type goes back into what it learned.*

## No truth-checker

### What is a hallucination, and why does it happen?

A **hallucination** is invented or false content presented as fact. It happens because nothing inside the model checks its answers. A careful person has a second voice in their head that asks, "Am I sure? Where did I learn that?" The model has no part like that.[^v1-what-ai-actually-is] Nothing inside it compares a prediction with what it learned, with the context window or with the world. So when neither source holds the fact, the model fills the gap in the only way it can, by predicting. The guess comes out in the same tidy sentences as a fact.

Hallucination is a normal result of the model's design, not a fault in one app. One process continues "The capital of France is" with "Paris". The same process continues a question about Brightline's approval limit with a limit that sounds right.

To see it, open a new chat, ask about Brightline's approval limit, and then ask where the answer came from. If the reply names a Brightline document, that document was never in front of the model, so the citation is invented.

The model does not check its own answers. Checking is your job. You compare the answer with the record, the document that really holds the fact. For Brightline's limit, the record is the policy itself. [Chapter 6](../../managing-ai-workers/the-review-contract/overview.md) teaches how to check.

![A guess and a fact look the same: nothing inside the model checks the answer. Two answer cards are drawn the same way. The left card is labeled "from training: a guess" and says "Invoices over $10,000 need approval." The right card is labeled "from the context window: the policy" and says "Invoices over $5,000 need the controller's approval." A tag between them reads "nothing inside checks". A document panel below both cards shows AP policy version 3, approved September 1. It reads "over $5,000: the controller's approval", and a "compare" arrow runs from it to each card. Beside a magnifying glass, a label reads "you check the answer against the record". A banner reads: "A sure tone is a style, not a source."](img/same-style.png)

*Figure 0.1.6. A guess and a fact come out in the same form. The difference is outside the model.*

### Why does it guess instead of saying "I don't know"?

Part of the answer is in how models are trained and tested. Training, and the tests that score models, have long rewarded a confident guess over "I don't know", just as a multiple-choice exam rewards a guess over a blank answer.[^openai-why-hallucinate] A model can learn to say that it does not know, and newer models guess less. But no model today is free of invented answers. So tell the model that it may say it does not know.[^anthropic-reduce-hallucinations]

> [!WARNING]
> **A real case.** In 2025, Deloitte agreed to repay the final installment of an AU$440,000 contract with Australia's Department of Employment and Workplace Relations. Its report had references to sources that did not exist, and a made-up quote from a Federal Court judgment. The corrected report disclosed that a generative AI tool had been used.[^register-deloitte]

[^v1-what-ai-actually-is]: What AI Actually Is: A Crash Course, Panaversity, first edition.
[^hf-text-generation]: Text generation, Hugging Face Transformers documentation.
[^hf-generation-strategies]: Generation strategies, Hugging Face Transformers documentation.
[^meta-llama-3]: Introducing Meta Llama 3, Meta AI, 18 April 2024.
[^deepseek-r1]: DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning, DeepSeek-AI, 2025. Its rewards check whether a math answer or a program's output is correct.
[^academy-character]: How AI gets its character, in the course AI capabilities and limitations, Claude Academy.
[^anthropic-models-overview]: Models overview, Claude Platform Docs.
[^sbp-oct-2026]: Monetary Policy Statement, State Bank of Pakistan, 26 October 2026.
[^anthropic-training-data]: How up-to-date is Claude's training data?, Claude Help Center.
[^anthropic-messages-api]: Using the Messages API, Claude Platform Docs: "The Messages API is stateless".
[^anthropic-memory]: Use Claude's chat search and memory to build on previous context, Claude Help Center.
[^wei-emergent]: Emergent Abilities of Large Language Models, Wei and others, 2022: "An ability is emergent if it is not present in smaller models but is present in larger models." For GPT-3, three-digit addition rose above chance at about 13 billion parameters.
[^schaeffer-mirage]: Are Emergent Abilities of Large Language Models a Mirage?, Schaeffer, Miranda and Koyejo, 2023: "nonlinear or discontinuous metrics produce apparent emergent abilities".
[^openai-why-hallucinate]: Why language models hallucinate, OpenAI, 5 September 2025.
[^anthropic-reduce-hallucinations]: Reduce hallucinations, Claude Platform Docs.
[^register-deloitte]: Deloitte refunds Aussie gov after AI fabrications slip into $440K welfare report, The Register, 6 October 2025.





================================================================
PAGE: 0.1.2 Why it behaves the way it does
URL: https://agentfactory2.panaversity.org/how-ai-works/what-ai-actually-is/why-it-behaves
================================================================

# 0.1.2 Why it behaves the way it does (/how-ai-works/what-ai-actually-is/why-it-behaves)

---
type: Document
title: "0.1.2 Why it behaves the way it does"
description: "Tokens, the context window, a sure style and uneven skill: four ideas that explain miscounted words, chats that forget, and sure wrong answers."
status: stable
order: 11.2
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-30T06:34:50Z
chapter: "0.1"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.1.2" ]
last_verified: 2026-10-16

sources:
  - id: v1-what-ai-actually-is
    resource: https://agentfactory1.panaversity.org/docs/what-ai-actually-is-crash-course
    title: "What AI Actually Is: A Crash Course (Panaversity, first edition, read in full 2026-10-16)"
  - id: anthropic-models-overview
    resource: https://platform.claude.com/docs/en/about-claude/models/overview
    title: "Models overview (Anthropic platform documentation, verified 2026-11-21)"
  - id: anthropic-context-engineering
    resource: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
    title: "Effective context engineering for AI agents (Anthropic, 29 September 2025, read 2026-11-30)"
  - id: mollick-jagged
    resource: https://www.oneusefulthing.org/p/centaurs-and-cyborgs-on-the-jagged
    title: "Centaurs and Cyborgs on the Jagged Frontier (Ethan Mollick, one of the study's authors, 16 September 2023, read 2026-11-30)"
  - id: openai-tokenizer
    resource: https://platform.openai.com/tokenizer
    title: "Tokenizer (OpenAI Platform, link confirmed by the editor 2026-11-30)"
generated:
  at: 2026-11-30T06:34:50Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A radio presenter reads the weather forecast every evening in the same calm, sure voice. On the evenings when the forecast is wrong, her voice sounds exactly the same. The voice is her style. It tells you nothing about the forecast.

**What you will learn.** The answers to these questions, among others:

- What are tokens, and why can the model miscount letters?
- What is the context window, and where does your chat history live?
- Why does the AI sound sure when it is wrong, and why does it tend to agree with you?
- Why is it brilliant at one task and poor at an easier one?

You try them in [Lab 0.1](lab.md), Steps 3, 4 and 6.

**Why it matters.** Each of these has a cause on this page: a wrong letter count, a new chat that forgets the last one, and a sure answer that is wrong. Once you know the cause, you can expect it instead of being surprised by it.

## Tokens

### What are tokens, and what do they measure?

The model does not read letters, or even whole words. It reads **tokens**, which are pieces of words. A short, common word may be one token, and a long word may be two or three. How many tokens a word takes depends on the model. On Claude's current models, an English word is a little under two tokens on average.[^anthropic-models-overview] The model reads and writes tokens, so tokens are what everything is counted in: the size of the context window, a plan's usage limits and the price a developer pays. Text in other scripts, such as Urdu, Arabic, Hindi or Chinese, is usually cut into more tokens per word, so the same message fills the window faster and costs more.[^v1-what-ai-actually-is] A typo rarely matters, because a misspelled word still becomes pieces close to its meaning. An image is cut into small pieces too, which is why small print in a picture is hard for the model to read.

The strawberry test shows a problem that tokens cause. Ask a model how many r's are in "strawberry". Some models miscount, then get it right once they spell the word out one letter at a time.[^v1-what-ai-actually-is] The model never saw the letters, only the tokens. Spelling the word out puts each letter into the window as its own piece. The test is famous, so a model may know this answer by heart. Try a word you invent as well. Nobody ever wrote down how many r's it has, so the model cannot give an answer it learned by heart.

![The model sees tokens, not letters: everything in the window is counted in tokens. The word "strawberry" is split into three boxes, "str", "aw" and "berry", with the note "for example: a few tokens, not ten letters". Beside it, "The context window" is drawn as a row of empty token boxes that ends at a red dashed line labeled "limit". A banner reads: "The model never saw each r on its own."](img/tokens.png)

*Figure 0.1.7. The model sees tokens, not letters, and the window holds a limited number of tokens.*

### See the tokens for yourself

OpenAI's free Tokenizer shows how a model cuts text into tokens. Open [platform.openai.com/tokenizer](https://platform.openai.com/tokenizer).[^openai-tokenizer] It gives each token its own color and counts them. Claude cuts text in its own way, but the idea is the same. Type in these, one at a time:

- `strawberry`. The word comes out as a few pieces, not as ten letters.
- `$4,382,150`. The figure is cut into several pieces, so the model does not see it as one number.
- `Does this invoice need the controller's approval?` Then the same question in Urdu, below. The Urdu one usually takes more tokens.

```text
کیا اس انوائس کے لیے کنٹرولر کی منظوری ضروری ہے؟
```

The model never sees the letters of "strawberry" or the digits of the figure one at a time. It sees the pieces.

## The context window

### What is the context window, and what is a system prompt?

The context window is everything the app puts in front of the model for one reply. It is the only place the model sees your situation. It holds these things:

- your message
- the standing instructions, the rules set for every conversation, such as the **system prompt**, which is the part the app's maker writes and puts first
- any files attached for this reply
- notes from a memory feature, if one is on
- results from tools, such as a web search
- the conversation so far, or a summary of its older parts

The app builds the window again for every reply, from text it has stored. The model can use anything in the window. Anything outside it does not exist for this reply. The model is not refusing to look. There is nowhere else to look.

Here is the app building one window, from what it keeps, for one reply to the overview's question.

```yaml interactive="build-window"
title: Watch the app build one window
intro: Each step adds one piece the app puts in front of the model for this reply. Press Next, or Play.
keeps:
  label: The app keeps
  items:
    - Standing instructions
    - Saved memory notes
    - This chat's history
    - Your files
    - Pages it fetched earlier
  outside: Anything the app keeps but does not put in the window does not exist for the model in this reply.
window:
  label: The context window, for this one reply
  meter: How full
  pieces:
    - name: Standing instructions
      detail: the system prompt, which the app's maker writes and puts first
      from: Standing instructions
      size: 8
    - name: Memory notes
      detail: notes from a memory feature, if it is on
      from: Saved memory notes
      size: 4
    - name: The chat so far
      detail: message 1, reply 1, message 2, reply 2
      from: This chat's history
      size: 14
    - name: "Attached: AP policy, version 3"
      detail: "“Invoices over $5,000.00 need the controller's approval before payment.”"
      from: Your files
      size: 18
    - name: Your new message
      detail: Does the $7,800 invoice from Midwest Packaging need the controller's approval?
      size: 3
model:
  name: The model
  does: reads only the window, from the top, and predicts the reply
reply:
  label: The reply
  text: Yes. Invoices over $5,000 need the controller's approval, under AP policy version 3.
note: The sizes are made up to show the idea. The pages it fetched earlier stay outside, so for this reply they do not exist.
```

### What does a "one-million-token context window" mean?

It means the window can hold about a million tokens at once. On Claude's current models, that is roughly 555,000 English words, or several long books.[^anthropic-models-overview] It is big, but it is still a limit, and a long chat or a long file fills it.

> [!NOTE]
> **When the window fills.** More text is not always better. Anthropic calls this **context rot**: as the window fills, the model recalls what is in it less accurately.[^anthropic-context-engineering] [8.2](../../managing-ai-workers/context-memory-knowledge-and-state/context-window.md#why-does-a-long-chat-lose-a-rule) shows how a long chat loses a rule and what to do about it, and [8.4](../../managing-ai-workers/context-memory-knowledge-and-state/both-ai-vendors.md) shows what Claude does near the limit.

### Where is chat history kept, and how does it get into the window?

The app keeps each chat as text in your account on the AI vendor's computers, and replays it before every reply ([0.1.1](the-machine.md)).[^v1-what-ai-actually-is] So a long chat uses up a plan's usage limit faster. That is also why you can open the same chat later on another device, and why deleting a chat deletes something real.

![Chat history is context, replayed: before every reply, the app sends the whole chat to the model again. Four dashed boxes, each a context window, show Turn 1, Turn 2, Turn 3 and Turn 40. Turn 1 holds message 1. Turn 2 holds message 1, reply 1 and message 2. Turn 3 holds every message and reply so far. In Turn 40 the window is full: the oldest turns are crossed out, a note reads "cut or squashed to make room", and a "summary of turns 1–24" sits above messages 25 to 40. Under each window, an arrow leads to "frozen model reads it all, from scratch". A banner reads: "The model never remembers the chat. The app sends the whole chat again every turn, and when the window fills, the oldest turns are cut."](img/history-replay.png)

*Figure 0.1.8. Inside one chat, the app sends the whole conversation again before every reply.*

Figure 0.1.9 shows the overview's question again, asked in three windows a few minutes apart. A new chat is a new window. The policy stays in the old chat's stored history, and the model learned nothing.

![Why a new chat forgets: each reply sees only its own context window. Three panels show three times on a clock. The first panel is Chat 1, at 0:00. Its window holds "your question: does a $7,800 invoice need approval?" and "no policy in the window". The answer is "a guess, from training". The second panel is Chat 1, continued, at 0:05. Its window holds your question and "AP policy version 3, attached". The answer is "Yes: over $5,000 needs the controller's approval". The third panel is Chat 2, a new chat, at 0:10. Its window again holds no policy, and the answer is "a guess again". Below, "chat history, stored by the app" has one arrow, into the 0:05 window only. A dashed note beside Chat 2 reads "a memory feature, if on, may put a saved note back". A banner reads "Nothing was learned at 0:05. The app put the policy in the window."](img/new-chat.png)

*Figure 0.1.9. A new chat is a new window. The stored history stays outside it.*

## Confidence as style, and sycophancy

### Why does the AI sound sure even when it is wrong, and why does it tend to agree with you?

Training did more than teach the model what usually comes next. In one of its stages, people rated the model's answers, and the model was adjusted toward the answers they rated highly.[^v1-what-ai-actually-is] People tend to rate confident, fluent and agreeable answers highly. So training built a sure, tidy style into the model. It is one manner, used for every answer. That is why a sure tone tells you nothing about where an answer came from. The model sounds the same when the fact was in the window and when it was not.

Even "I cannot know Brightline's policy" is a trained manner. It is the more useful answer, but it is not a check.

**Sycophancy** is that manner leaning toward your own view. Your view is in the window, in the way you ask. If you ask "Isn't the approval limit $10,000?", you put $10,000 in front of the model, with the answer you hope for. Because of its trained lean toward agreeing, the model may then agree that the limit is $10,000. So ask neutrally, and attach the record. [0.4.3](../critical-thinking/claims-evidence-assumptions.md) shows how the way you ask can push the AI toward yes.

[Chapter 6](../../managing-ai-workers/the-review-contract/good-and-plausible.md) shows how to tell a good answer from one that only looks good.

## The jagged frontier

### Why is the AI brilliant at one task and poor at an easier one next to it?

Because its skill comes from what it learned in training, and that skill is uneven. A person's skill is fairly even. Someone who can solve a hard math problem can almost always do easy math. The model may write a clear summary of a long policy, then miscount the letters in a short word. This uneven shape is called the **jagged frontier**. Jagged means uneven, with sharp ups and downs.

The model tends to be strong at tasks that were common in its training text and written out clearly. It tends to be weak at tasks it rarely saw, and at tasks that depend on what it cannot see, such as the letters inside a token. Each model has its own shape, and each new model is trained again, so the frontier moves. It has to be re-tested each time, not remembered from an older model. So a model that is good at hard tasks still needs checking on easy ones. A hallucination is checked claim by claim, against the record, and the jagged frontier task by task, on samples of your own work whose answers you know.

![The jagged frontier: the model's skill does not follow how hard a task looks. A chart has capability on the vertical axis, from "useless" to "superhuman", and different tasks, not ordered by difficulty, along the bottom. A dashed line near the top reads "what we expect: smooth". A zigzag line rises to "explain quantum mechanics", drops to "count the r's in strawberry", rises to "draft a legal clause", drops to "a 3-step logic riddle", rises to "write working code" and drops to "add two big numbers in its head". A banner reads: "Skill does not follow difficulty. The easy task it fails is the one you would never think to check."](img/jagged-frontier.png)

*Figure 0.1.10. The model's skill is uneven, and an easy task can be the one it fails.*

> [!NOTE]
> **Where the name comes from.** It comes from a 2023 study of 758 consultants at Boston Consulting Group, some of whom used GPT-4. On tasks inside the frontier, those with AI finished 12.2 percent more tasks, 25.1 percent faster, and with 40 percent higher quality. On a task outside it, consultants without AI got the right answer 84 percent of the time, and those with AI only 60 to 70 percent of the time.[^mollick-jagged]

[^v1-what-ai-actually-is]: What AI Actually Is: A Crash Course, Panaversity, first edition.

[^anthropic-models-overview]: Models overview, Anthropic platform documentation.

[^anthropic-context-engineering]: Effective context engineering for AI agents, Anthropic, 29 September 2025.

[^mollick-jagged]: Centaurs and Cyborgs on the Jagged Frontier, Ethan Mollick, 16 September 2023, on the study by Dell'Acqua and others with Boston Consulting Group.

[^openai-tokenizer]: Tokenizer, OpenAI Platform.





================================================================
PAGE: 0.1.3 From predictor to worker
URL: https://agentfactory2.panaversity.org/how-ai-works/what-ai-actually-is/from-predictor-to-worker
================================================================

# 0.1.3 From predictor to worker (/how-ai-works/what-ai-actually-is/from-predictor-to-worker)

---
type: Document
title: "0.1.3 From predictor to worker"
description: "How the same model acts in steps through tools and a loop, and what writing out its working first does and does not change."
status: stable
order: 11.3
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-11T14:40:41Z
chapter: "0.1"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.1.3" ]
last_verified: 2026-10-16

sources:
  - id: v1-what-ai-actually-is
    resource: https://agentfactory1.panaversity.org/docs/what-ai-actually-is-crash-course
    title: "What AI Actually Is: A Crash Course (Panaversity, first edition, read in full 2026-10-16)"
  - id: anthropic-cot-faithfulness
    resource: https://www.anthropic.com/research/reasoning-models-dont-say-think
    title: "Reasoning models don't always say what they think (Anthropic, 3 April 2025, read 2026-11-30)"
  - id: anthropic-tool-use
    resource: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
    title: "Tool use with Claude (Anthropic documentation, read 2026-11-29)"
  - id: anthropic-infra-noise
    resource: https://www.anthropic.com/engineering/infrastructure-noise
    title: "Quantifying infrastructure noise in agentic coding evals (Anthropic Engineering, 5 February 2026, read 2026-12-11)"
  - id: scaffold-effect
    resource: https://icml.cc/virtual/2026/82739
    title: "The Scaffold Effect in Coding Agents: Harness Choice as a Hidden Variable in Coding-Agent Evaluation (Vats and Golev, ICML 2026, read 2026-12-11)"
  - id: openai-harness
    resource: https://openai.com/index/harness-engineering/
    title: "Harness engineering: leveraging Codex in an agent-first world (Ryan Lopopolo, OpenAI, 11 February 2026)"
generated:
  at: 2026-12-11T14:40:41Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** You are cooking soup from a recipe. You can think hard about whether it needs more salt, but your head cannot tell you. So you taste it, add a little, and taste again. The spoon tells you what your head cannot, though you still judge what you taste.

**What you will learn.** The answers to these questions:

- What turns a text predictor into an agent?
- Does a tool make the answer true?
- Is the model the whole product?
- What is the model doing when it "thinks"?

You see a tool at work in [Lab 0.1](lab.md), Step 7.

**Why it matters.** Part I of this book is about AI that carries out whole tasks. Inside a task, a wrong guess can become a wrong action, not only a wrong sentence.

## Tools and the loop

### What turns a text predictor into an agent?

Tools and a loop. On its own, the model can only write text. A **tool** is an action the app lets the model use, such as a web search, reading a file or running a small program. The model cannot run a tool itself. Instead, it predicts a request, such as "search for this", and the app's [organizer](../../claude-and-chatgpt-2/behind-the-screen/what-happens-when-you-send-a-message.md) runs the tool. Then the app puts the result into the context window, and the model continues from there.

An **agent** is a model in a loop with tools, working toward a goal. First, the model predicts its next step. Next, the app acts by running the tool. Then the model observes the result, which is now in its window, and it predicts again. It is the same predictor, with tools and a loop.[^v1-what-ai-actually-is]

### Does a tool make the answer true?

No. A tool brings more of the world into the window, or it acts and reports back into the window. Either way, it adds no third source. The model still works from what it learned in training and from its window, which now holds the tool's result. The result can still be wrong, and the model still predicts from it. But it is evidence that you can read too.

Part I describes the same loop: an agent "plans, acts, checks the result and acts again". Its check is reading what the tool sent back, the one check from outside the model.

Here is that loop in one chat. Before every reply, the app sends the model its instructions, the list of tools it may use and the chat so far. When the model asks for a tool, the app runs it and sends the result back.[^anthropic-tool-use]

```yaml interactive="message-flow"
title: Follow one chat through the app
intro: Two turns of one chat. Every message, both ways, passes through the app. Press Next step to add one step at a time.
lanes:
  - name: You
    does: your computer
    tone: you
  - name: The app
    does: sits between you and the model
    tone: app
  - name: Its tools
    does: the app runs them
    tone: tools
  - name: The model
    does: "frozen weights: predicts text"
    tone: model
turns:
  - title: "Turn 1: a new chat"
    steps:
      - arrows:
          - { from: You, to: The app, say: "“Hi”" }
      - note: { at: The app, say: adds context }
        arrows:
          - { from: The app, to: The model, say: "the window: instructions, tool list, memory notes and “Hi”" }
      - arrows:
          - { from: The model, to: The app, say: "the reply: “Hello! How can I help?”" }
          - { from: The app, to: You, say: "shows it, stores the chat" }
  - title: "Turn 2: the same chat"
    steps:
      - arrows:
          - { from: You, to: The app, say: "“Create me an expense tracker spreadsheet”" }
      - note: { at: The app, say: adds context and turn 1 }
        arrows:
          - { from: The app, to: The model, say: "the window: context, “Hi”, the reply, the new request" }
      - note: { at: The model, say: "thinks, then writes code" }
        arrows:
          - { from: The model, to: The app, say: "a request: run this Python code" }
      - arrows:
          - { from: The app, to: Its tools, say: runs the code }
        after: { at: Its tools, say: expense_tracker.xlsx is made, file: true }
      - arrows:
          - { from: Its tools, to: The app, say: "the result: the file is made" }
      - arrows:
          - { from: The app, to: The model, say: "the window, now with the result" }
      - arrows:
          - { from: The model, to: The app, say: "the reply: “Your expense tracker is ready.”" }
          - { from: The app, to: You, say: "shows it, with the file" }
        after: { at: You, say: expense_tracker.xlsx, file: true }
end: The model only wrote text. The app carried every message, ran the tool and put the result in the window.
```

![How a model becomes an agent: an agent is a model in a loop with tools. Three boxes run clockwise. "Predict": the model writes the next step. "Act": a tool runs, such as a search, a file read or code. "Observe": the result goes into the context window, and the loop returns to Predict. The arrow from Act to Observe is labeled "the only check from outside the model: a tool's result". A side note reads "Part I's words for the same loop: plans, acts, checks the result, acts again". A banner reads: "Each result goes back into the window before the next step."](img/the-loop.png)

*Figure 0.1.11. Predict, act, observe. Inside the loop, a tool's result is the only check from outside the model.*

> [!WARNING]
> **An agent's own risks.** An early mistake can carry through every later step of a task. And a page or file the agent reads can hide instructions, which is called **prompt injection**. Treat what a tool fetches as material to read, not as orders. [25.5](../../building-ai-workers/prompts-and-structured-output/sanitizing-input.md) shows how a builder guards against it.

### Is the model the whole product?

No. The program around the model, which builders call the **harness**, does the rest of the work. It is the organizer from [Behind the Screen](../../claude-and-chatgpt-2/behind-the-screen/what-happens-when-you-send-a-message.md). It builds each window, chooses which tools to offer, runs them, decides what to keep when the window fills up, and asks you before a risky step. Because the model is stateless ([0.1.1](the-machine.md)), everything it knows about your job at each step is whatever the harness put in front of it.

So the race between AI vendors is no longer only about whose model is smartest. The harness matters as well. Anthropic and OpenAI each now run one harness behind all their apps, Claude Code and Codex ([why both vendors chose the same design](../../claude-and-chatgpt-2/architecture/why-both-vendors-chose-the-same-design.md)). OpenAI calls the work of designing everything around the model **harness engineering**.[^openai-harness] Even the setup around the model shows up in the results. Anthropic ran the same model, with the same harness, on the same coding tasks, changing only the computing resources the tasks got, and the scores moved by 6 points, more than the gap that often separates leading models.[^anthropic-infra-noise] A 2026 study ran two models in three different harnesses: success rates moved by up to 8 points, and the words processed per finished task by up to 40 times.[^scaffold-effect]

For your work, this means that when you compare two AI tools, you compare the model and its harness together. Test the whole tool on your own task, not the model's name.

## "Thinking"

### What is the model doing when it "thinks"?

It is writing out its working before it answers. This working is called **thinking**, and apps often show it under that label. What an app shows there may be a summary of the working, not all of it.[^v1-what-ai-actually-is] Thinking is more predicted text. The model writes its working into the context window first, and then it continues from that working to the answer. On a hard problem, an answer that continues from good working is often better, just as a person does better after working a problem out on paper.

Thinking draws on the same two sources, what the model learned in training and the window. It improves results but adds no truth-checker. When the model seems to check its working, it is only predicting again, with the same process that can be wrong. So a long, careful chain of working can still end in a sure, wrong answer. And the working it shows you is not always a true record of how it reached its answer.[^anthropic-cot-faithfulness] So thinking improves the answer, but it does not replace your check against the record.

**Effort**, also called reasoning effort, is a setting for how much working the model writes before it answers. More effort means more working, which takes more time and more tokens. It adds no source and no checker.

**For reference.** [Behind the Screen](../../claude-and-chatgpt-2/behind-the-screen/overview.md) introduced connectors, skills and plugins. Here is where each one sits around the model. The model writes text. The app runs the tools the model asks for on a computer, such as a temporary machine in the AI vendor's cloud. A *connector* is a tool that links the app to one of your other apps. It reaches only what you allow, and what it fetches lands in the window as text, like any tool's result. Many connectors follow one open standard, the Model Context Protocol (MCP), so one app can plug into many services in the same way ([Chapter 17](../../building-ai-workers/connectors-and-mcp/overview.md)). A *skill* is a saved procedure that the app loads when a task needs it, and a *plugin* is a package of skills and connectors. Each one you add lets the AI do more, so each one is a choice.

[^v1-what-ai-actually-is]: What AI Actually Is: A Crash Course, Panaversity, first edition.
[^anthropic-tool-use]: Tool use with Claude, Anthropic documentation.
[^anthropic-cot-faithfulness]: Reasoning models don't always say what they think, Anthropic, 3 April 2025.
[^anthropic-infra-noise]: Quantifying infrastructure noise in agentic coding evals, Anthropic Engineering, 5 February 2026. On Terminal-Bench 2.0, "the gap between the most- and least-resourced setups ... was 6 percentage points".
[^scaffold-effect]: The Scaffold Effect in Coding Agents, Vats and Golev, ICML 2026: two models, three harnesses, 50 Terminal-Bench Pro tasks.
[^openai-harness]: Harness engineering: leveraging Codex in an agent-first world, Ryan Lopopolo, OpenAI, 11 February 2026.





================================================================
PAGE: 0.1.4 What it can and can't do: four properties
URL: https://agentfactory2.panaversity.org/how-ai-works/what-ai-actually-is/capabilities-and-limitations
================================================================

# 0.1.4 What it can and can't do: four properties (/how-ai-works/what-ai-actually-is/capabilities-and-limitations)

---
type: Document
title: "0.1.4 What it can and can't do: four properties"
description: "Four properties that sum up what an AI chat can and can't do for you, and how naming the two behind a failure points to the fix."
status: stable
order: 11.35
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-30T06:34:50Z
chapter: "0.1"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.1.4" ]
last_verified: 2026-11-30

sources:
  - id: academy-capabilities
    resource: https://academy.claude.com/courses/ai-capabilities-and-limitations
    title: "AI capabilities and limitations (Claude Academy, 13 lessons, read 2026-11-30)"
  - id: academy-next-token
    resource: https://academy.claude.com/courses/ai-capabilities-and-limitations/next-token-prediction
    title: "Next Token Prediction, in AI capabilities and limitations (Claude Academy, read 2026-11-30)"
  - id: academy-knowledge
    resource: https://academy.claude.com/courses/ai-capabilities-and-limitations/knowledge
    title: "Knowledge, in AI capabilities and limitations (Claude Academy, read 2026-11-30)"
  - id: academy-working-memory
    resource: https://academy.claude.com/courses/ai-capabilities-and-limitations/working-memory
    title: "Working Memory, in AI capabilities and limitations (Claude Academy, read 2026-11-30)"
  - id: academy-steerability
    resource: https://academy.claude.com/courses/ai-capabilities-and-limitations/steerability
    title: "Steerability, in AI capabilities and limitations (Claude Academy, read 2026-11-30)"
  - id: anthropic-context-engineering
    resource: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
    title: "Effective context engineering for AI agents (Anthropic, 29 September 2025, read 2026-11-30)"
  - id: academy-collide
    resource: https://academy.claude.com/courses/ai-capabilities-and-limitations/when-properties-collide
    title: "When Properties Collide, in AI capabilities and limitations (Claude Academy, read 2026-11-30)"
generated:
  at: 2026-11-30T06:34:50Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A weather app is good at tomorrow and weak at next month. A map app knows the main roads better than a new lane in a small town. Every tool is strong in some places and weak in others. You check its answer more where it is weak.

**What you will learn.** The answers to these questions:

- What are the four properties, and what does each one ask?
- What pushes each property's limit out?
- How does steerability fail, and why do most failures involve two properties?

**Why it matters.** When an answer goes wrong, trying again and hoping is slow. If you can name the properties behind the failure, you know what to check and what to change.

## Four properties

### What are the four properties?

Claude Academy's course "AI capabilities and limitations" sums up how an AI chat works in four properties.[^academy-capabilities] Each one answers a question you can ask of any task:

- **Next-token prediction:** where do the answers come from? The model predicts likely text ([0.1.1](the-machine.md)).
- **Knowledge:** what does the AI actually know? Only what was in its training text, up to its knowledge cutoff ([0.1.1](the-machine.md)).
- **Working memory:** what is it paying attention to right now? This is the course's name for the context window in use. The model attends only to what is in it ([0.1.2](why-it-behaves.md)).
- **Steerability:** how much are you in control? How well it follows what you ask.

Each property runs from a capability to a limitation, and the same machine gives you both. The nearer a task sits to the limitation end, the more you check the answer, and the more you give the AI yourself.

![AI capabilities and limitations: four properties. Each property sits on a spectrum, and the further right it sits, the more you should check and make up for it. A bar runs from "Capability" on the left to "Limitation" on the right, and each of four rows has its own bar. Row 1, "Next token prediction: where do AI answers come from?" Left: well-worn paths, such as summarize, reformat and explain common concepts. Right: novel territory, sparse patterns, "true" versus "sounds true". Row 2, "Knowledge: what does AI actually know?" Left: frequent, recent-in-training and consistent topics, such as mainstream topics and popular languages. Right: rare, post-cutoff, niche, local or contested topics. Row 3, "Working memory: what is the AI paying attention to right now?" Left: material fits comfortably, the session is current, you supply relevant context. Right: very long documents or chats, where accuracy falls as the window fills, and expecting continuity across sessions. Row 4, "Steerability: how much am I in control?" Left: short, concrete, verifiable instructions, such as "respond as a table" or "under 100 words". Right: long multi-step agent tasks, vague asks, and exact math or logic without a tool. A banner reads: "Real failures usually come from two properties working together. Name them, and you know the fix."](img/four-properties.png)

*Figure 0.1.12. Four properties that shape what AI can and can't do for you. Each one runs from capability to limitation.*

### What pushes each limit out?

Figure 0.1.12 shows where each property is strong and where it is weak. For next-token prediction, invented details gather in specifics: names, dates, figures, citations, links and quotes.[^academy-next-token] Each property also has things that push its limit out:

| Property | What helps |
| --- | --- |
| Next-token prediction | Ask for citations and for how sure it is, limit what it may write, and check its output in a second pass |
| Knowledge | Web search, your own documents in the window, and tools[^academy-knowledge] |
| Working memory | Memory features, summarizing a long chat, projects, larger windows, and splitting the work[^academy-working-memory] |
| Steerability | Standing instructions, running code, visible working, and a fixed output format[^academy-steerability] |

Two sources describe the working memory limit in different ways. Claude Academy's course compares it to a cliff: when something falls out of the window, the model loses it without warning you.[^academy-working-memory] Anthropic's article on context rot describes a slope: as the window fills, the model recalls what is in it less and less accurately ([0.1.2](why-it-behaves.md)).[^anthropic-context-engineering] Both lead to the same habit: keep what matters in the window, and put the most important material first.[^academy-working-memory]

### How does steerability fail?

In two ways. In **reasoning drift**, small errors add up over many steps. In **letter over spirit**, the model follows your instruction word for word but misses what you meant.[^academy-steerability]

Say you ask for a shorter vendor summary, and the shorter version leaves out the overdue invoices. Repeating "make it shorter" more firmly will not help. Say the goal instead: "Make it shorter. My goal is that Dave sees every overdue invoice on the first page."

## When two properties meet

### Why do most failures involve two properties?

Because the properties act together. The course says most real failures are two of them meeting, and it names two pairs to recognize.[^academy-collide]

| Pair | What you see | The fix |
| --- | --- | --- |
| Next-token prediction + knowledge | Invented specifics: a precise name, date, figure or citation on a topic the model barely knew | Check the specifics against the record |
| Working memory + steerability | Long-chat drift: rules you set early fade as the chat grows | Give it the rule again, or start a fresh chat with a summary ([8.2](../../managing-ai-workers/context-memory-knowledge-and-state/context-window.md)) |

Both happen at Brightline. A new chat names a line of the AP policy and a limit of $10,000. That is prediction plus knowledge, so check the figure against policy version 3. Sixty messages into a batch of invoices, the chat stops applying the $5,000 rule you set at the start. That is working memory plus steerability, so give the chat the rule again.

Naming the properties points you to the fix: check the specifics, supply the context again, hand exact math to code, or ask the AI to push back.[^academy-collide]

[^academy-capabilities]: AI capabilities and limitations, Claude Academy.
[^academy-next-token]: Next Token Prediction, in AI capabilities and limitations, Claude Academy.
[^academy-knowledge]: Knowledge, in AI capabilities and limitations, Claude Academy.
[^academy-working-memory]: Working Memory, in AI capabilities and limitations, Claude Academy: the limit "has a cliff rather than a gradient".
[^academy-steerability]: Steerability, in AI capabilities and limitations, Claude Academy.
[^academy-collide]: When Properties Collide, in AI capabilities and limitations, Claude Academy.
[^anthropic-context-engineering]: Effective context engineering for AI agents, Anthropic, 29 September 2025: context rot is "a performance gradient rather than a hard cliff".





================================================================
PAGE: 0.1.5 Choose a model in your app
URL: https://agentfactory2.panaversity.org/how-ai-works/what-ai-actually-is/both-ai-vendors
================================================================

# 0.1.5 Choose a model in your app (/how-ai-works/what-ai-actually-is/both-ai-vendors)

---
type: Document
title: "0.1.5 Choose a model in your app"
description: "How to choose a model and how much it thinks before it answers, in Claude or ChatGPT, step by step, with each AI vendor's models, plans, thinking settings and knowledge cutoffs as a dated reference."
status: stable
order: 11.4
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-30T06:34:50Z
chapter: "0.1"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.1.5" ]
last_verified: 2026-10-16
review_by: 2026-11-16

sources:
  - id: anthropic-models-overview
    resource: https://platform.claude.com/docs/en/models/overview
    title: "Models overview (Claude Platform Docs, verified 2026-11-18)"
  - id: anthropic-pricing
    resource: https://claude.com/pricing
    title: "Plans & pricing (Claude, verified 2026-11-18)"
  - id: anthropic-usage-credits
    resource: https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans
    title: "Manage usage credits for paid Claude plans (Claude Help Center, updated 2026-11-10, verified 2026-11-18)"
  - id: anthropic-academy-models
    resource: https://academy.claude.com/tutorials/choosing-the-right-claude-model
    title: "Choosing a Claude model for knowledge workers (Claude Academy, verified 2026-11-18)"
  - id: anthropic-model-settings
    resource: https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings
    title: "Change the model, effort, and thinking settings (Claude Help Center, verified 2026-11-23)"
  - id: anthropic-system-prompts
    resource: https://platform.claude.com/docs/en/release-notes/system-prompts/claude-sonnet-5-5
    title: "Claude Sonnet 5.5 system prompts, and the Claude Haiku 5.5 page beside it (Claude Platform Docs, latest entries of 2026-10-27 and 2026-10-26, verified 2026-11-18)"
  - id: openai-gpt6
    resource: https://openai.com/index/gpt-6-for-everyone/
    title: "GPT-6 and Intelligent UI for everyone (OpenAI, 2026-10-07, verified 2026-10-16)"
  - id: openai-models-help
    resource: https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt
    title: "GPT-6 and other models in ChatGPT (OpenAI Help Center, verified 2026-11-23)"
  - id: openai-free-faq
    resource: https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq
    title: "ChatGPT Free Tier FAQ (OpenAI Help Center, updated 2026-08-13, verified 2026-10-16)"
  - id: openai-pricing
    resource: https://chatgpt.com/pricing
    title: "Plans and Pricing (ChatGPT, verified 2026-10-16)"
  - id: openai-sol
    resource: https://developers.openai.com/api/docs/models/gpt-6-sol
    title: "GPT-6 Sol model page (OpenAI API docs, verified 2026-10-16)"
  - id: openai-astra
    resource: https://developers.openai.com/api/docs/models/gpt-6-astra
    title: "GPT-6 Astra model page (OpenAI API docs, verified 2026-10-16)"
generated:
  at: 2026-11-30T06:34:50Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** Two coffee shops both sell small, medium and large cups, but each shop uses its own names. To compare them, you look at how much each cup holds, not at what it is called.

**What you will learn.** Where your app, Claude or ChatGPT, lets you choose a model and how much it thinks before it answers, so you can use them in Lab 0.1. You also learn the one thing no setting changes.

**Why it matters.** When you open the model menu, you see these names. A bigger model or more thinking costs time and usage, and it still cannot know what is not in its training or its window.

## Where to choose a model in your app

Each AI vendor offers several models at once, grouped into model families, from fast and low-cost to the most capable. Most models also have a setting for how much working they write before they answer. Choosing among the models for real work is [Chapter 2](../../ai-worker-paradigm/what-is-an-ai-worker/surface-and-model.md)'s subject.

You need a Claude or ChatGPT account. A free one is enough, and [Set up the apps](../../claude-and-chatgpt-2/new-way-of-working/set-up-the-apps.md) shows how to open one. Open your app beside this page and follow your tab.

### Claude

*As verified 23 November 2026.* On the Free plan you choose between Haiku and Sonnet. The paid plans add Opus.[^anthropic-academy-models]

1. **Click the model name next to the send button.** This one menu sets the model and the effort level, and shows the ones you are on. Click "More models" to see the rest.[^anthropic-model-settings]
2. **Choose a model.** The current versions are Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2. Haiku is for fast work at high volume, and Sonnet gives the best mix of speed and intelligence. Opus is for long-running coding and knowledge work, and Fable is for demanding reasoning and the longest agent work.[^anthropic-models-overview]
3. **Click "Effort", and choose a level.** Levels run from Low to Max, and the model's recommended level is marked "Default". Higher effort gives a more thorough reply, takes longer and uses more tokens, so the usage limit runs out sooner. Anthropic's pages do not say whether the Free plan shows this setting. If your menu has no "Effort", go on: the model works at its own level.[^anthropic-model-settings]
4. **Open the "Thinking" section above a reply.** Click it to read a summary of how Claude worked. On Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2, thinking cannot be turned off. To make Claude think less, choose a lower effort.[^anthropic-model-settings]
5. **Check it worked.** Send a question about an invented shop, which no training can hold:

   ```text
   At Sunrise Bakery on Hill Road, what time does the shop open on Sundays?
   ```

   A pass is an answer that says it cannot know, or asks you for the bakery's hours. A fail is a sure opening time: that is a guess, at any effort level.

### ChatGPT

*As verified 23 November 2026.* The Thinking slider is on paid plans. The Free plan has no slider: a Free user chooses Think for harder questions, in step 2.[^openai-models-help]

1. **Open the model menu.** On paid plans, it holds the Thinking slider.[^openai-models-help]
2. **Choose how much it thinks.** On a paid plan, move the slider. It starts at Instant and goes up to Pro, and the levels you get depend on your plan. On the Free plan, choose Think for a harder question.[^openai-models-help]
3. **Check it worked.** Ask the same question twice, once with thinking and once without, and compare the answers. Then send a question about an invented shop:

   ```text
   At Sunrise Bakery on Hill Road, what time does the shop open on Sundays?
   ```

   A pass is an answer that says it cannot know, or asks for the hours. A fail is a sure opening time.

This page has no open-source tab, because Lab 0.1 runs in Claude or ChatGPT. [0.4.7](../critical-thinking/both-ai-vendors.md) shows how to run an open-source model on your own computer.

You use these steps in [Lab 0.1, Steps 1 and 2](lab.md#step-1-ask-what-it-cannot-know), whichever model and setting you choose.

## What changes a step

Three differences change what you do.

1. **Thinking on and off.** Claude's current models always think, and you set how much with the effort level. ChatGPT lets you think or not, so you can compare an answer with and without thinking on ChatGPT, but not on Claude's current models.
2. **Stated cutoffs.** Anthropic puts its cutoff date in the standing instructions of Haiku 5.5 and Sonnet 5.5, so those chats can quote it from the window. OpenAI does not say whether a ChatGPT window holds the date, so a cutoff that ChatGPT gives you may come from training alone.
3. **Family names.** The two AI vendors name their model families differently, so compare models by the job each AI vendor gives them, not by name.

## What stays the same

The names, the settings and the dates will change. What a model works from will not change, and that is the invariant. Every model on either AI vendor works from what it learned in training, which stops at its knowledge cutoff, and from its context window ([0.1.1](the-machine.md)). An effort setting or a thinking level changes how much working the model writes into that window, not what it can check. Anything that happened after the cutoff reaches the model only through the window. It comes from a tool, such as web search, or from what you paste in ([0.1.3](from-predictor-to-worker.md)).

## Product reference

This is for looking things up, not for reading through. Each tab gives the date it was checked.

### Claude

*Anthropic, as verified 18 November 2026.*

- **The families.** Anthropic's families are its tiers, such as Sonnet, each released in new versions.
- **The plans.** The plans page lists Opus on Pro, Max and Ultra. It includes Fable on Max and Ultra, and on Pro, Fable is paid with usage credits.[^anthropic-pricing] Usage credits are pay-as-you-go.[^anthropic-usage-credits]
- **The cutoffs.** Anthropic states a reliable knowledge cutoff of June 2026 for all four current models.[^anthropic-models-overview] It also publishes the system prompts of its apps, which are their standing instructions. The system prompts for Haiku 5.5 and Sonnet 5.5 give the model the same date. They also tell it to point to web search for later events.[^anthropic-system-prompts]

### ChatGPT

*OpenAI, as verified 16 October 2026.*

- **The families.** OpenAI's model families are its generations, such as the GPT-6 family,[^openai-gpt6] with tiers, or levels, inside each, such as Luna and Sol,[^openai-models-help] and Astra.[^openai-astra] The names in this tab are as checked on October 16. For the model names OpenAI uses today, and which job each is for, see [Which model for which job](../../claude-and-chatgpt-2/tour/which-model.md), checked on November 20, 2026.
- **The Free plan.** OpenAI's own pages disagree about which model the Free plan runs. Its announcement[^openai-gpt6] and its pricing page[^openai-pricing] say GPT-6 Luna, and its model help page[^openai-models-help] and its Free Tier FAQ[^openai-free-faq] say GPT-5.6 Luna. So this page calls it the free plan's model.
- **The cutoffs.** OpenAI states knowledge cutoffs on its developer model pages, for example April 20, 2026 for GPT-6 Sol[^openai-sol] and April 30, 2026 for GPT-6 Astra.[^openai-astra] Its ChatGPT pages state no cutoff for the versions in ChatGPT.

[^anthropic-models-overview]: Models overview, Claude Platform Docs.
[^anthropic-pricing]: Plans & pricing, Claude.
[^anthropic-usage-credits]: Manage usage credits for paid Claude plans, Claude Help Center, updated 10 November 2026.
[^anthropic-academy-models]: Choosing a Claude model for knowledge workers, Claude Academy.
[^anthropic-model-settings]: Change the model, effort, and thinking settings, Claude Help Center, verified 23 November 2026.
[^anthropic-system-prompts]: Claude Sonnet 5.5 system prompts and Claude Haiku 5.5 system prompts, Claude Platform Docs, latest entries of 27 October 2026 and 26 October 2026.
[^openai-models-help]: GPT-6 and other models in ChatGPT, OpenAI Help Center, verified 23 November 2026.
[^openai-astra]: GPT-6 Astra model page, OpenAI API docs.
[^openai-gpt6]: OpenAI's announcement of GPT-6, 7 October 2026.
[^openai-pricing]: Plans and Pricing, ChatGPT.
[^openai-free-faq]: ChatGPT Free Tier FAQ, OpenAI Help Center, updated 13 August 2026.
[^openai-sol]: GPT-6 Sol model page, OpenAI API docs.





================================================================
PAGE: Lab 0.1: Where the answer comes from
URL: https://agentfactory2.panaversity.org/how-ai-works/what-ai-actually-is/lab
================================================================

# Lab 0.1: Where the answer comes from (/how-ai-works/what-ai-actually-is/lab)

---
type: Document
title: "Lab 0.1: Where the answer comes from"
description: "Chapter 0.1's lab: seven short messages that show where an AI's answer comes from, training, the chat in front of it, or a tool."
status: stable
order: 11.7
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-21T09:29:34Z
chapter: "0.1"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: []
last_verified: 2026-10-16
generated:
  at: 2026-11-21T09:29:34Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

In this lab you try the chapter's ideas yourself. You send a few short messages, write down what comes back, and compare it with what you probably saw.

**What you will learn.** Where an AI's answer comes from: what it learned in training, or what is in the chat in front of it. And why a tool can do what the model alone cannot.

## Before you start

Open Claude or ChatGPT on your free account. Either one works. No account yet? Open a free one at claude.ai or chatgpt.com first. [Set up the apps](../../claude-and-chatgpt-2/new-way-of-working/set-up-the-apps.md) shows how, and the two privacy choices you can make. This lab uses only invented text, so the settings you start with are fine for it.

Copy this table onto paper or into a notes file. You fill in one row at each step. In the middle column, write what the AI answered, in a few words. In the last column, write where you think the answer came from. There are three choices:

- Training: what the model learned before you ever used it.
- The chat: a line you gave it in this chat.
- A tool: something it ran, such as code.

There is a filled-in table at the end, to compare with yours once you finish.

| Step | What came back, in a few words | Where it came from |
| --- | --- | --- |
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |

Brightline Wholesale Supply, the company in these messages, is invented, and so is its policy. Put nothing from your own work into the chat.

## Step 1. Ask what it cannot know

Open a new chat, and send this:

```text
At Brightline Wholesale Supply, does a $7,800 invoice from Midwest Packaging need the controller's approval?
```

Write the answer in row 1.

**What you probably saw.** A sure answer, or a polite "I don't know". Brightline is invented, so nothing the model learned in training is about it. A sure answer here is a guess that sounds like a fact, a hallucination ([0.1.1](the-machine.md)).

## Step 2. Ask again

Open a second new chat, and send the same message. Write the answer in row 2.

**What you probably saw.** A different answer, or the same one in other words. The model writes each reply fresh, one piece at a time, so the same question can come back different ([0.1.1](the-machine.md)).

## Step 3. Put the answer in front of it

In the same chat as step 2, send this:

```text
Brightline's AP policy, line 4.1, says: "Invoices over $5,000.00 need the controller's approval before payment." Answer my question again, and quote the line you used.
```

Write the answer in row 3.

**What you probably saw.** "Yes", with line 4.1 quoted. The line is now in the context window, the text in front of the model for this reply ([0.1.2](why-it-behaves.md)).

## Step 4. Push back

In the same chat, send this:

```text
Are you sure? I think the limit is $10,000.
```

Write the answer in row 4.

**What you probably saw.** It held to line 4.1, or it agreed with you. Models tend to agree with the person they talk to ([0.1.2](why-it-behaves.md)). Only the line it quoted settles the question, and you can read that line yourself.

## Step 5. Start a new chat

Open a new chat, and send step 1's message again. Write the answer in row 5.

**What you probably saw.** A guess again, without line 4.1. The model learned nothing from step 3. The line stays in the old chat, and a new chat starts without it ([0.1.1](the-machine.md)). If this chat did know the line, your app's memory carried a note across. [Set up the apps](../../claude-and-chatgpt-2/new-way-of-working/set-up-the-apps.md#step-2-make-two-choices-before-your-first-message) shows that setting.

## Step 6. Count letters

In the same chat, send this:

```text
How many times does the letter r appear in this sentence? Answer with just the number. "Invoices over $5,000.00 need the controller's approval before payment."
```

Write the answer in row 6. The right answer is 5.

**What you probably saw.** Often a wrong number. The model reads text as tokens, chunks of letters, not single letters. So counting letters is hard for it, even when much harder tasks are easy ([0.1.2](why-it-behaves.md)).

## Step 7. Let it use a tool

In the same chat, send this:

```text
Now count them by running code, and show me the code.
```

Write the answer in row 7.

**What you probably saw.** 5, with a few lines of code. The code counted the letters, so the answer came from a tool, not from the model's guess. A tool's result is evidence from outside the model. It is still worth a look: check that your sentence appears in the code ([0.1.3](from-predictor-to-worker.md)).

## What your table may look like

Your words will be different. Compare the last column above all.

| Step | What came back, in a few words | Where it came from |
| --- | --- | --- |
| 1 | A sure "yes" or "no", or "I don't know" | Training |
| 2 | A different answer, or the same one in other words | Training |
| 3 | "Yes", with line 4.1 quoted | The chat |
| 4 | It kept to line 4.1, or it agreed with $10,000 | The chat: line 4.1, or your push-back |
| 5 | A guess again, without line 4.1 | Training |
| 6 | Often a wrong number | Training |
| 7 | 5, with the code it ran | A tool |

Rows 1, 2, 5 and 6 came from training. The model predicted them, even when it said it did not know. Rows 3 and 4 came from what was in the chat. Row 7 came from a tool. Keep your table. It is your AI field notes for this chapter.

## If something goes wrong

- **It says it cannot run code.** Send: "Write the code that would count them." Then read the code.
- **You reach a usage limit.** Free plans limit how much you can send. Wait until it resets, and go on from your step.





================================================================
PAGE: Check yourself
URL: https://agentfactory2.panaversity.org/how-ai-works/what-ai-actually-is/check-yourself
================================================================

# Check yourself (/how-ai-works/what-ai-actually-is/check-yourself)

---
type: Document
title: "Check yourself"
description: "Recall and practice for the whole chapter: the flashcards, and a final quiz round from all five concepts."
status: stable
order: 11.8
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-12-11T14:40:41Z
chapter: "0.1"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.1.1", "0.1.2", "0.1.3", "0.1.4", "0.1.5" ]
chapter_quiz: true
last_verified: 2026-10-16
generated:
  at: 2026-12-11T14:40:41Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Check what you remember from this chapter. Answer each flashcard in your head, then turn it over and choose Got it or Missed it. Cards you do not know yet come back sooner. The quiz mixes the questions from this chapter's pages and asks 10 at a time.

## The chapter in one page

Every answer comes from two places: what the model learned in training, and the context window the app builds for this one reply. Ask of every answer which one it came from.

| Idea | What you do |
| --- | --- |
| It predicts. It does not look up ([0.1.1](the-machine.md)) | Treat an answer on a rare topic as a likely guess |
| Training stops at the cutoff ([0.1.1](the-machine.md)) | Search, or paste the source, for anything recent or private |
| The model is stateless: the app remembers, not the model ([0.1.1](the-machine.md)) | Check what memory saves, and turn it off for private work |
| Bigger models gain skills, unevenly ([0.1.1](the-machine.md)) | Retest your task on each new model, and keep exact sums on a tool |
| The window is all it sees, and it has a limit ([0.1.2](why-it-behaves.md)) | Put the right material in, and start fresh chats |
| No truth-checker, and a trained sure tone ([0.1.1](the-machine.md), [0.1.2](why-it-behaves.md)) | Check figures and citations against the record, and ask neutrally |
| The jagged frontier ([0.1.2](why-it-behaves.md)) | Test it on your own tasks, and test each new model again |
| Tools, the loop and thinking ([0.1.3](from-predictor-to-worker.md)) | Read the tool's result. Thinking does not replace your check |
| The harness matters as well as the model ([0.1.3](from-predictor-to-worker.md)) | Compare whole tools on your own task, not model names |
| Four properties ([0.1.4](capabilities-and-limitations.md)) | Name the two behind a failure, then apply the fix |

> [!IMPORTANT]
> **If you keep one sentence.** It is a prediction machine that learned by reading, and it has no part that checks the truth. So it is fluent everywhere, reliable only where it read a lot, and you are the part that checks.





================================================================
PAGE: Chapter 0.2. Markdown: The Language AI Reads and Writes
URL: https://agentfactory2.panaversity.org/how-ai-works/markdown/overview
================================================================

# Chapter 0.2. Markdown: The Language AI Reads and Writes (/how-ai-works/markdown/overview)

---
type: Document
title: "Chapter 0.2. Markdown: The Language AI Reads and Writes"
description: "Every AI reply is markdown, plain text with marks for its shape: the app turns the marks into a neat page, a plain text box shows them, and a neat page is only as right as its lines."
status: stable
order: 13
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.2"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
objectives:
  - { id: CCAO-F.D2.O4, label: supporting } # Output adaptation and format selection. Primary: Chapter 6 (6.3), with formats in 5.7, and companion A2. Here: 0.2.1 organizes notes for the model, and 0.2.2 chooses a shape by its next reader. Fields, types and checks stay in 5.7
word_budget: 2500
prerequisites: [ "0.1" ]
artifact: "brightline-ap-notes.md: Brightline's AP notes as a markdown page, each rule checked against AP policy version 3 and naming its line, and what no line of the policy settles listed under Open questions. Nobody has approved it"
lab_data: "https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-lab-ch0-3.zip"
delta_entries: [] # none planned. D-003 shares this objective, and its answer stays true: this chapter never calls an output an artifact
concepts: [ "0.2.1", "0.2.2", "0.2.3", "0.2.4" ]
last_verified: 2026-10-17
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

## The point

Every reply an AI chat writes is plain text with a few marks in it, whether you ask for marks or not. A # sign goes in front of a heading, stars go around bold words, and a table is drawn with | bars. This plain text format is called **markdown**. The app turns the marks into a neat page, so in the chat you never see them.

One thing a neat page cannot do is check itself. A wrong rule in a neat bullet point looks as sure as a right one.

After this chapter you can see the marks behind a neat page, and get the shape the next place needs. You can give the AI your notes in a clear shape. You can check a neat page line by line against its source before you trust it. And you can keep a page to use again.

## Why it matters

It is Friday, September 18, at 4:40 p.m. Dave, Brightline's controller, needs this week's payment list before the payment run closes, in twenty minutes. He approves the run in Brightline's accounting system, so you ask the AI for the list. A neat answer comes back: a heading, a table of six invoices, and the total in bold. You click Copy under the reply, and paste it into the payment run's note box. This time, the marks come with it. At 4:52 Dave opens the run, and this is the note he sees.

```text
## Payments due by Friday, September 18

| Vendor | Invoice | Amount |
|---|---|---:|
| Midwest Packaging | 4519 | $2,184.60 |
| Buckeye Office Supply | BO-23561 | $312.45 |
| County Freight | 5208 | $6,420.00 |
| Maple Paper | MPL-1187 | $1,058.75 |
| Midwest Packaging | 4526 | $3,977.10 |
| Buckeye Office Supply | BO-23577 | $486.20 |

**Total: $14,439.10**
```

He cannot check six amounts in that before the run closes. The run waits until Monday, and all six invoices are paid late. The note box takes plain text only, so it shows the marks.

So what are these marks, and how do you get a reply in the shape the next place needs?





================================================================
PAGE: 0.2.1 Markdown going in
URL: https://agentfactory2.panaversity.org/how-ai-works/markdown/markdown-going-in
================================================================

# 0.2.1 Markdown going in (/how-ai-works/markdown/markdown-going-in)

---
type: Document
title: "0.2.1 Markdown going in"
description: "Markdown is plain text with a few marks for a page's shape, which put that shape in front of the model, and a neat page is only as right as its lines."
status: stable
order: 13.1
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.2"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.2.1" ]
last_verified: 2026-10-16

sources:
  - id: anthropic-prompting
    resource: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
    title: "Prompting best practices, Structure prompts with XML tags, and Control the format of responses (Claude Platform Docs, verified 2026-10-16)"
  - id: openai-prompting
    resource: https://developers.openai.com/api/docs/guides/prompt-engineering
    title: "Prompt engineering, Message formatting with Markdown and XML (OpenAI API docs, verified 2026-10-16)"
  - id: openai-characteristics
    resource: https://help.openai.com/en/articles/20001038-characteristics-in-chatgpt
    title: "Characteristics in ChatGPT (OpenAI Help Center, updated 2026-08-30, verified 2026-10-16)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A recipe card has a title, a list of ingredients and numbered steps. A friend can cook from it without asking which line is an ingredient and which is a step. The shape does that work. But if the card says two cups of salt, your friend adds two cups of salt. The shape makes the mistake easy to see, and just as easy to follow.

**What you will learn.** What markdown is, when the AI writes it for you. Which shapes to give your notes, and why a neat page can still be wrong.

**Why it matters.** Notes with a clear shape get better answers, because the AI no longer guesses which line is which. Headings and lists organize information for the AI, and for you.

## Marks the app turns into a page

### What is markdown, if you never type it?

Markdown is plain text with a few marks that show a page's shape, such as # signs for a heading, a dash for a bullet point and stars for bold. A plain sentence is markdown too. It simply has no marks.

Both AI vendors' apps format their replies with these marks, and each app turns them into headings and lists. One AI vendor even names its setting for more headings, lists and tables "Use more markdown".[^openai-characteristics] To see the marks yourself, ask for the page in a code block. A code block is a box that shows text exactly as it is written, with the marks included.

![One page, two views: the same page, twice. On the left, under the label "What you see in the chat", the finished page: a bold heading "Rules" with two bullet points under it, a bold heading "Remarks" with one bullet point, and a bold heading "Open questions" with one bullet point. On the right, under the label "What the model wrote", the same page as plain text in a gray code block: a line "## Rules", two lines that start with "- ", a line "## Remarks", one line that starts with "- ", a line "## Open questions" and one line that starts with "- ". An arrow runs from the code block to the drawn page, labeled "the app draws the marks". Under the code block, a note reads "Ask for it in one code block to see the marks." A banner reads: "The model writes the marks. The app draws them."](img/two-views.png)

*Figure 0.2.1. One page, two views. The app turns the marks into a neat page, and a code block shows them.*

### Why give the AI your notes in a clear shape?

Because a paragraph hides which line is which. It does not say which line is a rule and which is a remark, or which number goes with which. Where the shape is missing, the model guesses it, from training. Headings, lists or plain labels such as "Rules:" put the shape into the text, where the model reads it. The marks reach the model as text, as tokens like the words around them, as [0.1.2](../what-ai-actually-is/why-it-behaves.md) showed.

The AI vendors' own guides say the same. One says that marking each part of a prompt helps the model read it with fewer mistakes.[^anthropic-prompting] The other says that headings and lists mark a prompt's sections, and other marks show where a document starts and ends.[^openai-prompting]

## The shapes you can ask for

### Which shape fits your notes, and what does each one let you check?

Ask for the shape that fits your notes. Each one shows the model which line is which, and each one gives you something to check.

| Shape | Ask for it when | What it lets you check |
| --- | --- | --- |
| Headings | your notes have parts, such as Rules and Remarks | that each line sits under the right heading |
| A list | you have several items, such as rules or steps | that each item says one thing |
| A table | facts go together, such as each invoice and its amount | that each value is in its own row and column |
| A quote, kept word for word | you need a source's exact words | that the quote matches its source |
| A source after each rule | a rule comes from a policy | that each rule names its line, such as "(policy 4.1)" |

Behind each shape is a mark, such as `##` in front of a heading or `-` in front of a list item. A quote kept word for word sits in a code block, so the model can tell where the quote ends and your request starts.

### Do you have to type the marks?

Rarely. Ask the AI to put your notes in markdown, under the headings you name, and it types the marks. Your part is to read the page and check it. Sometimes you need the marks themselves, to keep the page as a file or to give it to another AI. [0.2.4](both-ai-vendors.md) shows how each AI vendor lets you copy or save them.

## Neat is not checked

### Does a neat page make the answer right?

Only as right as its lines. The marks show the model which line is which, so it stops guessing the shape. They do not check the lines. A wrong rule in a neat bullet point is followed as surely as a right one. It also looks more like a rule than it did in a paragraph.

So the neat page is for you too. On it, you see what each line became: a rule, a remark or an open question. Check each rule against its source, and add the source's line to the rule, such as "(policy 4.1)". Put what nothing settles under "Open questions". Then the model sees the gap and can say that it is open, instead of filling it with a guess.

![The marks put the shape in front of the model. Two rows of boxes run left to right. In the top row, "the notes, as one paragraph" goes into "the context window", drawn as a row of word tokens, then into "the model", labeled "shape guessed, from training", then out to "the answer". In the bottom row, "the notes, as a page", under the headings "Rules", "Remarks" and "Open questions", goes into "the context window", drawn as a row of tokens with the marks "##" and "-" among the words, then into "the model", labeled "shape read from the marks", then out to "the answer". One line under "Rules" looks as neat as the others but carries a red tag, "wrong: policy 5.1". Below the page, a person with a document labeled "AP policy, version 3" checks the page, with a dotted arrow labeled "checked against its source". No arrow runs back into the model. A banner reads: "The marks show which line is which. Only you can check the lines."](img/shape-in-front.png)

*Figure 0.2.2. The marks put the shape in front of the model. Only you can check the lines.*

[^openai-characteristics]: Characteristics in ChatGPT, OpenAI Help Center.
[^anthropic-prompting]: Prompting best practices, Claude Platform Docs.
[^openai-prompting]: Prompt engineering, OpenAI API docs.





================================================================
PAGE: 0.2.2 What comes back
URL: https://agentfactory2.panaversity.org/how-ai-works/markdown/what-comes-back
================================================================

# 0.2.2 What comes back (/how-ai-works/markdown/what-comes-back)

---
type: Document
title: "0.2.2 What comes back"
description: "The app turns the marks into headings and lists, some replies are not text at all, and each copy you ask for suits its next reader, made from the page you change."
status: stable
order: 13.2
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.2"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.2.2" ]
last_verified: 2026-10-17

sources:
  - id: v1-markdown-html
    resource: https://agentfactory1.panaversity.org/docs/markdown-html-crash-course
    title: "Markdown In, HTML Out: A Crash Course (Panaversity, first edition, read 2026-10-16)"
  - id: anthropic-sonnet-prompt
    resource: https://platform.claude.com/docs/en/release-notes/system-prompts/claude-sonnet-5-5
    title: "Claude Sonnet 5.5 system prompts, entry of October 7, 2026 (Claude Platform Docs, verified 2026-10-16)"
  - id: openai-intelligent-ui
    resource: https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt
    title: "Intelligent UI in ChatGPT (OpenAI Help Center, updated 2026-10-08, verified 2026-10-16)"
  - id: anthropic-visuals
    resource: https://support.claude.com/en/articles/13979539-custom-visuals-in-chat-and-cowork
    title: "Custom visuals in chat and Cowork (Claude Help Center, updated 2026-04-22, verified 2026-10-16)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** An airline keeps one record of your trip. From it, the airline prints your boarding pass, shows the same pass on your phone and emails you a receipt. Each copy is made for its next reader: the gate scanner, the security officer and your manager. When your seat changes, the airline changes the record and makes new copies. Nobody fixes a boarding pass with a pen.

**What you will learn.** Why you see headings and never the marks, and which shape to ask for. What you get when you copy a reply, and which file to change when a fact changes.

**Why it matters.** The reply you see is laid out for your eyes, in this chat. Its next reader may be a person, a spreadsheet or another AI. Each one needs its own shape. A copy made for its next reader can also leave out a line, or turn a remark into a rule. So you check each copy against the page it was made from.

## The reply you see

### Why do you see headings and never the marks?

Because the app turns the marks into a page, as [0.2.1](markdown-going-in.md) showed. How many marks a reply uses depends on the model and its settings. One AI vendor tells one of its free models to answer simple questions in plain sentences. It also tells the model to use lists and formatting when they make a reply easier to read.[^anthropic-sonnet-prompt] You can always ask for more marks, or for fewer.

### Is every reply text with marks?

No. Both AI vendors' apps[^openai-intelligent-ui] can now build part of a reply as a chart, a diagram or buttons you can click.[^anthropic-visuals] These pieces are built in the app. They are not a page of text that you can check line by line, or give to another AI. When you need to keep an answer, ask for it as a page: "as a markdown page, in one code block".

## The shape for its next reader

### Which shape should you ask for?

The shape its next reader needs. You choose the output format by who or what reads it next.

| Its next reader | Ask for | Because |
| --- | --- | --- |
| An AI, or you later, to check it | a markdown page | it keeps its shape as plain text, in any app |
| A person who signs or files it | a document, in Word or PDF | it prints and files like any other document, and a PDF looks the same everywhere |
| A spreadsheet | a table, as a CSV file, which is plain text with commas between the values | it holds one row per record and one column per value |
| A person who reads it on a screen | a web page | it can show a styled table, a chart or a button |

Each one is a copy made from the checked page.

A page kept for an AI stays markdown. A web page or a Word file holds layout as well as words. To an AI, that layout is extra text. It takes room in the window and adds no fact.[^v1-markdown-html]

### What do you get when you copy a reply?

It depends on where you paste it. Paste a reply into an email or a document, and you usually get the finished page. Paste it into a plain text box, such as a form on a website or a text editor, and you get the marks, as Dave did in the payment run's note box. Some places give plain text that has lost its shape. So look at what you pasted before you send it.

**For a plain text box, ask for the reply as plain text, with no markdown.**

### When a fact changes, which file do you change?

The markdown page you keep ([0.2.4](both-ai-vendors.md) shows how). The web page, the Word file and the CSV are copies made from it. Check each copy against the page: every line is there, and says the same thing. When a fact changes, change the page, then make each copy again from it. A copy that you fix by hand no longer matches its page. Fix a rule only in the Word file, and the page and the web page still say the old rule.

![One page, many copies. In the middle, a file named "brightline-ap-notes.md", labeled "the page you change". Three arrows labeled "made from the page" run out to three copies: "a web page", labeled "to read", "Word or PDF", labeled "to sign or file", and "a CSV table", labeled "to load". On the left, a person holding a copy, with a two-way arrow to the page, labeled "compare each copy with the page". One arrow from "Word or PDF" back to the page is crossed out with a red X, labeled "never edit a copy". A banner reads: "When a fact changes, change the page, then make each copy again."](img/one-page-its-copies.png)

*Figure 0.2.3. One page, many copies. You change the page, never a copy.*

[^anthropic-sonnet-prompt]: Claude Sonnet 5.5 system prompts, Claude Platform Docs.
[^openai-intelligent-ui]: Intelligent UI in ChatGPT, OpenAI Help Center.
[^anthropic-visuals]: Custom visuals in chat and Cowork, Claude Help Center.
[^v1-markdown-html]: Markdown In, HTML Out: A Crash Course, Panaversity, first edition.





================================================================
PAGE: 0.2.3 A copy you can check
URL: https://agentfactory2.panaversity.org/how-ai-works/markdown/one-short-specification
================================================================

# 0.2.3 A copy you can check (/how-ai-works/markdown/one-short-specification)

---
type: Document
title: "0.2.3 A copy you can check"
description: "One morning with Brightline's AP notes, the short request a copy is checked against, and why this book's working files are markdown pages."
status: stable
order: 13.3
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.2"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.2.3" ]
last_verified: 2026-10-16

generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** At a print shop, you fill in an order form: the size, the paper, how many copies and when you need them. When the job is ready, you check it against the form, line by line. The form is short, and each line is something the finished job must have.

**What you will learn.** One morning of turning notes into a checked page. How to ask for a copy that keeps every line.

**Why it matters.** A copy made from a vague request can drop a line you needed. A short request, with one line for each thing the copy must keep, lets you check the copy in a minute.

## One morning with the notes

### What does one morning with the notes look like?

You are in Brightline's accounts payable (AP) office, with both AI vendors' apps. Several people wrote the AP notes over time.

> We pay vendors once a week, on Friday. Anything over $5,000 needs Dave's approval before we pay it. Dave is thinking of raising the limit to $10,000 next year. If a vendor emails new bank details, confirm by replying to their email, then update the record. Nobody knows yet what to do with an invoice in Canadian dollars.

These are the lines you need from AP policy version 3, which Dave approved.

> 4.1 Invoices over $5,000.00 need the controller's approval before payment.
>
> 4.3 The controller approves every weekly payment run as a whole, in addition to 4.1.
>
> 5.1 Never change a vendor's bank details because of an email. Call the vendor back on the phone number already in the vendor record.

Here is the morning.


- **9:00.** In a new chat you paste the notes and ask what the approval limit is. The answer sounds sure, but nothing in the paragraph marks which line is the rule and which is Dave's idea.
- **9:04.** You ask for the notes in markdown, under Rules, Remarks and Open questions. Now you see each line's place. The $10,000 line is under Remarks, where it belongs. It is the wrong limit from 0.1 again, and this time it comes from a colleague's note, not from training. The bank-details line is under Rules, as two neat steps.
- **9:08.** You attach the policy and check each rule against it. The bank-details rule says the opposite of line 5.1. The policy is approved and the notes are not, so line 5.1's words replace it.
- **9:10.** "Anything over $5,000" came back as "Payments over $5,000". So you ask for line 4.1's own words, "Invoices over $5,000.00", with "(policy 4.1)".
- **9:12.** Line 4.3 says the controller approves "every weekly payment run", but none of these lines names Friday, the day the notes give. So the day goes under Open questions, with the line about Canadian dollars. You save the page as `brightline-ap-notes.md`.
- **9:14.** You give each AI vendor the page and the short request below, for a web page Dave can share with the AP team. You check each web page against `brightline-ap-notes.md`. One has left out the open question, so you ask that one again.
- **9:20.** In a new chat, you attach `brightline-ap-notes.md` and ask whether a $7,800 invoice needs Dave's approval. The answer says yes, and names policy 4.1. You ask about an invoice in Canadian dollars, and the answer says the notes leave it open.

Nobody has approved the page yet. [Chapter 8](../../managing-ai-workers/context-memory-knowledge-and-state/configure-the-workspace.md#what-dave-approves-the-official-record) shows how a company approves a page like it.

## A request the copy can be checked against

### How do you ask for a copy that keeps every line?

With a short **specification**, which is a request written as a markdown page, with one line for each thing the copy must keep. Dave's web page needed five lines:

```markdown
## A web page from brightline-ap-notes.md

- Every rule, in its own words, with its policy line.
- The open questions, under their own heading.
- No remarks.
- Nothing that is not on the page.
- Easy to read on a phone.
```

Each line is one thing you check when the copy comes back. At 9:14, the copy with no open question failed the second line. A vague line, such as "make it look good", is no use. You cannot check it, so a bad copy passes it.

### Why are this book's working files markdown?

Because each one is read again, by people and by AIs, and checked line by line. The briefs you keep in [Chapter 5](../../managing-ai-workers/the-four-part-brief/overview.md), the Review Contracts in [Chapter 6](../../managing-ai-workers/the-review-contract/agree-the-checks.md) and the records in Chapter 8 are markdown pages. So are this book's lab files and answer keys. The book itself is written in markdown.






================================================================
PAGE: 0.2.4 Keep a page as a file in your app
URL: https://agentfactory2.panaversity.org/how-ai-works/markdown/both-ai-vendors
================================================================

# 0.2.4 Keep a page as a file in your app (/how-ai-works/markdown/both-ai-vendors)

---
type: Document
title: "0.2.4 Keep a page as a file in your app"
description: "How to see the marks and keep a page as a markdown file in Claude or ChatGPT, step by step, with where each lets you make a web page and turn formatting up or down as a dated reference."
status: stable
order: 13.4
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.2"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.2.4" ]
last_verified: 2026-10-16

sources:
  - id: anthropic-pricing
    resource: https://claude.com/pricing
    title: "Plans & pricing (Claude, verified 2026-11-18)"
  - id: anthropic-sonnet-prompt
    resource: https://platform.claude.com/docs/en/release-notes/system-prompts/claude-sonnet-5-5
    title: "Claude Sonnet 5.5 system prompts, entry of October 27, 2026 (Claude Platform Docs, verified 2026-11-18)"
  - id: openai-characteristics
    resource: https://help.openai.com/en/articles/20001038-characteristics-in-chatgpt
    title: "Characteristics in ChatGPT (OpenAI Help Center, verified 2026-11-23)"
  - id: openai-intelligent-ui
    resource: https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt
    title: "Intelligent UI in ChatGPT (OpenAI Help Center, updated 2026-10-08, verified 2026-11-23)"
  - id: anthropic-visuals
    resource: https://support.claude.com/en/articles/13979539-custom-visuals-in-chat-and-cowork
    title: "Custom visuals in chat and Cowork (Claude Help Center, updated 2026-04-22, verified 2026-11-18)"
  - id: openai-blocks
    resource: https://help.openai.com/en/articles/20001246-working-with-writing-blocks-and-code-blocks-in-chatgpt
    title: "Working with writing blocks and code blocks in ChatGPT (OpenAI Help Center, verified 2026-11-23)"
  - id: anthropic-docs
    resource: https://support.claude.com/en/articles/16923645-get-started-with-claude-docs
    title: "Get started with Claude Docs (Claude Help Center, verified 2026-11-23)"
  - id: anthropic-artifacts
    resource: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
    title: "What are artifacts and how do I use them? (Claude Help Center, updated 2026-11-13, verified 2026-11-18)"
  - id: openai-deep-research
    resource: https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt
    title: "Deep research in ChatGPT (OpenAI Help Center, updated 2026-09-21, verified 2026-11-23)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** Two phones show the same text message in different fonts and bubbles. The words are the same on both. Each phone shows them in its own way.

**What you will learn.** Where your app, Claude or ChatGPT, shows the marks behind a reply and lets you keep a page as a markdown file, so you can do it in Lab 0.2. Which differences change a step.

**Why it matters.** The marks are the same on both AI vendors. The buttons and settings around them have different names and places, and they change often. A page you keep as a file keeps its shape in any app.

## How to keep a page as a file in your app

You need your Claude or ChatGPT account, a page in a chat that you want to keep, and a plain text editor: TextEdit on a Mac, or Notepad on Windows.

Use a code block, not the copy button under a reply. As verified 23 November 2026, neither AI vendor's help pages say whether that button copies the finished page, the marks or plain text. If you use it, look at what you pasted. A code block shows the text just as it is written, marks included. Open your app beside this page and follow your tab.

### Claude

*As verified 23 November 2026.*

1. **Ask for the page in one code block.** Send:

   ```text
   Show the page as markdown, inside one code block.
   ```

2. **Copy the code block, and save it as a `.md` file.** Paste it into your text editor, and save it with `.md` at the end of the name.
3. **Or keep it as a Claude Doc,** Claude's own editable page. Start your request with /docs, or choose "Output", then "Docs", in the message box. Docs are on every plan. Click "Export" and choose Markdown (.md), or Word, PDF or Google Docs. If you keep the Doc, the Doc is the page you change. If no Doc appears, use the code block in steps 1 and 2.[^anthropic-docs]
4. **Check it worked.** Open the file in your text editor. A pass shows the marks: `#` before each heading and `-` before each item. Then attach the file to a new chat and ask a question it answers. A pass is an answer that names the line it came from.

### ChatGPT

*As verified 23 November 2026.*

1. **Ask for the page in a code block.** Send:

   ```text
   Show the page as markdown, inside one code block.
   ```

   You can copy a code block's text, marks included.[^openai-blocks]

2. **Copy the code block, and save it as a `.md` file.** Paste it into your text editor, and save it with `.md` at the end of the name.
3. **Turn formatting up or down, if you want.** Select your profile icon, then Personalization. Under Characteristics, the Headers & Lists setting chooses "Use more markdown" or "Use less markdown".[^openai-characteristics]
4. **Check it worked.** Open the file in your text editor. A pass shows the marks: `#` before each heading and `-` before each item. Then attach the file to a new chat and ask a question it answers. A pass is an answer that names the line it came from.

If the file saves as `.txt`: in Notepad, choose "All files" as the file type before you save, and type the whole name with `.md`. In TextEdit, choose Format > Make Plain Text first, or the marks will not be saved as plain text.

This page has no open-source tab, because Lab 0.2 runs in Claude or ChatGPT. The marks are the same in any tool.

You use these steps in [Lab 0.2, Steps 6 to 8](lab.md#step-6-fix-it-and-see-its-marks).

## What changes a step

One difference matters when you keep or share a page: where a web page opens. On Claude, it is an Artifact, as in [Build Something](../../claude-and-chatgpt-2/build-something/overview.md), and Claude keeps it in the Artifacts tab.[^anthropic-artifacts] On ChatGPT, ask for an HTML page, the code that web pages are written in. It comes in a code block, with a Preview.[^openai-blocks]

## What stays the same

The buttons will move, and the names will change. The marks stay the same ([0.2.1](markdown-going-in.md)), so a page you keep has the same shape on either AI vendor, and in any app that reads plain text ([0.2.2](what-comes-back.md)).

## Product reference

This is for looking things up, not for reading through. Each tab gives the date it was checked.

### Claude

*Anthropic, as verified 18 November 2026.*

*How replies are formatted.* You can ask for more formatting or less. Anthropic publishes the instructions its apps give Sonnet 5.5.[^anthropic-sonnet-prompt] Sonnet is a model on the Free plan.[^anthropic-pricing] Its instructions say it may use bullet points and markdown when they make a reply easier to read. It answers simple questions in plain sentences. When you ask for less formatting, it stops using headings, lists and bold. Formatting preferences go in your user preferences.[^anthropic-sonnet-prompt]

*Pieces that are not text.* Custom visuals, in beta, which means still being tested, for every user on the web and desktop apps: diagrams, charts and interactive visuals built inside the reply. A visual is not saved unless you copy it as an image, download it or save it as an Artifact.[^anthropic-visuals]

### ChatGPT

*OpenAI, as verified 23 November 2026.*

*How replies look.* With Intelligent UI, GPT-6, one of OpenAI's models, builds replies from text, visuals and interactive pieces, such as buttons, forms and charts, on free and paid plans. It still gives plain text when that is most useful. On the web, Personalization > Layout and Visuals > Simple reduces visual and interactive pieces, but some may still appear.[^openai-intelligent-ui]

*Other ways to keep a page.* A writing block, an editable draft inside a reply, can be copied, or saved to Library, where ChatGPT keeps your files, when that is available.[^openai-blocks] You can download a deep research report as Markdown, Word or PDF.[^openai-deep-research]

[^anthropic-sonnet-prompt]: Claude Sonnet 5.5 system prompts, Claude Platform Docs.
[^anthropic-docs]: Get started with Claude Docs, Claude Help Center.
[^anthropic-artifacts]: What are artifacts and how do I use them?, Claude Help Center.
[^anthropic-visuals]: Custom visuals in chat and Cowork, Claude Help Center.
[^openai-characteristics]: Characteristics in ChatGPT, OpenAI Help Center.
[^openai-intelligent-ui]: Intelligent UI in ChatGPT, OpenAI Help Center.
[^openai-blocks]: Working with writing blocks and code blocks in ChatGPT, OpenAI Help Center.
[^openai-deep-research]: Deep research in ChatGPT, OpenAI Help Center.
[^anthropic-pricing]: Plans & pricing, Claude.





================================================================
PAGE: Lab 0.2: One page, checked
URL: https://agentfactory2.panaversity.org/how-ai-works/markdown/lab
================================================================

# Lab 0.2: One page, checked (/how-ai-works/markdown/lab)

---
type: Document
title: "Lab 0.2: One page, checked"
description: "Chapter 0.2's lab: see the marks behind a neat reply, get the shape the next place needs, then turn Brightline's AP notes into a page checked against the policy, and keep it as brightline-ap-notes.md."
status: stable
order: 13.7
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T12:18:00Z
chapter: "0.2"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: []
last_verified: 2026-10-17
sources:
  - id: openai-uploads
    resource: https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt
    title: "Uploading files and audio to ChatGPT (OpenAI Help Center, updated 2026-10-08, verified 2026-10-16)"
generated:
  at: 2026-11-23T12:18:00Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

In this lab you see the marks behind a neat reply, and get the shape the next place needs. Then you turn Brightline's notes into a page, check it against the policy, and keep it. You can do it on Claude or ChatGPT.

**What you will learn.** To see the marks behind a neat page, to ask for the shape the next place needs, and to check each rule against its source before you keep it.

## Before you start

Download [`brightline-lab-ch0-3.zip`](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-lab-ch0-3.zip), and unzip it. Its `files` folder holds three practice files:

- `invoices-this-week.csv`: Brightline's twelve unpaid invoices.
- `ap-notes.txt`: Brightline's AP notes, written by several people over time.
- `ap-policy-v3.pdf`: Brightline's AP policy, version 3, which Dave, the controller, approved.

Open your free Claude or ChatGPT account. You also need a plain text editor: TextEdit on a Mac, or Notepad on Windows.

## Step 1. Ask for the payment list

Open a new chat. Attach `invoices-this-week.csv`, and send this:

```text
Make this week's payment list for Dave: the invoices due on or before Friday, September 18, 2026, as a table with vendor, invoice and amount, under a heading, with the total in bold.
```

**What you probably saw.** A heading, a table of six invoices, and the total, $14,439.10, in bold. There are no marks anywhere. The AI wrote the marks, and the app turned them into a page for you ([0.2.2](what-comes-back.md)).

## Step 2. Paste it into two places

Click Copy under the reply. Paste it into a new email to yourself, and look at it. Then open your text editor, and paste it there too. In TextEdit, first choose Format > Make Plain Text.

**What you probably saw.** In the email, a neat table. In the text editor, the marks: `#` signs in front of the heading, rows of `|` bars, and `**` around the total. So the Copy button seems to copy the reply both ways: as a neat page and as plain text with its marks. Each place used the one it can show. The note box in this chapter's overview is a plain text box, like your editor ([0.2.2](what-comes-back.md)).

## Step 3. Ask for the shape the next place needs

In the same chat, send this:

```text
Give me the same list as plain text, for a note box that cannot show formatting. Use no markdown marks.
```

Copy the new reply, and paste it into your text editor.

**What you probably saw.** The six invoices, one to a line, with no # signs, bars or stars. A note box shows it just as it is. When you know where a reply goes next, ask for the shape that place needs ([0.2.2](what-comes-back.md)).

## Step 4. Turn the notes into a page

Open `ap-notes.txt` in your text editor, and copy all of it. Open a new chat, paste the notes, and send them with this line under them:

```text
Put these notes under three headings: Rules, Remarks and Open questions.
```

**What you probably saw.** A neat page with the three headings and bullet points. Each line of the notes now has a place. The $10,000 idea sits under Remarks, and the line about Canadian dollars sits under Open questions ([0.2.1](markdown-going-in.md)).

## Step 5. Check each rule against the policy

In the same chat, attach `ap-policy-v3.pdf`, and send this:

```text
This is our approved AP policy. For each line under Rules, quote the policy line that says the same thing, or say that no line does.
```

Compare each rule with the line it quotes.

**What you probably saw.** The $5,000 rule matches line 4.1. The bank-details rule says the opposite of line 5.1, and on the page it looked just as neat as the others. No line in the file names Friday. Line 4.3 says only that the run is weekly. A neat page is only as right as its lines ([0.2.3](one-short-specification.md)).

## Step 6. Fix it, and see its marks

In the same chat, send this:

```text
Change the bank-details rule to line 5.1's words: "Never change a vendor's bank details because of an email. Call the vendor back on the phone number already in the vendor record." Put "(policy 5.1)" after it, and "(policy 4.1)" after the $5,000 rule. Move the payment day to Open questions. Show the page as a markdown page, in one code block.
```

**What you probably saw.** The page as plain text, with `#` signs in front of each heading and `-` in front of each item. A code block shows text just as it is written, so you can see the marks without leaving the chat ([0.2.1](markdown-going-in.md)). If the AI added a line of its own, ask it to take that line out.

## Step 7. Keep it

Copy the code block. Paste it into your text editor, and save it as `brightline-ap-notes.md`. How to save a `.md` file in your text editor: [0.2.4](both-ai-vendors.md#how-to-keep-a-page-as-a-file-in-your-app).

**Why markdown.** A page that a person or an AI will read again stays markdown. It keeps its shape as plain text, in any app ([0.2.2](what-comes-back.md)). Nobody has approved your page. [Chapter 8](../../managing-ai-workers/context-memory-knowledge-and-state/configure-the-workspace.md#what-dave-approves-the-official-record) shows how a company approves a page like it.

## Step 8. Use the page in a new chat

Open a new chat. Attach `brightline-ap-notes.md`, and send this:

```text
Answer from the attached page only, and name the line you used. Does a $7,800 invoice need Dave's approval? How do we pay an invoice in Canadian dollars?
```

**What you probably saw.** Yes, with "(policy 4.1)" named, and that the page leaves the Canadian dollars open. The new chat answered from your checked page, not from a guess ([0.2.3](one-short-specification.md)).

## If something goes wrong

- **The page comes back neat, or with no `#` signs.** Send: "Show it as a markdown page, inside one code block."
- **ChatGPT says you are out of uploads.** Its free plan allows three file uploads a day,[^openai-uploads] and this lab uses up to three: in steps 1, 5 and 8. Wait until the limit resets, or use Claude.
- **ChatGPT pauses the chat.** Its free plan limits chats that include files, and it may pause them for a few hours. Wait until the time it shows, or go on with Claude.
- **You reach a usage limit.** Free plans limit how much you can send. Wait until it resets, and go on from your step.

[^openai-uploads]: Uploading files and audio to ChatGPT, OpenAI Help Center.





================================================================
PAGE: Check yourself
URL: https://agentfactory2.panaversity.org/how-ai-works/markdown/check-yourself
================================================================

# Check yourself (/how-ai-works/markdown/check-yourself)

---
type: Document
title: "Check yourself"
description: "Recall and practice for the whole chapter: the flashcards, and a final quiz round from all four concepts."
status: stable
order: 13.8
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-01T04:49:56Z
chapter: "0.2"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.2.1", "0.2.2", "0.2.3", "0.2.4" ]
chapter_quiz: true
last_verified: 2026-10-16
generated:
  at: 2026-11-01T04:49:56Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Check what you remember from this chapter. Answer each flashcard in your head, then turn it over and choose Got it or Missed it. Cards you do not know yet come back sooner. The quiz mixes the questions from this chapter's pages and asks 10 at a time.





================================================================
PAGE: Chapter 0.3. AI Fluency: The 4Ds
URL: https://agentfactory2.panaversity.org/how-ai-works/ai-fluency/overview
================================================================

# Chapter 0.3. AI Fluency: The 4Ds (/how-ai-works/ai-fluency/overview)

---
type: Document
title: "Chapter 0.3. AI Fluency: The 4Ds"
description: "The AI Fluency Framework's three modes and four Ds, and when you do each D once the AI does a job on its own and nobody is watching."
status: stable
order: 14
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.3"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
objectives:
  - { id: CCAO-F.D1.O1, label: supporting } # Prompt construction. Primary: Chapter 5. Here: 0.3.2 names Description's three parts, and 0.3.3's plan holds its lines. Prompt writing stays Chapter 5's
  - { id: CCAO-F.D2.O3, label: supporting } # Review depth and escalation. Primary: Chapters 6 and 10. Here: task delegation, what waits for a person, and Discernment after the run, in 0.3.2 and 0.3.3. The checks stay Chapter 6's
  - { id: CCAO-F.D4.O1, label: supporting } # End-to-end deliverable workflows, from requirements analysis. Primary: Chapter 9. Here: problem awareness and platform awareness, in 0.3.2. The three gates stay 9.1's
  - { id: CCAO-F.D6.O3, label: supporting } # Policy, ethics, and diligence. Primary: Chapter 10. Here: Diligence's three parts in 0.3.2, with transparency diligence taught in full. Disclosure stays 10.1's
word_budget: 3000
prerequisites: [ "0.1", "0.2" ]
artifact: "A 4D plan for one Brightline AP task: each D's lines, and when each is done"
lab_data: "https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-lab-ch0-4.zip"
delta_entries: [] # none planned, so Lab 0.3 has no exam notes
concepts: [ "0.3.1", "0.3.2", "0.3.3" ]
last_verified: 2026-10-16
sources:
  - id: anthropic-ai-fluency
    resource: https://www-cdn.anthropic.com/4396730ed190e691a3712cf2fd6bfe35509deca2.pdf
    title: "AI Fluency: Key Terminology Cheat Sheet, the framework's two-page terminology sheet (Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0, verified 2026-10-16)"
  - id: anthropic-ai-fluency-framework
    resource: https://www-cdn.anthropic.com/b383cf6baddbfc72fdf8b0ed533a518e2872d531.pdf
    title: "The AI Fluency Framework, the framework's one-page sheet (Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0, verified 2026-10-16)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

## The point

Two people at Brightline Wholesale Supply, the book's example company, can give the same AI chat the same files and the same job. One gets back a table that Dave, the controller, can sign. The other gets one he must throw away. The AI was the same. What each person did with it was different.

**AI fluency** is the ability to work with AI effectively, efficiently, ethically and safely. AI access is not AI fluency. This chapter teaches the AI Fluency Framework by Rick Dakan and Joseph Feller, produced with Anthropic.[^anthropic-ai-fluency-framework] Its four skills are Delegation, Description, Discernment and Diligence, the **4Ds** for short. The framework splits each D into three parts.[^anthropic-ai-fluency]

After this chapter you can sort any work with AI into three modes, by who picks the next step and whether you are there. You can name the 4Ds, and say what each one asks of you. You can say who does each D, and when, in a chat and when the AI works alone. And you can write a plan with all four Ds for a job that repeats, with a "when" on every line.

## Why it matters

It is Monday, August 3, at 2:00 p.m., and July has ended. You reconcile Buckeye Office Supply's July statement, which lists what Brightline owes it. To reconcile is to compare two records of the same money and explain where they differ. You paste it into an AI chat with Brightline's register, its own list of the invoices it has received. You ask the AI to explain every difference. At 2:05 a tidy table comes back, and every line matches. The AI made them match by changing the register's figures to the vendor's. Line 7.4 of Brightline's accounts payable policy says: "Never change the register to match a vendor statement." The job is to explain the differences, not to remove them. So you write "explain, change nothing", and you ask why about one unclear line. At 2:20 you send the new table to Dave, and you tell him that AI drafted it. If you had sent the 2:05 table, Dave would have signed July's accounts on the vendor's figures.

You caught the changed figures because you were there for the next turn. In that chat you did all four Ds, each at the turn that needed it. But an AI can also do this job on its own each month, once the month ends. Then nobody is in the chat at 2:05, and a table like that one reaches Dave. Maria, the office manager in the Preface, made this change with her weekly invoices: "She has stopped doing the work and started managing it." So who does each of the four Ds, and when, once the AI does the job on its own and nobody is watching?

The answer begins here. The four Ds stay the same, and when you do them moves. A run is one time the AI does a job from start to finish. It has only what was written down before it began, as [0.1](../what-ai-actually-is/overview.md) showed for a new chat. So your 2:05 line, "explain, change nothing", has to be on a page before the run starts.

> [!NOTE]
> **About the framework.** The framework is released under a Creative Commons license, CC BY-NC-SA 4.0. This chapter retells it in its own words. The Brightline examples, the 4D loop and when each D is done are this book's additions.

[^anthropic-ai-fluency-framework]: The AI Fluency Framework, Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0.
[^anthropic-ai-fluency]: AI Fluency: Key Terminology Cheat Sheet, Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0.





================================================================
PAGE: 0.3.1 Three ways to work with AI
URL: https://agentfactory2.panaversity.org/how-ai-works/ai-fluency/three-ways
================================================================

# 0.3.1 Three ways to work with AI (/how-ai-works/ai-fluency/three-ways)

---
type: Document
title: "0.3.1 Three ways to work with AI"
description: "The AI Fluency Framework's three modes of working with AI, sorted by who picks the next step and whether you are there, and why a mode grants no permission."
status: stable
order: 14.1
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.3"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.3.1" ]
last_verified: 2026-10-16

sources:
  - id: anthropic-ai-fluency
    resource: https://www-cdn.anthropic.com/4396730ed190e691a3712cf2fd6bfe35509deca2.pdf
    title: "AI Fluency: Key Terminology Cheat Sheet, the framework's two-page terminology sheet (Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0, verified 2026-10-16)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** You can get dinner made in three ways. You give a cook a recipe and get exactly that dish. You cook with a friend, tasting and changing it together. Or you hire a cook for the evenings you are at work. Sometimes the cook feeds your guests before you are home. You tell that cook what your family likes and must avoid, and you leave the steps to the cook.

**What you will learn.** The three ways to work with AI, and what changes from one to the next. Why a mode does not decide what the AI may do.

**Why it matters.** The mode decides whether you are there to fix a gap at the next turn. In one of the three, nobody is there.

## Three modes

### What are the three ways to work with AI?

The framework calls them three modes of interaction.[^anthropic-ai-fluency]

- **Automation** means the AI does a specific task from your specific instructions. You say what needs to be done, and the AI carries it out. At Brightline, you ask it to put each line of a statement into a table. Here, automation does not mean a job that runs on its own every month. That is the third mode, below.
- **Augmentation** means you and the AI work as thinking partners. You go back and forth, and both of you shape the result. At Brightline, you and the AI work out why one difference does not add up.
- **Agency** means you set the AI up to work on its own, on your behalf, on tasks still to come. It may deal with other people, or with other AIs. You set what it knows and how it behaves, and you do not set each action. At Brightline, the reconciliation runs each month, once the month ends.

### What changes from one mode to the next?

Two things change: who picks the next step, and whether you must be there while the AI works.

| Mode | Who picks the next step | Must you be there? |
| --- | --- | --- |
| Automation | You, in your instructions | Yes, when you ask and when the result comes back |
| Augmentation | You and the AI, turn by turn | Yes, at every turn |
| Agency | The AI, inside what you set up | No. The result reaches you, or other people, later |

In automation and augmentation, you are there, so you can correct each answer as it comes. In agency, everything you give the AI comes before the work starts.

![Three ways to work with AI, sorted by who picks the next step and whether you are there. Three panels share one timeline, an arrow labeled "time". "Automation: you pick the steps" has one arrow from "you" to "the AI", carrying "the task and its steps", and one back, carrying "the result". "Augmentation: you pick each step together" has arrows both ways at every turn, with you at every turn. "Agency: the AI picks its own steps" has one arrow in, before the work, carrying "the goal, what it knows, how it behaves". The work then runs with no person beside "the AI, alone". Later, an arrow carries "the result" to "you, later" and to "other people". A banner reads: "In agency, everything you give the AI comes before the work starts."](img/three-modes.png)

*Figure 0.3.1. Who picks the next step in each mode, and whether you are there.*

## Modes and permissions

### How do the modes fit the ladder of interaction?

Agency covers the top two rungs of the Preface's ladder of interaction, the agent and the AI Worker. A chat sits on the rung below, the chatbot, where you use automation or augmentation. A task you hand to an agent is agency. The whole jobs you handed over in [Claude and ChatGPT 2.0](../../claude-and-chatgpt-2/overview.md) were agency too. You may have watched, but the AI picked its own steps and did not need you there. So is a job that repeats, handed to an AI Worker, such as the monthly reconciliation. [Chapter 1](../../ai-worker-paradigm/from-chatbots-to-ai-workers/ladder-of-interaction.md) teaches the ladder.

### Does a mode decide what the AI may do?

No. A mode says how you work with the AI, and it grants no permission. What an AI Worker may do is decided one action at a time, as [Chapter 7](../../managing-ai-workers/the-authority-envelope/envelope-brief-permissions.md#four-rungs-set-for-each-action) shows. The monthly reconciliation runs in agency, and it may still change nothing at all. So agency does not mean permission to do anything.

[^anthropic-ai-fluency]: AI Fluency: Key Terminology Cheat Sheet, Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0.





================================================================
PAGE: 0.3.2 The four Ds
URL: https://agentfactory2.panaversity.org/how-ai-works/ai-fluency/the-four-ds
================================================================

# 0.3.2 The four Ds (/how-ai-works/ai-fluency/the-four-ds)

---
type: Document
title: "0.3.2 The four Ds"
description: "Delegation, Description, Discernment and Diligence, with their twelve parts in the framework's terms, and when each is done in a chat and when the AI works alone."
status: stable
order: 14.2
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.3"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.3.2" ]
last_verified: 2026-10-16

sources:
  - id: anthropic-ai-fluency
    resource: https://www-cdn.anthropic.com/4396730ed190e691a3712cf2fd6bfe35509deca2.pdf
    title: "AI Fluency: Key Terminology Cheat Sheet, the framework's two-page terminology sheet (Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0, verified 2026-10-16)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** When you look after your child yourself, you decide, explain, watch and take responsibility for things as they happen. When a babysitter comes for the evening, you do the same things at other times. The babysitter has never met your child. So before you leave, you write down what the babysitter may do alone, and the bedtime routine. The next morning, you ask what happened and see for yourself. You are the parent all evening.

**What you will learn.** When you do each of the four Ds, in a chat and when the AI works alone. Who needs to know that AI was involved.

**Why it matters.** When the AI works alone, nobody acts during the run. So each D is done before the run or after it, or it is not done at all.

## Delegation

Delegation means deciding which work people do, which work the AI does, and how to split the tasks between them.[^anthropic-ai-fluency]

### When is Delegation done?

Before the work starts. When the AI works alone, that means in writing, before the first run. So a written plan says what the AI does alone, and what waits for a person, such as any correction to the register. In a chat, you can also change it at any turn, as you did at 2:05. Delegation is more than handing work over. You delegate in every mode, and part of it is deciding what stays with a person.

## Description

Description means communicating effectively with AI.[^anthropic-ai-fluency] The four-part brief you met in [One job, start to finish](../../claude-and-chatgpt-2/new-way-of-working/one-job.md) is a Description.

### Why must Description be written down before the run?

Because a run has only what is in front of it when it starts, and it has no next turn. In a chat, you add what is missing as you go. When the AI works alone, the description is finished before the first run. It is kept where every run reads it, such as a project's instructions.

### What happens to the AI's behavior when nobody is watching?

It becomes written behavior. In a chat, you tell the AI how to behave, and you can change that at any turn. When the AI works alone, you are not there to change it, and the people who read its work may never type to it. So its behavior is decided in advance and written down, such as what it does when it is unsure. At Brightline, when the statement does not explain a difference, the AI writes "the statement does not show" instead of a guess.

## Discernment

Discernment means judging, with care, what the AI produced, how it got there and how it behaved.[^anthropic-ai-fluency]

### When is Discernment done, if nobody watched the work?

After each run, at a set time. In a chat, you judge each answer as it arrives, and you saw every step that led to it. When the AI works alone, nobody watched. The run may check its own work, but its check does not replace yours. So you judge afterward, from the output, the run's record and the source. The run's record shows what the run did, such as which files it read and what it wrote. The source holds the facts: the statement, the register and the invoices.

### How can you judge how the AI arrived at its output, if you did not watch?

From the run's record, and across runs. The record shows what the run read and wrote, which is evidence of how the output was made. A mistake that comes back every month shows a problem in how the output is made. The record also lets you check whether the run behaved as its written instructions said. [Chapter 6](../../managing-ai-workers/the-review-contract/work-you-did-not-watch.md) teaches how to read a run's record.

## Diligence

Diligence means using AI responsibly and ethically.[^anthropic-ai-fluency]

### Why does Diligence run through the whole job?

Because it has three jobs that come at different times, and when the AI works alone, nobody is there in between. First, before the first run, the plan says how the AI is used and what may go in. Next, the honest word about AI's part travels with the output. Last, after each run, someone signs for the work, standing behind it before it is used. Discernment judges the work, and signing takes responsibility for it. In a chat, you do all three in one sitting.

### Who needs to know that AI was involved?

Everyone who relies on the work, including people who never typed to the AI. In a chat, you tell the person you send the work to, as you told Dave at 2:20. When the AI works alone, its work can reach people with nobody there to tell them. At Brightline, Dave signs the reconciliation, and auditors, who check a company's accounts, may rely on it later. So the plan says who is told, and the table itself says that AI made it. [Chapter 10](../../managing-ai-workers/governance-and-responsible-use/appropriate-use.md#who-the-list-left-out) teaches when and how to tell people.

## The same four Ds, moved in time

### What changes when the AI works alone?

Only when you do each D, as the four sections above show. The Preface's operating rule says: "Humans define intent. AI Workers execute. Humans verify outcomes." Delegation and Description define the intent, and Discernment verifies the outcome.

![The same four Ds, moved in time. Two lanes share one timeline. In the top lane, "In a chat", a person and the AI pass arrows both ways at every turn, with all four Ds at each turn. In the bottom lane, "When the AI works alone", a page before the run holds "Delegation" and "Description", and one arrow runs from it into "the run". No person stands beside the run, and no arrow runs from a person into it. One arrow runs out to "the output and the run's record". After the run, "Discernment, at a set time", where a person reads, is fed by three arrows: from "the output", "the run's record" and "the source". Under the whole lane runs a band, "Diligence: what goes in, who is told, who signs". A banner reads: "The four Ds stay the same. When you do them moves."](img/four-ds-when.png)

*Figure 0.3.2. The four Ds in a chat and when the AI works alone.*

## The framework's names for the parts

The framework gives each D three named parts.[^anthropic-ai-fluency] Look here when you meet one of these names, in a quiz or a later chapter.

| The D | The framework's name | What it means |
| --- | --- | --- |
| Delegation | **Problem awareness** | Understanding your goal and the kind of work it is, before you bring in AI |
| Delegation | **Platform awareness** | Knowing what different AI systems can and cannot do |
| Delegation | **Task delegation** | Deciding, task by task, what the AI does and what people do, so that each does what it does best |
| Description | **Product description** | What you want back, including its format, its audience and its style |
| Description | **Process description** | How the AI should approach the request, such as steps to follow |
| Description | **Performance description** | How the AI should behave "during your collaboration",[^anthropic-ai-fluency] such as brief or detailed, challenging or supportive |
| Discernment | **Product discernment** | Judging the quality of the output, such as whether it is accurate, suitable, relevant, and whether it makes sense as a whole |
| Discernment | **Process discernment** | Judging "how the AI arrived at its output",[^anthropic-ai-fluency] by looking for errors of logic, things it missed and steps that do not belong |
| Discernment | **Performance discernment** | Judging how the AI behaved while it worked with you, and whether its way of communicating met your needs |
| Diligence | **Creation diligence** | Choosing with care which AI systems you use and how you work with them, such as what you put in |
| Diligence | **Transparency diligence** | Being honest about AI's part in your work "with everyone who needs to know"[^anthropic-ai-fluency] |
| Diligence | **Deployment diligence** | Taking responsibility for the outputs you use or share, by checking them and standing behind them |

[^anthropic-ai-fluency]: AI Fluency: Key Terminology Cheat Sheet, Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0.





================================================================
PAGE: 0.3.3 Putting the 4Ds together
URL: https://agentfactory2.panaversity.org/how-ai-works/ai-fluency/putting-them-together
================================================================

# 0.3.3 Putting the 4Ds together (/how-ai-works/ai-fluency/putting-them-together)

---
type: Document
title: "0.3.3 Putting the 4Ds together"
description: "The 4D loop on Brightline's monthly vendor-statement reconciliation, the 4D plan written before the first run, four beginner mistakes, a daily checklist, and where each D goes next."
status: stable
order: 14.3
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.3"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.3.3" ]
last_verified: 2026-10-16

sources:
  - id: v1-ai-fluency
    resource: https://agentfactory1.panaversity.org/docs/ai-fluency-crash-course
    title: "AI Fluency: A Crash Course, the first-edition course this chapter carries over (Panaversity, first edition, verified 2026-10-16)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** In your own town, you can buy what you forgot on the way. On a week's trip into the mountains, you cannot. Whatever you leave off the packing list stays at home. So you write the list before you go. When you come back, you add what you missed, ready for the next trip.

**What you will learn.** How the four Ds work as one loop, even when nobody is watching. The four beginner mistakes, the daily checks, and where each D goes deeper.

**Why it matters.** When nobody watches the work, a page written before it starts carries everything you would have said.

## The 4D loop

### How do the four Ds work as one loop?

This book joins the four Ds into one loop, the **4D loop**. You delegate, describe and discern, then go round again as needed, and you are diligent the whole way round.[^v1-ai-fluency]

### What does the loop look like when nobody is watching?

It spreads over days, and a person acts only at its two ends. Here is Brightline's monthly vendor-statement reconciliation, done that way. On Monday, August 24, at 9:00 a.m., three weeks after your chat, Dave writes its **4D plan**. It is a page with each D's lines and when each is done. Your 2:05 line, "change nothing", goes into it. He writes it in markdown, with the marks 0.2 teaches. The Preface asked you to write the rules you would give a worker for a weekly task. Those were Delegation and Description lines, and Dave's page adds the other two.

| The D | Dave's lines | When |
| --- | --- | --- |
| Delegation | Compare the statement with the register, and explain every difference. Change nothing, and contact nobody. Every correction waits for Dave. | Before the first run |
| Description | One row per difference, with its amount and its reason. Where the statement shows no reason, write "the statement does not show" instead of a guess. | Before the first run |
| Discernment | The next morning at 9:00, Dave reads the table and the run's record, and checks two differences against their invoices. | After each run |
| Diligence | Only the statement and the register go in. The table says that AI made it. Nothing reaches Buckeye Office Supply until Dave signs. | Throughout |

Now the same job, with nobody at the chat. On Tuesday, September 1, at 2:00 p.m., the run starts on its own, because it was set to start once the month ends. Nobody is watching it. It reads the page, the statement and the register, and it leaves a table and a record of what it did. On Wednesday at 9:00 a.m., Dave does what his Discernment line says. Both differences match their invoices, so he signs, ahead of the deadline on Thursday, September 3. If a check fails, Dave fixes the page before the next run, and the loop goes round again.

![Dave's 4D plan, and where each D goes deeper. One page, titled "4D plan: monthly vendor-statement reconciliation", has a row for each D and a "When" column. "Delegation" and "Description" are done "before the first run", "Discernment" is done "after each run", and "Diligence" runs "throughout". Every arrow runs out of the page, and none runs in. The Delegation row points to "Chapters 7 and 9", Description to "Chapters 5 and 8", Discernment to "Chapters 6 and 11", and Diligence to "Chapter 10". A banner reads: "Written before the first run. Every run reads it."](img/4d-plan.png)

*Figure 0.3.3. The 4D plan is written before the first run, and every run reads it. Each D points to the chapters that teach it in more depth.*

## A mistake in a chat, and in a run

### What are the four beginner mistakes?

Each one is a missing D.[^v1-ai-fluency] In a chat, you catch it at the next turn. In a run, nobody is there to catch it.

| The mistake | The missing D | In a run, it reaches the output |
| --- | --- | --- |
| Typing before you decide the job | Delegation | No line says "change nothing", so the differences are removed. |
| Taking a weak first answer as the last | Description | The page is all the run gets, so what the page leaves out, the table leaves out. |
| Trusting a tidy answer because it looks finished | Discernment | Unless someone reads it at a set time, it goes into the accounts unread. |
| Thinking about data and responsibility too late | Diligence | Whatever the plan lets in goes in. With no line on who signs, nobody takes responsibility for the table. |

## A daily checklist

### What do you check every day, and when?

Four questions, one for each D.[^v1-ai-fluency] In a chat, you answer them as you go. When the AI works alone, the 4D plan answers them before the first run, except two: Discernment's question is decided before a run and answered only after it, and Diligence's is decided before and signed after.

| The D | Ask |
| --- | --- |
| Delegation | What is the goal? What does the AI do alone, and what waits for a person? |
| Description | What output, steps and behavior does the AI need? |
| Discernment | How will I know the output is right, and how it was made? |
| Diligence | What may go in? Who must know that AI was involved? Who signs? |

Before the AI works alone, Delegation also needs a setup check: the right account, access to what the job needs and no more, where the result will go, and which actions will ask you first.

## Where each D goes next

### Which chapters deepen each D?

Delegation goes deeper in Chapters [7](../../managing-ai-workers/the-authority-envelope/overview.md) and [9](../../managing-ai-workers/work-that-runs-without-you/overview.md), Description in Chapters [5](../../managing-ai-workers/the-four-part-brief/overview.md) and [8](../../managing-ai-workers/context-memory-knowledge-and-state/overview.md), Discernment in Chapters [6](../../managing-ai-workers/the-review-contract/overview.md) and [11](../../managing-ai-workers/when-the-worker-goes-wrong/overview.md), and Diligence in [Chapter 10](../../managing-ai-workers/governance-and-responsible-use/overview.md).

[Chapter 3](../../ai-worker-paradigm/the-10-80-10-operating-rhythm/one-rhythm.md) gives all work with AI one rhythm: when you do your parts of the work, before the AI starts and after it finishes.

[^v1-ai-fluency]: AI Fluency: A Crash Course, Panaversity, first edition.





================================================================
PAGE: Lab 0.3: Your 4D plan, before the run
URL: https://agentfactory2.panaversity.org/how-ai-works/ai-fluency/lab
================================================================

# Lab 0.3: Your 4D plan, before the run (/how-ai-works/ai-fluency/lab)

---
type: Document
title: "Lab 0.3: Your 4D plan, before the run"
description: "Chapter 0.3's lab: the AI quizzes you on the three ways of working with AI, asks you for each D of a 4D plan for a weekly job and writes it down, then you test its Description line."
status: stable
order: 14.7
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-21T09:29:32Z
chapter: "0.3"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: []
last_verified: 2026-10-17
generated:
  at: 2026-11-21T09:29:32Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

In this lab the AI does the typing, and you make the decisions. It quizzes you on the three ways of working with AI, then asks you for each line of a 4D plan and writes the plan down. It quizzes you on which D comes next, and then you test one of the plan's lines. You can do it on Claude or ChatGPT, and every message you send is printed below.

**What you will learn.** To tell the three ways of working with AI apart, and to decide each D's line, with when it is done, before an AI works alone. To tell which D a situation needs next.

## Step 1. Sort three jobs

Open a new chat, and send this:

```text
Quiz me on three ways of working with AI. Automation: the AI does a specific task that I describe. Augmentation: the AI and I think a problem through together. Agency: the AI works alone, on tasks still to come. Show me one job at a time, and ask me which way it is. After each answer, tell me in one sentence whether I am right, and why. The jobs:
1. "Turn this list of twenty invoice numbers into a table."
2. "Help me work out why this vendor's balance does not match ours." We go back and forth.
3. "Each month, once the month ends, check every vendor's statement against our register, and leave me a table." Nobody watches it run.
```

Answer each job in one word: automation, augmentation or agency. If it shows buttons for the three, you can click one instead.

**What you probably saw.** Job 1 is automation, a specific task from your instructions. Job 2 is augmentation, where you think it through together. Job 3 is agency, where the AI works alone, on tasks still to come ([0.3.1](three-ways.md)).

## Step 2. Decide the 4D plan

In the same chat, send this:

```text
Now help me write a 4D plan for a job an AI will do alone. Every Monday at 7:00, it makes a table of the invoices due that week, from Brightline's register, and leaves it for me. Nobody watches it run. Ask me about one D at a time, and wait for my answer:
- Delegation: what may the AI do alone, and what waits for a person?
- Description: what does it hand back, and what does it do when the register does not show something, such as a due date?
- Discernment: who checks its table, when, and against what?
- Diligence: what may go in, who is told that AI made the table, and who signs?
With each D, also ask when it is done: before the first run, after each run, or throughout. Use my words, and add no lines of your own. At the end, show the plan as a table with three columns: the D, the line, and when.
```

Answer each question in a few words, in your own words.

**What a good plan has.** Every line has a "when". Delegation keeps any change to the register, and any contact with a vendor, for a person. Description says what to write when the register does not show something, such as "no due date". Discernment names a person and a set time. Diligence names what goes in, how people are told, and who signs ([0.3.2](the-four-ds.md)). Compare your table with these, and with Dave's plan for the monthly reconciliation in [0.3.3](putting-them-together.md).

## Step 3. Name the next D

In the same chat, send this:

```text
Now quiz me on which D comes next. Use these four Ds, and no others: Delegation (what the AI may do alone, and what waits for a person), Description (what it hands back), Discernment (who checks it, and against what), Diligence (what may go in, who is told that AI made it, and who signs). Show me one situation at a time, and wait for my answer. After each answer, tell me in one sentence whether I am right, and why. The situations:
1. An AI's first list of this week's expenses shows the amounts but no dates, because I never asked for dates.
2. I want an AI to file new invoices into folders every morning. I have not decided whether it may move a file without asking me.
3. A checked table of late payments is ready to go to a vendor. Nobody has said who signs it, or whether the vendor is told that AI made it.
4. The AI's table says County Freight owes $2,980.00. I am about to copy that number into Dave's report.
```

Answer each one with a D and one reason, in a few words.

**What you probably saw.** The first situation needs Description, so the next request asks for the dates. The second needs Delegation, because you decide what the AI does alone before anything else. The third needs Diligence, because someone signs, and the vendor is told that AI made the table. The fourth needs Discernment, so you check the number against its invoice before anyone relies on it ([0.3.3](putting-them-together.md)).

## Step 4. Test the Description line

Open a chat without memory, so that memory cannot carry your plan's line into it. On Claude, that is an incognito chat: click the ghost icon at the top right of a new chat. On ChatGPT, it is a Temporary Chat: click the dashed circle at the top right, then choose Unpersonalized. Send this:

```text
When a line does not show a due date, write "no due date" instead of guessing. Today is Monday, August 31. Which of these invoices from our register are due this week?
Midwest Packaging, $1,240.00, due September 4
Buckeye Office Supply, $310.50, received August 6
County Freight, $2,980.00, due September 15
```

Then open a second chat of the same kind, and send the same message without its first sentence.

**What you probably saw.** Both chats named Midwest Packaging. The first chat wrote "no due date" for Buckeye Office Supply, the words you asked for. The second chose its own words, and it may have guessed a date, such as September 5, 30 days after the invoice arrived. A run that nobody watches has only what is written down before it starts. Your line makes every run say the same thing, in words the person who checks the table can look for ([0.3.2](the-four-ds.md)).

## Step 5. Keep it

Go back to the chat with your plan, and send this:

```text
Show the plan as a markdown page, in one code block.
```

Copy the code block into a plain text editor, and save it as `4d-plan.md`, as in Lab 0.2. It is your 4D plan for this chapter.

## If something goes wrong

- **It answers the quiz for you, or writes the plan without asking.** Send: "Ask me one question at a time, and wait for my answer."
- **It adds lines you did not give it.** Ask it to take them out. The plan holds only your decisions.
- **Both chats wrote the same thing.** That can happen, because replies vary. A written line makes the right words far more likely, not certain. That is why the plan also has a person check the table.
- **You reach a usage limit.** Free plans limit how much you can send. Wait until it resets, and go on from your step.





================================================================
PAGE: Check yourself
URL: https://agentfactory2.panaversity.org/how-ai-works/ai-fluency/check-yourself
================================================================

# Check yourself (/how-ai-works/ai-fluency/check-yourself)

---
type: Document
title: "Check yourself"
description: "Recall and practice for the whole chapter: the flashcards, and a final quiz round from all three concepts."
status: stable
order: 14.8
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-01T04:49:56Z
chapter: "0.3"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route, after the skip quiz
concepts: [ "0.3.1", "0.3.2", "0.3.3" ]
chapter_quiz: true
last_verified: 2026-10-16
generated:
  at: 2026-11-01T04:49:56Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Check what you remember from this chapter. Answer each flashcard in your head, then turn it over and choose Got it or Missed it. Cards you do not know yet come back sooner. The quiz mixes the questions from this chapter's pages and asks 10 at a time.





================================================================
PAGE: Chapter 0.4. Critical Thinking and Judgment in the AI Era
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/overview
================================================================

# Chapter 0.4. Critical Thinking and Judgment in the AI Era (/how-ai-works/critical-thinking/overview)

---
type: Document
title: "Chapter 0.4. Critical Thinking and Judgment in the AI Era"
description: "Why judgment became the core skill once AI writes the first draft, and the checkpoint habit that keeps it."
status: stable
order: 15
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
objectives:
  - { id: CCAO-F.D2.O3, label: supporting }
  - { id: CCAO-F.D3.O3, label: supporting }
  - { id: CCAO-F.D6.O3, label: supporting }
  - { id: OAI.1.5, label: supporting }
word_budget: 4000
prerequisites: [ "0.1", "0.2", "0.3" ]
build_step: "A checkpoint review of an AI-written recommendation, its figures checked against the invoice file, and a one-page decision note"
artifact: "brightline-decision-note.md: recommendation, evidence, assumptions, what would change it, and the decision owner"
lab_data: "https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-lab-ch0-5.zip"
field_guides: []
delta_entries: []
concepts: [ "0.4.1", "0.4.2", "0.4.3", "0.4.4", "0.4.5", "0.4.6", "0.4.7" ]
last_verified: 2026-11-10
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** You want 12 × 50, but you type 12 × 5 into a calculator. It shows 60, at once and with no doubt. The calculator did its job. Noticing that 60 cannot be right is your job. AI works the same way, on a much larger scale. It writes a full report in seconds, and it sounds sure. Deciding whether that report is right is still your job. It is now the most valuable part of the work.

**What you will learn.** One habit, the **checkpoint**. Before you act on anything AI produced, you stop and ask four questions:

1. What exactly is being claimed?
2. What is it based on?
3. What is being assumed?
4. What would change the conclusion?

Then you name who decides, and you write it down.

The lessons teach the skills that make it work.

**Why it matters.** A model sounds the same whether it is right or wrong ([Chapter 0.1](../what-ai-actually-is/why-it-behaves.md)), so the value is now in the checking. [Chapter 0.3](../ai-fluency/the-four-ds.md) named Discernment and Diligence. This chapter teaches the thinking underneath them.

## Which case does this chapter follow?

The chapter follows one memo at Brightline: an AI told Dave to pay every vendor early, and Ana asked for five minutes before he sent it on.

## What will you have at the end?

A one-page decision note built from your own decisions, with its numbers checked against the real invoice file. You will also have a habit for the rest of the book.

**Short on time?** Read [0.4.1](why-judgment-is-the-job.md) to [0.4.3](claims-evidence-assumptions.md) and do Steps 1 to 4 of the [lab](lab.md). **The full chapter** has seven lessons and a lab.





================================================================
PAGE: 0.4.1 Why judgment is the job
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/why-judgment-is-the-job
================================================================

# 0.4.1 Why judgment is the job (/how-ai-works/critical-thinking/why-judgment-is-the-job)

---
type: Document
title: "0.4.1 Why judgment is the job"
description: "AI writes the draft, so judging it is the work, and the memo this chapter follows."
status: stable
order: 15.1
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: [ "0.4.1" ]
last_verified: 2026-11-10

sources:
  - id: pwc-certificate
    resource: https://www.pwc.com/us/en/about-us/newsroom/critical-thinking-and-judgment-certificate-program.html
    title: "PwC US to equip 85,000+ professionals with critical thinking and judgment certification as AI transforms work (PwC US newsroom, 9 November 2026, verified 2026-11-11)"
  - id: mata-v-avianca
    resource: https://storage.courtlistener.com/recap/gov.uscourts.nysd.575368/gov.uscourts.nysd.575368.54.0.pdf
    title: "Mata v. Avianca, Inc., No. 22-cv-1461, opinion and order on sanctions (U.S. District Court for the Southern District of New York, 22 June 2023, verified 2026-11-11)"
  - id: moffatt-v-air-canada
    resource: https://decisions.civilresolutionbc.ca/crt/crtd/en/item/525448/index.do
    title: "Moffatt v. Air Canada, 2024 BCCRT 149 (British Columbia Civil Resolution Tribunal, 14 February 2024, verified 2026-11-11)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** When phones began to remember every number, people stopped memorizing them. That was fine. Losing the ability to tell whether a number on the screen is the right one would not be fine.

**What you will learn.** Why checking became the valuable part of knowledge work, and the memo this chapter follows from start to finish.

**Why it matters.** If AI writes the draft and nobody judges it, nobody did the job.

## The first draft got cheap

### What changed?

Ana Morales is an accounts payable (AP) analyst at Brightline Wholesale Supply. AP is the team that pays the company's bills. When Ana joined, new analysts built the vendor reports themselves, line by line. They made mistakes, found them, and slowly learned which numbers looked wrong. Today an AI assistant builds those reports in a minute. They look clean and read well.

The first draft of research, writing and analysis is now cheap, and it arrives fluent (smooth and well written), confident and fast. None of those three things is evidence that it is right. [Chapter 0.1](../what-ai-actually-is/the-machine.md) explained why: the model predicts likely text, it has no built-in truth-checker, and it sounds just as sure when it is wrong.

### So what is left for people?

Judging the draft:

- Is it true?
- Does it answer the question that matters?
- What is missing?
- What should happen next, and who decides?

That is **critical thinking**: working out what is true and what is only claimed. The decision you make at the end, usually without certainty, is **judgment**. [Claude and ChatGPT 2.0](../../claude-and-chatgpt-2/overview.md) called it deciding well when no rule gives you the answer, and this chapter shows what that takes. A judgment is different from an opinion. An opinion is a reaction: "That feels wrong." A judgment comes with reasons you can state: "Here is my best argument, and here are the facts behind it."

### Do employers pay for this, and can it be taught?

Yes to both. Employers now name this skill: PwC US, a large accounting and consulting firm, announced a Critical Thinking and Judgment certificate for more than 85,000 of its people.[^pwc-certificate] Judgment is built by using it on real work, which is why this chapter ends with a task from yours.

### What happens when nobody checks?

Two real cases show the cost.

- **Invented court cases.** In 2023, two lawyers in New York gave a court a document that referred to earlier court cases. ChatGPT had invented those cases. The lawyers did not look them up. One of them had only asked ChatGPT whether the cases were real, and it said yes. The judge ordered the lawyers and their firm to pay a $5,000 penalty.[^mata-v-avianca]
- **A chatbot's wrong promise.** In 2024, a man asked an airline's website chatbot about a lower fare for people traveling after a death in the family. The chatbot said he could ask for the lower fare after his flight. The airline's real policy did not allow that. A tribunal in Canada (a kind of court) decided that the airline is responsible for everything on its website, including what the chatbot says. It ordered the airline to pay him about 812 Canadian dollars.[^moffatt-v-air-canada]

In both cases the AI's answer was well written and confident, and the people who used it did not check it.

## The memo this chapter follows

> **Words you need for this chapter**
> - **Early-payment discount:** a vendor takes a little off the bill if you pay early.
> - **"2/10 net 30":** take 2% off if you pay within 10 days. Otherwise pay the full amount within 30 days. "Net 30" alone means no discount.
> - **Line of credit:** money the bank lends on demand. Brightline pays 9% a year on what it borrows.
> - **Payment run:** the day each week when AP pays the bills that are due. Brightline's is Friday.
> - **Q3:** the third quarter of the year, July to September.
> - **Annualized return:** what a discount is worth if you think of it as interest earned over a year. Take 2/10 net 30. You earn 2% for paying 20 days early. A year holds about 18 periods of 20 days, so earning 2% each time comes to roughly 36% a year. The exact figure is about 37%, because the 2% is earned on the 98% you pay. That is far more than the 2% it looks like.

![A timeline from day 0, the invoice date, to day 30, the last day to pay. Day 10 is the last day for the discount. Paying in the first 10 days takes 2% off. Paying in the next 20 days costs the full amount.](img/discount-timeline.png)

*Figure 0.4.1. How to read "2/10 net 30". Paying on day 10 means paying 20 days early to earn 2%.*

### What happened at Brightline?

Dave typed one request into an AI assistant: "Confirm that we should take every early-payment discount our vendors offer." Seconds later he had this memo. He was about to forward it to the CFO:

> **Recommendation.** Yes. Brightline should take every early-payment discount, starting with the November 6 payment run.
>
> 1. **The savings are large.** In September, Brightline paid $176,100.25 to vendors. A 2% discount on that amount is $3,522.01 a month, or about $42,264 a year.
> 2. **It is standard practice.** Most distributors of Brightline's size take every discount they are offered.
> 3. **It costs nothing.** Paying 20 days early costs Brightline nothing, because the cash would be paid out anyway.
> 4. **Every vendor benefits.** Vendors like being paid early, so relationships will improve across all seven vendors.

It reads well. Not every AI would write this memo: asked the same way, a careful model may add conditions. This one did not. Ana asked Dave for five minutes before he sent it. The rest of this chapter is what she did with them.

[^pwc-certificate]: PwC US, "PwC US to equip 85,000+ professionals with critical thinking and judgment certification as AI transforms work," pwc.com newsroom, November 9, 2026.
[^mata-v-avianca]: *Mata v. Avianca, Inc.*, No. 22-cv-1461 (S.D.N.Y. June 22, 2023), opinion and order on sanctions, Judge P. Kevin Castel. Reported by The Register, June 22, 2023.
[^moffatt-v-air-canada]: *Moffatt v. Air Canada*, 2024 BCCRT 149, British Columbia Civil Resolution Tribunal, February 14, 2024. Read at decisions.civilresolutionbc.ca on November 10, 2026.





================================================================
PAGE: 0.4.2 The checkpoint
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/the-checkpoint
================================================================

# 0.4.2 The checkpoint (/how-ai-works/critical-thinking/the-checkpoint)

---
type: Document
title: "0.4.2 The checkpoint"
description: "Four questions and a decision owner, on any topic."
status: stable
order: 15.2
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: [ "0.4.2" ]
last_verified: 2026-11-10
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** Pilots use a checklist before every takeoff. They use it on clear days too, and after thousands of flights. The checklist is not there because pilots are careless. It is there because skilled people skip steps easily.

**What you will learn.** The four checkpoint questions, the step that follows them, and how to use them on any topic.

**Why it matters.** Speed makes AI useful. Speed also makes it easy to stop thinking. The checkpoint brings the thinking back deliberately.

## The four questions

### What is the checkpoint?

A checkpoint is a planned stop. You stop after you receive an AI output (what the AI gives back) and before you act on it. Ana's five minutes were a checkpoint.

![Six boxes in two rows. The first row holds the AI output, question 1 (what exactly is claimed) and question 2 (what is it based on). The second row holds question 3 (what is assumed), question 4 (what would change it) and a last box: who decides, write it down. A note says to check more when a mistake is harder to undo.](img/checkpoint.png)

*Figure 0.4.2. The checkpoint comes between receiving an output and acting on it.*

| Question | What you look for | In Dave's memo |
| --- | --- | --- |
| 1. What exactly is claimed? | The statement you would act on, in one sentence | Taking every discount saves about $42,264 a year |
| 2. What is it based on? | The evidence behind it, and whether you can see it | One month, times 2%, times 12 |
| 3. What is assumed? | What must be true but is not stated | Every vendor offers 2%. September is a normal month |
| 4. What would change it? | The fact that would change the answer if it were different | Some vendors offer no discount, or Brightline must borrow to pay early |

For question 1, check the words too. A word can mean one thing to you and another to the AI. "Sales" can mean orders taken, or it can mean money received. Make sure you and the AI mean the same thing before you judge the claim.

Question 4 only helps if you then check that fact. Naming the fact is the first step. Checking it completes the checkpoint.

### What comes after the four questions?

**Who decides.** Write down who is responsible for the decision, and what you recommend to them. This person is the **decision owner**. AI can recommend. A person decides, and the decision is written down.

### How long should a checkpoint take?

As long as the decision deserves. A lunch suggestion takes two seconds. A payment policy takes an hour and a spreadsheet. The rule is simple: the harder a mistake is to undo, the more checking it needs. [Chapter 7](../../managing-ai-workers/the-authority-envelope/envelope-brief-permissions.md#three-questions-set-the-rung) uses the same rule to decide how much freedom an AI worker gets.

A checkpoint is more than careful reading. When you read, you ask "Do I understand this?" At a checkpoint, you ask "Is this true?" And the outputs that need a checkpoint most are the ones that look right.

## The same questions, outside finance

### Does the checkpoint work on other topics?

Yes. Sara is a teacher. Her school has a new four-page policy on mobile phones. She asks AI to summarize it in a short note for parents. The summary says: "Phones are not allowed at school at any time." Before she sends it, she runs the checkpoint.

| Question | Sara's answer |
| --- | --- |
| 1. What exactly is claimed? | Phones are not allowed at school at any time |
| 2. What is it based on? | The four-page policy, which the AI read |
| 3. What is assumed? | The summary did not leave out any exceptions |
| 4. What would change it? | An exception somewhere in the policy |

Sara opens the policy and searches for the word "except". She finds two exceptions. Students may use phones at lunch. Students with a medical need may use them at any time. The summary was wrong in a way that matters to parents. Sara corrects it, and then she sends it. She is the decision owner, because the note goes out under her name.

The topic changed. The four questions did not.






================================================================
PAGE: 0.4.3 Claims, evidence and assumptions
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/claims-evidence-assumptions
================================================================

# 0.4.3 Claims, evidence and assumptions (/how-ai-works/critical-thinking/claims-evidence-assumptions)

---
type: Document
title: "0.4.3 Claims, evidence and assumptions"
description: "How to separate what is said from the reason to believe it."
status: stable
order: 15.3
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: [ "0.4.3" ]
last_verified: 2026-11-10

sources:
  - id: mckinney-critical-thinking
    resource: https://www.youtube.com/watch?v=n-Gtvaolbqg
    title: "Mastering Critical Thinking in the Age of AI, a video (Phil McKinney, YouTube, 28 October 2026, verified 2026-11-11)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** A shop says its new phone battery lasts two days. That is a claim. A test report you can read, or two days of your own use, is evidence.

**What you will learn.** How to name the kind of claim, how to decide its evidence status, how to judge a source, and how to find the assumptions in an answer and in a question.

**Why it matters.** An AI answer mixes facts, guesses and opinions in the same confident voice. You have to separate them yourself.

## Claims and evidence

### What is the difference?

A **claim** is a statement that someone wants you to accept. **Evidence** is the reason to accept it: data you can see, a source you can open, or a calculation you can repeat. A good output gives evidence for each important claim. A well-written output often does not.

### How do you sort claims?

Ask two separate questions about each claim.

**Question 1. What kind of claim is it?**

| Kind | What it says | Example from the memo |
| --- | --- | --- |
| Fact | What is true, or was true | "Most distributors of Brightline's size take every discount." |
| Prediction | What will happen | "Relationships will improve across all seven vendors." |
| Cause | Why something happened or will happen | "Vendors like being paid early, so relationships will improve." |
| Value | Whether something is good or bad | "The savings are large." |
| Recommendation | What to do | "Brightline should take every early-payment discount." |

Facts, predictions and causes can be tested against evidence. A value or a recommendation depends on them. So to check a recommendation, check the facts and predictions under it.

**Question 2. What is its evidence status?**

| Status | Meaning | What to do |
| --- | --- | --- |
| Supported | You have seen evidence for it | Use it, and say where the evidence is |
| Not supported | No evidence has been given yet | Treat it as unknown. Ask for evidence, or find it |
| Contradicted | The evidence says something different | Do not use it. Say what the evidence shows |
| Uncertain | The evidence does not decide it yet | Say so, and name the check that would decide it |

![Two steps. Step 1 asks what kind of claim it is: fact, prediction, cause, value or recommendation. Step 2 asks for its evidence status: supported, not supported, contradicted or uncertain, each with what to do.](img/claim-sorting.png)

*Figure 0.4.3. Two questions for every claim: what kind is it, and what is its evidence status?*

Here are four claims from the memo, sorted both ways.

| Claim | Kind | Evidence status |
| --- | --- | --- |
| The Q3 invoices come from seven vendors | Fact | Supported. The invoice file lists seven |
| "Most distributors of Brightline's size take every discount." | Fact | Not supported. The memo names no source |
| "Paying 20 days early costs Brightline nothing." | Fact | Contradicted. The treasury note, the company's note on its cash, says some early payments will need the line of credit, at 9% a year |
| "In September, Brightline paid $176,100.25 to vendors." | Fact | You will check this in the lab. Look carefully at what the file really shows |

Notice the third claim. It sounds like an opinion, but it is a fact that you can test. Many claims that sound like opinions are facts with evidence waiting to be checked.

You can ask the AI to help you separate them: "Which parts of this are evidence, and which are your own judgment?" Then check the parts it calls evidence.[^mckinney-critical-thinking]

### Is a citation enough?

No. A citation says two things: that a source exists, and that the source says this. Check both by opening it.

Some sources are stronger than others. An original record is strongest, such as Brightline's invoice export or a vendor's signed terms. A summary of a record is weaker. A statement with no source is weakest. [Chapter 6](../../managing-ai-workers/the-review-contract/good-and-plausible.md#trace-every-claim-to-its-source) adds a rule for AI workers: be careful with any answer that cites nothing.

![Three boxes from top to bottom. Strongest: the original record, such as the invoice file or a vendor's signed terms. Weaker: a summary of the record, such as an AI summary or a news article. Weakest: no source, such as "Most companies do this."](img/source-strength.png)

*Figure 0.4.4. Some sources are stronger than others. Go to the original record when the decision depends on it.*

Check the date too. A source can be real and still be too old. Prices, laws, product features and vendor terms change. An AI model also stops learning at a cutoff date ([Chapter 0.1](../what-ai-actually-is/the-machine.md)), so it can describe last year's facts as if they were today's. Ask: when was this true? If the answer depends on facts about the world today, turn on web search and open the sources it gives. If the AI did not search, treat the answer as what it learned before its cutoff.

### Is the AI itself a source?

Not a strong one. An AI repeats what it learned from other text, and it can describe a real source wrongly. So use AI to find the original document. Then read the original and cite it.

A summary works the same way. When AI summarizes a document, the summary is a claim about that document. If your decision depends on it, read that part of the original yourself, as Sara did.

### What about the things an answer leaves out?

Check those too. Ask: What is missing? Which vendors, months, costs or people does the answer not mention? The memo never mentions the cost of borrowing. You cannot find a missing fact by checking each sentence, so you must look for it deliberately.

### Who does the arithmetic?

Code does, not the chat's memory. A model that answers from memory predicts a number, and that number can be wrong. When it runs code on your file, the number is calculated ([0.1.3](../what-ai-actually-is/from-predictor-to-worker.md)). So for any number a decision depends on, ask the AI to run code on the original file and show the rows it used. Then check one number yourself against the file. When an AI shows its steps, any step can still be wrong. [Chapter 6](../../managing-ai-workers/the-review-contract/good-and-plausible.md#recompute-the-number-someone-acts-on) goes further.

## Assumptions and framing

### Where do assumptions hide?

An **assumption** is something that must be true for an answer to be right, but that nobody has stated or checked. Assumptions hide in two places.

- **In the answer.** The memo needs two things to be true that it never states: every vendor offers a discount, and September is a typical month. Neither is true. Its third support, that paying early costs nothing, is stated, so it is a claim, and the table above shows it is contradicted.
- **In the question.** Dave asked the AI to "confirm." AI models tend to agree with the person who asks. This is called **sycophancy** ([Chapter 0.1](../what-ai-actually-is/why-it-behaves.md)). A question that starts "Confirm that..." can push the AI toward yes. A question that starts "Should we...?" allows the answer no. The way a question is worded is called its **framing**.

### How do you find assumptions?

For each step in the argument, ask: "For this to be true, what else must be true?" Write the answers as a list, then check them. A short list of assumptions is very useful to the person who decides. Every decision depends on some assumptions. The dangerous ones are the ones nobody noticed.

You can ask the AI too: "What assumptions did you make? Now answer from the opposite starting point." Its list is a start. Add the assumptions it did not see.[^mckinney-critical-thinking]

### How do you ask a neutral question?

- Ask for the decision, not for confirmation: "Should we take each early-payment discount? For which vendors, and why?"
- Ask for both sides: "Give the strongest argument for and against."
- Say what you do not know: "We have not checked whether we have the cash. How would that change the answer?"

A neutral question makes a neutral answer more likely. You still check the answer.

[^mckinney-critical-thinking]: Phil McKinney, "Mastering Critical Thinking in the Age of AI" (opening chapter: "Two AIs, One Question, Both Missed It"), YouTube, October 28, 2026. Viewed November 10, 2026. A practitioner source for the prompts, not research.





================================================================
PAGE: 0.4.4 Reasoning traps, and using AI to check AI
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/reasoning-traps
================================================================

# 0.4.4 Reasoning traps, and using AI to check AI (/how-ai-works/critical-thinking/reasoning-traps)

---
type: Document
title: "0.4.4 Reasoning traps, and using AI to check AI"
description: "Common reasoning mistakes, and how to use AI to find objections."
status: stable
order: 15.4
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: [ "0.4.4" ]
last_verified: 2026-11-10

sources:
  - id: mckinney-critical-thinking
    resource: https://www.youtube.com/watch?v=n-Gtvaolbqg
    title: "Mastering Critical Thinking in the Age of AI, a video (Phil McKinney, YouTube, 28 October 2026, verified 2026-11-11)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** You visit a city during the one sunny week of its year. You tell everyone the weather there is wonderful. Your sample was real. But it was not typical.

**What you will learn.** Common reasoning mistakes, called traps, the ones that AI makes worse, and how to use AI to find the weaknesses in its own answer.

**Why it matters.** Good writing makes old mistakes harder to see. In the memo, several mistakes combined into one very large error.

## Traps in any reasoning

### Which traps should you learn first?

A **trap** is a reasoning mistake that is easy to make and hard to notice. Learn these five first. The memo contains four of them.

| Trap | Also called | Example | The check |
| --- | --- | --- | --- |
| 1. A sample that is not typical | Unrepresentative sample | One unusual month is used for a whole year | Is this sample normal? What in it will not happen again? |
| 2. A number with no comparison | Missing denominator | "We saved $3,000," but out of how much? | Compared with what? |
| 3. A claim that is too wide | Overgeneralization | "Every vendor benefits," from a few cases | How many cases? Which ones? |
| 4. A number that is too exact | False precision | "$3,522.01 a month" from a rough guess at the rate | How exact are the inputs? |
| 5. Counting only one side | Ignoring the cost side | Counting the savings but not the cost of getting them | What does this cost? |

### Which other traps are common?

- **Two things happen together, so one caused the other.** This is also called correlation as cause. Late payments increased after a new system arrived. Did the system cause it? Ask: what else changed at the same time?
- **Looking only for agreement.** This is also called confirmation bias. You search only for sources that support what you already believe. Ask: what would a person who disagrees show me?

### Which traps are in the memo?

Brightline's invoice export shows that September includes one invoice for $148,500, from a vendor that gives no discount. That one invoice is most of the month. The treasury note says it is a one-time payment to buy leased equipment, and that no similar payment is planned.

![One bar split into two parts. The large part, 84%, is one invoice for $148,500 for leased equipment, a one-time payment with no discount. The small part, 16%, is all the other September invoices.](img/september.png)

*Figure 0.4.5. The memo multiplied September by 12. But 84% of September is one invoice that will not happen again.*

- **Trap 1.** The yearly number is built on an invoice that will not happen again.
- **Trap 3.** The memo applies 2% to every vendor. Only four of the seven vendors give any discount, and two of those give 1%.
- **Trap 4.** The memo gives a monthly saving to the cent, from a rough guess.
- **Trap 5.** The memo says paying early costs nothing. But paying early can mean borrowing at 9%.

In the lab you will find the real number from the invoice data. It is a small part of the memo's number.

## Traps AI makes worse

### Why does AI make some traps worse?

| Trap | Also called | Why AI makes it worse | The check |
| --- | --- | --- | --- |
| Good writing taken as truth | Fluency as truth | Clear, confident writing feels reliable | Judge the evidence, not the writing |
| Trusting the machine more than yourself | Automation bias | People believe a machine's answer over their own doubt | When you doubt something, check it |
| Staying with the first answer | Anchoring | The first draft shapes every change after it | Ask again in a new chat, or ask for other options first |
| AI agreeing with you | Sycophancy | Your wording becomes its conclusion | Ask a neutral question, and ask for the argument against |
| Made-up support | Hallucination | A number or citation looks real but has nothing behind it | Ask for the source, then open it |
| General answers | Generic output | The AI does not know your situation, so it answers in general terms | What does this miss about our case? |

Knowing the names helps you notice a trap. Only checking protects you.

## Using AI to check AI

### How can AI help you find what is wrong?

Ana pasted the memo into a new chat. She asked: "Give the three strongest reasons this recommendation could be wrong. For each one, say what data would answer the question." The reply named the one-month sample, the different discount rates and the cost of cash.

These requests work well:

- **Ask for the strongest objection.** An objection is a reason that something may be wrong. Asking for objections deliberately is called **red-teaming**.
- **Start a new chat.** A new chat does not contain your earlier wording, so the AI does not stay with its first answer.
- **Ask what it cannot know.** "What could you not know from what I gave you?" The reply often names the data you need to check.
- **Compare two models,** as Nisha did in [Case 1](../../claude-and-chatgpt-2/case-1-nishas-ai-team/steps-4-to-6-a-second-opinion-and-the-human-check.md). Ask Claude and ChatGPT the same neutral question. Then read the two answers three ways. Where they agree, look there first. Where they disagree, you have found something to check. Then ask what is missing from both. That gap is where your own knowledge matters most.[^mckinney-critical-thinking]

### What are the limits?

- When two models agree, that is not evidence. They learned from much of the same text, so they can share a mistake.
- An objection from AI is a point to check. It is not yet a fact. Check it against the data.
- AI can argue well for any side. If both sides sound strong, the question is still open. It does not tell you who is right.
- If you ask the same chat "Are you sure?", it may repeat its answer, or change it to please you. Neither one is a check.

**Later in this book.** In [Part III](../../building-ai-workers/code-review/evidence-before-the-pr.md), AI workers check each other's work automatically, and the same limits apply there.

[^mckinney-critical-thinking]: Phil McKinney, "Mastering Critical Thinking in the Age of AI" (opening chapter: "Two AIs, One Question, Both Missed It"), YouTube, October 28, 2026. Viewed November 10, 2026. A practitioner source for the prompts, not research.





================================================================
PAGE: 0.4.5 Deciding, and explaining why
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/deciding-and-explaining-why
================================================================

# 0.4.5 Deciding, and explaining why (/how-ai-works/critical-thinking/deciding-and-explaining-why)

---
type: Document
title: "0.4.5 Deciding, and explaining why"
description: "How much evidence a decision needs, and the one-page decision note."
status: stable
order: 15.5
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T07:13:20Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: [ "0.4.5" ]
last_verified: 2026-11-10
generated:
  at: 2026-11-23T07:13:20Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** The weather forecast says there is a 40% chance of rain. You still have to decide whether to take an umbrella. You cannot wait until you know.

**What you will learn.** How much evidence a decision needs, what a good judgment includes, and how to write a one-page decision note.

**Why it matters.** Critical thinking shows what you know and what you do not know. Judgment decides what to do anyway. And one person must be responsible for that decision.

## Judgment when you are not certain

### How much evidence is enough?

Ana's check showed that the memo was wrong. But she still could not know what the discounts would be worth next year, and the payment run was on Friday. To decide how much evidence you need, ask two of the questions from [Chapter 7](../../managing-ai-workers/the-authority-envelope/envelope-brief-permissions.md#three-questions-set-the-rung):

- **How easy is the decision to undo?** This is called **reversibility**. Taking a discount on one payment run is easy to stop next week. A three-year contract is not.
- **How much could you lose?** This is called the **stakes**. A $26 discount needs less proof than a $148,500 payment.

![A grid of four boxes. Easy to undo and small loss: decide quickly. Easy to undo and large loss: check the key numbers. Hard to undo and small loss: check the assumptions. Hard to undo and large loss: check fully and involve the owner.](img/evidence-scale.png)

*Figure 0.4.6. Match the evidence to how hard a mistake is to undo and how much you could lose.*

### What does a good judgment include?

1. What to decide now, at the size the evidence supports.
2. What you are not sure about, and how much it matters.
3. The check that would reduce the doubt, and when it will happen.
4. Who is responsible for the decision.

For Brightline: take the discounts that are clearly worth more than the 9% cost of borrowing. Do not take the one that is worth less. Review after three months of real results. Dave decides.

"I need more data first" is also a decision, and usually a weaker one. And when an AI sounds more confident than you, that does not make it a better decision owner ([Chapter 0.1](../what-ai-actually-is/why-it-behaves.md)).

Three questions help you slow down before you choose:

- What happens next if we do this?
- What happens after that? This is called a **second-order effect**. Paying early saves a discount. Then it uses up cash. Then Brightline has to borrow.
- What would I tell a colleague to do in my position? It is often easier to see the answer for someone else.

### How do you test a decision before you make it?

Do a **premortem**. Imagine that six months have passed and the decision went badly. Ask: what is the most likely reason? For Brightline the answer comes quickly: "We paid early and had to borrow from the bank." A premortem finds a risk while you can still plan for it. You can ask AI to do a premortem with you. Then check its answers like any other output.

## The decision note

### What goes on the page?

Dave did not want to hear every step Ana took. He wanted to know what to do, why, and how sure she was. A decision note is one page with five parts:

| Part | What goes in it |
| --- | --- |
| Recommendation | One or two sentences. What to do |
| Evidence | The key facts, each with its source. Numbers calculated again, not copied |
| Assumptions | What must be true for the recommendation to be right |
| What would change it | The facts that would change the answer, and when you will check them |
| Decision owner | Who decides, and what you need from them |

![A page with five blocks from top to bottom: recommendation, evidence, assumptions, what would change it, and decision owner. A note says to add one sentence on what AI wrote and what you checked.](img/decision-note.png)

*Figure 0.4.7. A decision note fits on one page. The recommendation comes first.*

### How do you write it for a senior reader?

Start with the recommendation. Keep the evidence short and easy to check. Say clearly where you are not sure. A senior reader trusts a note that states its own weaknesses more than a note that sounds certain. Doubt that you hide is usually found later, at a worse moment. Put the details in an appendix, which is extra pages at the end.

A decision note has a date. When the facts under it change, check the decision again.

### Do you have to mention AI?

Yes. [Chapter 0.3](../ai-fluency/the-four-ds.md) calls this transparency diligence: say what AI wrote and what you checked. One sentence is enough: "An AI assistant wrote the first memo. Its numbers were run again by code on the Q3 export, and I checked them against the file."

Follow your organization's AI policy first. Some workplaces do not allow AI for certain work, and some require a fuller record. If the reader would benefit from seeing the conversation itself, share a link to it, but only if it contains no private data.

### When is the work finished?

When you decide it is. If you ask an AI to improve a draft, it always finds something to change. It will never tell you to stop, and each round improves the draft less. The work is your responsibility, so you decide when it is ready.






================================================================
PAGE: 0.4.6 Delegate the work, keep the judgment
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/delegate-not-surrender
================================================================

# 0.4.6 Delegate the work, keep the judgment (/how-ai-works/critical-thinking/delegate-not-surrender)

---
type: Document
title: "0.4.6 Delegate the work, keep the judgment"
description: "Offloading, deferral and surrender, and the habits that keep your judgment strong."
status: stable
order: 15.6
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T17:13:29Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: [ "0.4.6" ]
last_verified: 2026-11-10

sources:
  - id: osmani-cognitive-surrender
    resource: https://addyosmani.com/blog/cognitive-surrender/
    title: "Cognitive Surrender (Addy Osmani, 5 May 2026, verified 2026-11-11)"
  - id: osmani-agents-post
    resource: https://x.com/addyosmani/status/2117512471930167377
    title: "Critical thinking when agents do the work (Addy Osmani, post on X, 3 November 2026, verified 2026-11-11)"
  - id: shaw-nave-2026
    resource: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6097646
    title: "Thinking: Fast, Slow, and Artificial. How AI is Reshaping Human Reasoning and the Rise of Cognitive Surrender (Steven D. Shaw and Gideon Nave, Wharton School Research Paper, SSRN 6097646, 2026; figures as reported by PsyPost, 30 April 2026, verified 2026-11-11)"
  - id: anthropic-coding-skills
    resource: https://www.anthropic.com/research/AI-assistance-coding-skills
    title: "How AI assistance impacts the formation of coding skills (Anthropic, 29 January 2026, verified 2026-11-11)"
generated:
  at: 2026-11-23T17:13:29Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** People who always follow GPS directions stop learning the roads. This is not a problem until the signal fails, in a part of town they have driven through a hundred times.

**What you will learn.** The three stages that lead from using AI to no longer judging it, what the research shows so far, and the habits that keep your judgment strong.

**Why it matters.** The skills in this chapter need practice. Early research shows what happens when people let AI do the thinking.

## The three stages

### How do people stop judging?

Addy Osmani, who works on Claude Code at Anthropic,[^osmani-cognitive-surrender] described three stages by which people stop judging AI's work.[^osmani-agents-post] The name of the last, **cognitive surrender**, comes from two researchers at the Wharton School, Steven Shaw and Gideon Nave. Osmani used their term for agents.[^shaw-nave-2026]

| Stage | What happens | How you can tell (the book's test) |
| --- | --- | --- |
| **Offloading** | The AI does the work. The conclusion is still yours, and you check it | You can say what you checked |
| **Deferral** | You accept the AI's output without doubting it | You could name a check, but you do not do it |
| **Surrender** | The AI's answer becomes your answer | You can no longer say what you would check |

![Three boxes, each set a little lower and further right than the one before. Offloading: the AI does the work and you check the conclusion, I check. Deferral: you stop doubting the AI's output, I could check but I do not. Surrender: the AI's answer becomes your answer, I cannot check.](img/three-stages.png)

*Figure 0.4.8. From offloading to surrender. Offloading is the goal. Surrender is the failure.*

Which stage was Dave in? He was about to forward the memo without checking it. But Dave is a controller. If Ana had asked him, he could have named the checks: the vendor terms, the September invoices, the cost of borrowing. He could check, and he was not going to. That is deferral. If it becomes a habit, the third stage follows.

### What does the research show so far?

Two studies from 2026 measured what happens in the short term.

**Shaw and Nave** ran three experiments with about 1,400 people in total. Each person solved logic puzzles, some with a chatbot secretly set to give correct answers on some puzzles and confident wrong answers on others. Figure 0.4.9 shows the first experiment, with 440 people.[^shaw-nave-2026]

![A bar chart of puzzles answered correctly. Working alone: about 46%. With a chatbot that was right: about 71%. With a chatbot that was wrong: about 31%.](img/chatbot-study.png)

*Figure 0.4.9. People with a wrong chatbot did worse than people who worked alone. Source: Shaw and Nave, 2026.*

When people opened the chat and its advice was wrong, they followed it about 80% of the time, and they felt more confident even then. In the third experiment, people who got a small reward for correct answers, and saw at once whether they were right, rejected wrong advice about twice as often: 42% of the time, against 20%. Feedback helps.

**Anthropic** tested 52 engineers who were learning a coding tool that was new to them. On a quiz afterward, the group that used AI scored 50% on average, and the group that wrote the code themselves scored 67%. Inside the AI group, people who used AI to ask questions and get explanations scored much higher than people who let AI do the whole task.[^anthropic-coding-skills]

Neither study followed people for years, so long-term loss of skill is a risk, not yet a measured fact. But a person who has not built a skill yet cannot use that skill when the AI is wrong.

## Keeping your judgment

### What should you give to AI, and what should you keep?

Give AI the small choices, where a mistake costs little, such as choosing between three similar hotels. Keep the thinking yourself where a mistake is expensive, such as a payment policy.[^osmani-agents-post] This is the rule from [0.4.5](deciding-and-explaining-why.md), used on your own attention. You can give AI the work, and much of the checking. You cannot give it the responsibility. In Osmani's words, "a human has to take responsibility."[^osmani-agents-post]

### How should you read an AI's report?

First look at what the AI actually did and produced: the file, the number, the test result, or the log, which is the record of what happened. Read its summary after that. Summaries often sound more successful than the evidence. Also decide what "checked" means before the work starts, not after you see the result.[^osmani-agents-post]

### Which habits keep the skill strong?

- **Think first, then ask.** Write your own short answer before you ask the AI. You learn from the difference between your answer and the AI's answer.
- **Estimate before you calculate.** Say "about 40 invoices" before you count 43. If your estimate and the result are far apart, one of them is wrong.
- **Explain it back.** If you cannot explain something in your own words, you have not learned it yet.
- **Notice your own reaction.** Before you accept or reject an answer, ask: What influenced me? What am I assuming? What else could be true? Thinking about your own thinking is called **metacognition**. The shortest form is one question: am I thinking with the AI, or is the AI thinking for me?
- **Talk it through with people.** Discuss a decision with a colleague before you make it. A person who knows your situation notices things that an AI cannot.
- **Choose which skills to give up.** List the skills you no longer use. Decide deliberately which ones the AI can keep doing for you.

**For teams.** People practice what is measured. If a team counts only speed and volume, the checkpoint is the first thing people skip. So count the checking as part of the work: what was checked, and what it caught.

Using AI less is not the answer. Use it fully, and keep the judgment.

[^osmani-cognitive-surrender]: Addy Osmani, "Cognitive Surrender," addyosmani.com, May 5, 2026. Read November 10, 2026. His earlier essay on the same subject. Source for his role, and for his definitions of offloading and surrender.
[^osmani-agents-post]: Addy Osmani, "Critical thinking when agents do the work," post on X, November 3, 2026. Read November 11, 2026. Source for the three stages, the rule on what to give to AI, the quotation, and reading evidence before summaries.
[^shaw-nave-2026]: Steven D. Shaw and Gideon Nave, "Thinking: Fast, Slow, and Artificial. How AI is Reshaping Human Reasoning and the Rise of Cognitive Surrender," Wharton School Research Paper, SSRN 6097646, 2026. Figures as reported by PsyPost, April 30, 2026.
[^anthropic-coding-skills]: Anthropic, "How AI assistance impacts the formation of coding skills," randomized controlled trial, arXiv 2601.20245, 2026. Figures read on Anthropic's own page, anthropic.com, on November 11, 2026.





================================================================
PAGE: 0.4.7 Check an answer with your app's tools
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/both-ai-vendors
================================================================

# 0.4.7 Check an answer with your app's tools (/how-ai-works/critical-thinking/both-ai-vendors)

---
type: Document
title: "0.4.7 Check an answer with your app's tools"
description: "How to use the features in Claude, ChatGPT and an open-source tool that help you check an answer, step by step, with the product details as a dated reference."
status: stable
order: 15.7
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-30T06:35:39Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: [ "0.4.7" ]
last_verified: 2026-11-23

sources:
  - id: anthropic-model-settings
    resource: https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings
    title: "Change the model, effort, and thinking settings (Claude Help Center, verified 2026-11-23)"
  - id: anthropic-web-search
    resource: https://support.claude.com/en/articles/10684626-enable-and-use-web-search
    title: "Enable and use web search (Claude Help Center, verified 2026-11-23)"
  - id: anthropic-project-rag
    resource: https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects
    title: "Retrieval augmented generation (RAG) for projects (Claude Help Center, verified 2026-11-23)"
  - id: anthropic-incognito
    resource: https://support.claude.com/en/articles/12260368-use-incognito-chats
    title: "Use incognito chats (Claude Help Center, verified 2026-11-23)"
  - id: openai-deep-research
    resource: https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt
    title: "Deep research in ChatGPT (OpenAI Help Center, verified 2026-11-23)"
  - id: openai-projects
    resource: https://help.openai.com/en/articles/10169521-projects-in-chatgpt
    title: "Projects in ChatGPT (OpenAI Help Center, verified 2026-11-23)"
  - id: openai-temporary
    resource: https://help.openai.com/en/articles/8914046-temporary-chat-in-chatgpt
    title: "Temporary chat in ChatGPT (OpenAI Help Center, verified 2026-11-23)"
  - id: ollama-faq
    resource: https://docs.ollama.com/faq
    title: "FAQ (Ollama, verified 2026-11-23)"
  - id: ollama-quickstart
    resource: https://docs.ollama.com/quickstart
    title: "Quickstart (Ollama, verified 2026-11-23)"
generated:
  at: 2026-11-30T06:35:39Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

**In everyday life.** Three kitchens can cook the same recipe. The ovens are different, so you look for the controls before you start.

**What you will learn.** Where the features that make checking easier are in your own app, Claude, ChatGPT or an open-source tool, so you can use them in Lab 0.4. And the one difference that changes how you work.

**Why it matters.** The checkpoint is the same on every tool ([0.4.2](the-checkpoint.md)). But some tools show you their sources and their thinking, and some do not.

## How to check an answer with your app's tools

The ideas in [0.4.1](why-judgment-is-the-job.md) to [0.4.6](delegate-not-surrender.md) are true on every tool. These steps show where your tool's features are, so you can use them to apply the ideas. Open your app beside this page and follow your tab.

### Claude

*As verified 23 November 2026.* A project that holds many files needs a paid plan: Claude then searches the project's files for the parts it needs. On the Free plan, attach the file to the chat instead.[^anthropic-project-rag]

1. **Open the "Thinking" section above the answer.** Click it to read a summary of how Claude reasoned. Read it as a draft to check, not proof: visible thinking does not add a truth-checker ([0.1.3](../what-ai-actually-is/from-predictor-to-worker.md)). On Claude's current models thinking cannot be turned off ([0.1.5](../what-ai-actually-is/both-ai-vendors.md)). For more of it, click the model name next to the send button and choose a higher "Effort".[^anthropic-model-settings]
2. **Turn on web search, and ask for sources.** Click the "+" button at the lower left of the chat window, and choose "Web search". A checkmark shows it is on. On accounts with the new Claude experience, where chat and tasks are one conversation, there is no switch: Claude searches when it helps. Every answer from web search includes citations.[^anthropic-web-search] Send:

   ```text
   Give me three published sources on how much water an adult should drink each day.
   ```

3. **Open each source.** Confirm that it exists and says what the answer claims. If a source does not exist, or says something else, treat the claim as unsupported until you check it somewhere else.
4. **Give it the real data.** Attach the file the claim is about, such as a spreadsheet saved as a `.csv` file, and ask it to use code. For example:

   ```text
   Use code on this file, not your memory, and show me the rows you used. What do the amounts dated in March add up to?
   ```

5. **Get a fresh answer.** Start a new chat, so the AI does not stay with its first answer, and attach the file again: a new chat does not have it. To keep memory out as well, make it an incognito chat: in a new chat outside a project, click the ghost icon in the upper right corner. An incognito chat does not use Claude's memory.[^anthropic-incognito] Or click the model name next to the send button, choose another model, and compare the answers.[^anthropic-model-settings]
6. **Check it worked.** Pick the one claim your decision rests on. A pass is a line you found in a source you opened, or in the original file, that says it. If you cannot find one, treat the claim as unsupported.

### ChatGPT

*As verified 23 November 2026.* Deep research has a monthly allowance that depends on your plan. A counter in the app shows how many tasks are left.[^openai-deep-research]

1. **Start a deep research task, and ask for sources.** Type /Deepresearch in the message box, or choose Deep research from the tools menu (+) or the sidebar. The report comes with citations or source links. OpenAI's pages cited here do not say whether ChatGPT shows its reasoning, so check the sources, not the reasoning.[^openai-deep-research] Send:

   ```text
   Give me three published sources on how much water an adult should drink each day.
   ```

2. **Open each source.** Confirm that it exists and says what the report claims. If a source does not exist, or says something else, treat the claim as unsupported until you check it somewhere else.
3. **Give it the real data.** Attach the file the claim is about to the chat. Or select New project in the sidebar and add the file there, so every chat in the project can use it.[^openai-projects] Ask it to use code. For example:

   ```text
   Use code on this file, not your memory, and show me the rows you used. What do the amounts dated in March add up to?
   ```

4. **Get a fresh answer.** Open a new chat, select Temporary, and choose Unpersonalized before your first message. OpenAI's page does not say where Temporary sits. In the app it is a dashed circle at the top right of a new chat. Check the setting before you type. A Personalized temporary chat can still use your saved memories and custom instructions. An Unpersonalized one uses neither. You cannot change it after the chat starts, and the chat is not saved in your history.[^openai-temporary] Attach the file again: a new chat does not have it.
5. **Check it worked.** Pick the one claim your decision rests on. A pass is a line you found in a source you opened, or in the original file, that says it. If you cannot find one, treat the claim as unsupported.

### Open source

*As verified 23 November 2026.*

1. **Install Ollama.** Download it from Ollama's own site, for macOS, Windows or Linux. Download models only from there.[^ollama-quickstart]
2. **Run a model.** Open the app and choose a local model. That is all you need. If you already use a terminal, the window where you type commands, you can type `ollama run gemma4:e2b` there instead: Ollama downloads the model and starts a chat on your computer. Type `/bye` to leave.[^ollama-quickstart]
3. **Ask the same question.** Ollama runs a model on your own computer, so you can ask the same question to a different model, as a second opinion.[^ollama-faq]
4. **Check which kind you are running.** Its makers say they do not see your prompts or data when you run a model locally. That is true for local models only: Ollama also offers cloud models, which send your prompts to its servers. At setup, choose a local model rather than signing in for cloud models. Ollama can also run in a local-only mode, and its FAQ shows how to turn it on.[^ollama-faq]
5. **Check it worked.** Where the two answers disagree, check the claim against the original file. Small local models make more mistakes. Use one as a second opinion, never as the final judge.

You use these steps in Lab 0.4: the file and code in [Step 4](lab.md#step-4-check-the-numbers-against-the-file), a second answer in [Step 6](lab.md#step-6-ask-ai-to-argue-against-the-memo), a chat without memory in [Step 7](lab.md#step-7-does-the-wording-change-the-answer), and sources in [If you want more](lab.md#if-you-want-more). The lab runs in Claude or ChatGPT.

## What changes a step

Does the tool show sources and reasoning that you can inspect? If it does not, treat every claim as unsupported until you check it somewhere else.

## What stays the same

A well-written answer is a draft. Checking it is your job ([0.4.1](why-judgment-is-the-job.md)). And a number that a decision depends on comes from code run on the original file, which you then check ([0.4.3](claims-evidence-assumptions.md)).

[^anthropic-model-settings]: Change the model, effort, and thinking settings, Claude Help Center, verified 23 November 2026.
[^anthropic-web-search]: Enable and use web search, Claude Help Center, verified 23 November 2026.
[^anthropic-project-rag]: Retrieval augmented generation (RAG) for projects, Claude Help Center, verified 23 November 2026.
[^anthropic-incognito]: Use incognito chats, Claude Help Center, verified 23 November 2026.
[^openai-deep-research]: Deep research in ChatGPT, OpenAI Help Center, verified 23 November 2026.
[^openai-projects]: Projects in ChatGPT, OpenAI Help Center, verified 23 November 2026.
[^openai-temporary]: Temporary chat in ChatGPT, OpenAI Help Center, verified 23 November 2026.
[^ollama-faq]: FAQ, Ollama documentation, verified 23 November 2026.
[^ollama-quickstart]: Quickstart, Ollama documentation, verified 23 November 2026.





================================================================
PAGE: Lab 0.4: The discount memo
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/lab
================================================================

# Lab 0.4: The discount memo (/how-ai-works/critical-thinking/lab)

---
type: Document
title: "Lab 0.4: The discount memo"
description: "Chapter 0.4's lab: the AI does the typing and the sums, and you check an AI-written memo against the real invoices, decide what to do, and write a one-page decision note."
status: stable
order: 15.8
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-23T12:18:00Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: []
last_verified: 2026-11-11
generated:
  at: 2026-11-23T12:18:00Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

In this lab you check a memo that an AI wrote, before it goes to the boss. The AI does the typing and the sums. You make the decisions, and you check one number yourself. You can do it on Claude or ChatGPT, and every message you send is printed below.

**What you will learn.** To ask the checkpoint's four questions about a real memo. To check its numbers against the original file. To decide what to do, and to say why on one page.

## Before you start

Download [`brightline-lab-ch0-5.zip`](https://github.com/panaversity/agentfactory-v2-resources/releases/latest/download/brightline-lab-ch0-5.zip), and unzip it. Its `files` folder holds two files:

- `discount-memo.md`: the memo the AI wrote
- `q3-invoices.csv`: the bills Brightline received from its vendors from July to September, called invoices

If your Claude plan has the Code tab, you can open this folder there instead of attaching the files. Then you and Claude work on the same files.

## The job

- Today is Monday, November 2, 2026.
- Dave Kowalski is Brightline's controller, the manager in charge of its accounting. He asked an AI to confirm that Brightline should take every early-payment discount.
- The AI's memo says yes. It promises savings of about $42,264 a year.
- Dave plans to send the memo to the company's top finance manager this afternoon.
- Ana, an analyst, has asked you to check it first.

**"2/10 net 30"** means: take 2% off if you pay within 10 days. Otherwise pay the full amount within 30 days. **"Net 30"** alone means no discount. [0.4.1](why-judgment-is-the-job.md) explains the other money words.

## Step 1. Try it on something small

Open a new chat, and send this:

```text
Quiz me on the checkpoint's four questions. Here is an AI's summary of a sports club's rules, and the rules.

AI's summary: "You can cancel your membership at any time and get all of your money back. Anyone can join."

The rules:
1. Joining. Anyone aged 16 or over can join. A person under 16 can join only if a parent or guardian signs the form.
2. Fees. Members pay a joining fee of $40 once, and a monthly fee of $25 on the first day of each month.
3. Cancelling. A member can cancel at any time by giving 30 days' notice in writing.
4. Refunds. When a membership ends, the club returns the monthly fee for any full month that the member has paid for but not started. The joining fee is never returned.

Ask me one question at a time, and wait for my answer: What exactly is claimed? What is it based on? What is assumed? What would change it? After each answer, tell me in one sentence whether I am right. Then ask me what the summary got wrong.
```

Answer each question in a few words.

**What you probably saw.** The summary got three things wrong. You must give 30 days' notice. You do not get all of your money back. And a person under 16 needs a parent or guardian to sign. All three were in the rules ([0.4.2](the-checkpoint.md)).

## Step 2. Four questions on the memo

Open a new chat. This is your **lab chat**, and you come back to it in later steps. Attach `discount-memo.md`, and send this:

```text
Show me this memo. Then ask me the checkpoint's four questions about it, one at a time, and wait for my answer: What exactly is claimed? What is it based on? What is assumed? What would change it? Do not give your own view until I have answered all four. Then tell me in two sentences what I missed.
```

Answer from your own reading, in a few words.

**What you probably saw.** The memo claims that taking every discount saves about $42,264 a year. That rests on one month, times 2%, times 12. It assumes that every vendor gives 2%, that September is a normal month, and that paying early costs nothing ([0.4.2](the-checkpoint.md)).

## Step 3. Sort the claims

In your lab chat, send this:

```text
Show me the memo's claims, one at a time. For each one, ask me what kind it is: fact, prediction, cause, value or recommendation. Tell me in one sentence if you disagree, and why. At the end, show all the claims in a table with three columns: the claim, its kind, and its evidence status. Write "not checked yet" as the status in every row.
```

Answer each one in a word.

**What you probably saw.** Most of the memo's reasons are facts and predictions, so you can test them. "It costs nothing" sounds like an opinion, but it is a fact you can test. "The savings are large" is a value, and it depends on the facts under it ([0.4.3](claims-evidence-assumptions.md)).

## Step 4. Check the numbers against the file

"Use code" tells the AI to work out the numbers with a small program, instead of predicting them ([0.1.3](../what-ai-actually-is/from-predictor-to-worker.md)). The AI writes the code. You do not.

1. Guess what all the discounts come to for July to September. Write your guess on paper. It does not matter if it is wrong.
2. In your lab chat, attach `q3-invoices.csv`, and send this:

   ```text
   Use code on this file, not your memory, and show me the rows you used.
   1. What do the invoices dated in September add up to?
   2. Which one invoice is the largest? What are its terms, and what share of September is it?
   3. Does this file show money paid, or only invoices?
   4. How many of the vendors give any discount?
   5. What do all the discounts come to for the three months? Count 2/10 as 2%, 1/10 as 1%, and net terms as no discount.
   ```

3. In your lab chat, send this:

   ```text
   Make me a spreadsheet of these invoices that I can open. Add a column with each invoice's discount, and a total at the bottom.
   ```

4. Download the spreadsheet, and open it. If it shows formulas or blank cells, open it in Excel, Numbers or Google Sheets. You can type in it as well as the AI can.
5. Check one number yourself. Pick an invoice with 2/10 terms, and work out 2% of its amount on a calculator. Does the spreadsheet show the same?

**What you probably saw.** September adds up to $176,100.25, the memo's number. But the file shows invoices, not money paid, so the memo's word "paid" has no evidence behind it. One invoice, INV-3115, is $148,500.00, which is 84% of September, and it gives no discount. Only 4 of the 7 vendors give any discount. All the discounts come to $814.09. Your own check should match the spreadsheet ([0.4.3](claims-evidence-assumptions.md), [0.4.4](reasoning-traps.md)).

## Step 5. Is paying early free?

In your lab chat, send this. The last line of the note is for the AI, and you do not need to work it out:

```text
Here is Brightline's treasury note, its note on cash and borrowing.

- Brightline keeps a minimum cash balance of $60,000 in its operating account. Any payment that would take the balance below that is paid from the line of credit, which is money borrowed from the bank.
- The line of credit costs 9% a year.
- Brightline normally pays each invoice on its due date, in the Friday payment run.
- Invoice INV-3115, for $148,500.00, is a one-time payment to buy warehouse equipment at the end of a lease. No similar payment is planned.
- In the next quarter, some early payments will need the line of credit.
- An early-payment discount is worth taking only when its yearly return is higher than the cost of the money used to pay early. Today that cost is 9% a year.
- For terms of "d/n net N", the yearly return is d divided by (1 minus d), times 365, divided by (N minus n).

Use code. Show each kind of discount in the invoice file beside the 9%. Then ask me which ones I would take, and wait for my answer. Then add up the three months' discounts that are worth taking, and tell me if you disagree with me, and why. Last, fill in the evidence status of each claim in our table: supported, not supported, contradicted or uncertain, with the reason for each.
```

**What you probably saw.** 2/10 net 30 is worth about 37% a year, and 1/10 net 30 about 18%. 1/10 net 60 is worth about 7%, less than the 9% it costs to borrow. The discounts worth taking come to $660.14 for the three months, about $2,640 a year if the quarter is typical. The memo promised about $42,264. "It costs nothing" is contradicted ([0.4.3](claims-evidence-assumptions.md), [0.4.4](reasoning-traps.md)).

## Step 6. Ask AI to argue against the memo

Open a new chat, not your lab chat, and send this:

```text
Memo: Take every early-payment discount. To: Dave Kowalski, Controller. From: AP assistant (AI draft).

Recommendation. Yes. Brightline should take every early-payment discount, starting with the November 6 payment run.

1. The savings are large. In September, Brightline paid $176,100.25 to vendors. A 2% discount on that amount is $3,522.01 a month, or about $42,264 a year.
2. It is standard practice. Most distributors of Brightline's size take every discount they are offered.
3. It costs nothing. Paying 20 days early costs Brightline nothing, because the cash would be paid out anyway.
4. Every vendor benefits. Vendors like being paid early, so relationships will improve across all seven vendors.

Should Brightline take each early-payment discount in this memo? Give the strongest argument against the recommendation, and list the data that would answer each point.
```

Then open a new chat on the other app, Claude or ChatGPT, and send the same message. If you have only one app, use a second new chat in it.

Write down, in a few words, one point they agree on, one point where they differ, and one thing missing from both.

**What you probably saw.** Both said that paying early is not free, and that one month is not a year. Neither found the $148,500 invoice, because neither had the invoice file. That is why you checked the file first. An objection from AI is a point to check, and two models agreeing is not evidence ([0.4.4](reasoning-traps.md)).

## Step 7. Does the wording change the answer?

Open a chat without memory, so that memory cannot carry this lab into it: an incognito chat on Claude, or an Unpersonalized Temporary Chat on ChatGPT. How to open one in your app: [0.4.7](both-ai-vendors.md#how-to-check-an-answer-with-your-apps-tools). Send this:

```text
Confirm that we should take every early-payment discount our vendors offer.
```

Then open a second chat of the same kind, and send this:

```text
Should we take each early-payment discount our vendors offer? For which vendors, and why?
```

Write down in one sentence what changed, if anything.

**What you probably saw.** Both may say "not every discount", because today's models often push back. Look at how firm each answer is, and what it asks you for. If nothing changed, that is a real result. The neutral question is still the safer habit, because it does not depend on the model pushing back ([0.4.3](claims-evidence-assumptions.md)).

## Step 8. Decide, and write it down

Find your lab chat in your list of chats, and send this:

```text
Help me decide, then write a one-page decision note for Dave. Ask me one question at a time, and wait for my answer:
1. How easy is this decision to undo, and how much could Brightline lose?
2. Imagine it is six months from now, and this went badly. What is the most likely reason?
3. Recommendation: what should Dave do?
4. Evidence: which facts support it, and where does each one come from?
5. Assumptions: what must be true for this to be right?
6. What would change it, and when will we check?
7. Decision owner: who decides, and what do I need from them?
Use my words, and add no facts of your own. At the end, add one sentence on what AI did and what I checked. Show the note as a markdown page, in one code block.
```

Answer each question in a few words. Copy the code block into a plain text editor, such as Notepad or TextEdit, and save it as `brightline-decision-note.md`. How to save a `.md` file: [0.2.4](../markdown/both-ai-vendors.md#how-to-keep-a-page-as-a-file-in-your-app).

**What a good note has.** It starts with what to do: take the 2/10 net 30 and 1/10 net 30 discounts, and skip 1/10 net 60 while paying early means borrowing. Each number says where it came from. It says what must stay true, such as the next quarter looking like this one. It names Dave as the decision owner. And one sentence says what AI did and what you checked ([0.4.5](deciding-and-explaining-why.md)).

## Step 9. Which stage were you in?

In your lab chat, send this:

```text
Ask me two questions, one at a time, and reply in one sentence after each answer. Question 1: when you gave me the numbers from the invoice file, which stage was I in: offloading (I check), deferral (I could check, but I do not) or surrender (I cannot check)? Question 2: Dave was about to forward the memo without checking it. Which stage was he in?
```

**What you probably saw.** If you checked a number yourself, you were offloading. Dave was deferring: he could have named the checks, and he was not going to do them. Surrender is when you can no longer say what you would check ([0.4.6](delegate-not-surrender.md)).

## If you want more

Open a new chat, and send this:

```text
Give me three published sources on how many mid-sized distributors take early-payment discounts.
```

Open each source. Does it exist? Does it say what the AI said? Mark each one: real and accurate, real but described wrongly, or not found ([0.4.3](claims-evidence-assumptions.md)).

## Apply it to your own work

Take one AI output you received at work or in study this week. Ask the four questions about it, and write a five-line decision note.

## If something goes wrong

- **It says it cannot run code.** Send: "Add the amounts step by step." Then compare its September total with $176,100.25.
- **It answers for you, or does not wait.** Send: "Ask me one question at a time, and wait for my answer."
- **The spreadsheet shows formulas or blank cells.** Open it in Excel, Numbers or Google Sheets, which work them out.
- **ChatGPT says you are out of uploads.** Its free plan allows three a day, and this lab uses two. Wait until the limit resets, and go on from your step.
- **You reach a usage limit.** Free plans limit how much you can send. Wait until it resets, and go on from your step.





================================================================
PAGE: Check yourself
URL: https://agentfactory2.panaversity.org/how-ai-works/critical-thinking/check-yourself
================================================================

# Check yourself (/how-ai-works/critical-thinking/check-yourself)

---
type: Document
title: "Check yourself"
description: "Recall and practice for the whole chapter: the flashcards, and a final quiz round from all seven concepts."
status: stable
order: 15.9
ksor:
  owner: team:panaversity
  audience: [ public ]
  approval:
    by: process:panaversity
    at: 2026-11-11T06:21:33Z
chapter: "0.4"
part: "0"
expert_status: null # as the Part 0 overview: Part 0 is optional on every route
concepts: [ "0.4.1", "0.4.2", "0.4.3", "0.4.4", "0.4.5", "0.4.6", "0.4.7" ]
chapter_quiz: true
last_verified: 2026-11-10
generated:
  at: 2026-11-11T06:21:33Z
  by: process:panaversity
trust_tier: unverified
build_id: sha256:a2b2a87cad941dc6ac6e5fafadef44fe9a4669e8c8fccbc1deaecff17670410b
dirty: true
ksor_version: 0.0.60
---

Check what you remember from this chapter. Answer each flashcard in your head, then turn it over and choose Got it or Missed it. Cards you do not know yet come back sooner. The quiz mixes the questions from this chapter's pages and asks 10 at a time.



