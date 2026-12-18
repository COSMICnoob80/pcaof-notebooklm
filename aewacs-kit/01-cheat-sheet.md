# PCAO-F ONE-PAGE CHEAT SHEET
Built from The AI Agent Factory v2 (agentfactory2.panaversity.org), Appendix C and Parts 0 to II, 18 Dec 2026.
Bold must-know items come from Domains 2, 4 and 6 (55% of the paper).

## THE EXAM
- Exam 2, Full Certification: 70 work-scenario questions, 120 minutes, about 1 minute 43 seconds each.
- Exam 1, Basic Concepts: 35 questions, 60 minutes, over Claude and ChatGPT 2.0, Five Horizons, Preface and Part 0.
- Every question is judgment: "what do you do next", never "what is X".
- Read how many answers each stem asks for ("Choose two" exists).

## THE SIX DOMAINS AND WEIGHTS
1. Task Definition and Prompting: 15 percent
2. Output Evaluation and Quality Control: 20 percent
3. Capability, Model, and Context Selection: 15 percent
4. Workflow Design and Integration: 18 percent
5. Configuration and Knowledge Management: 15 percent
6. Responsible Use, Data Protection, and Governance: 17 percent

## DOMAIN 1, TASK DEFINITION AND PROMPTING (15 percent)
- Write the brief in four parts: Outcome (what exists when done, and "done well"), Context (who, why, what to work from), Format (shape and where it goes next), Constraints (rules and how far it may go). (5.1)
- Change the part that failed, not the whole prompt. Trace a weak answer to missing context, an unclear instruction, a missing limit, or the wrong strategy. (5.2)
- Split work too big for one request into stages, with a check between stages. (5.3)
- Autonomy in the brief can only narrow the worker's Authority Envelope, never widen it. (7.1)
- Name only the steps that must be followed; brief by outcome, not by keystrokes.

## DOMAIN 2, OUTPUT EVALUATION AND QUALITY CONTROL (20 percent)
- MUST-KNOW. Write the Review Contract BEFORE you delegate, as its own document. Four questions: what must be checked; what evidence comes back; what counts as success; what stops the worker. (6.1)
- MUST-KNOW. Plausible is not good. Fluent prose, neat structure, confident totals and citations are not evidence (processing fluency). (6.2)
- MUST-KNOW. Run the four checks: recompute any number someone acts on; trace every claim to its source; match every source ID exactly once; compare facts across files. (6.2)
- Asking the worker to confirm its own work is not a check. Independent verification or a second person is. (Appendix C)
- Judge an output against its requirements, sources and professional standards: ready to use, needs revision, or needs human correction. (Appendix C, Domain 2)
- Size review depth to stakes, reversibility and whether the work leaves the company. (6.1, 6.3, Appendix C Domain 2)

## DOMAIN 3, CAPABILITY, MODEL, AND CONTEXT SELECTION (15 percent)
- Five places an answer comes from: context (what the worker sees now), memory, the case file (SSoR), the official record (KSoR), the company's current systems (DSoR). (8.1)
- One fact, one authority. Memory is never the authority; when memory disagrees with any of the other four, memory loses. (8.1, 4.3)
- The worker works only from its context. The other four reach it only by being put into that context. (8.1)
- Pick the surface and the model by the task's stakes, speed and cost; prefer the tier (fast, thinking, flagship) over version names. (2.4, Tour: Which model)
- In a long chat, decide when to restart, summarize, save to a project, or rely on memory; memory is continuity, never authority. Review, edit and delete memories. (8.2)

## DOMAIN 4, WORKFLOW DESIGN AND INTEGRATION (18 percent)
- MUST-KNOW. Three gates before any recurring work: does an ordinary tool already do it? once or every week (frequency, consistency, payoff)? can you say what finished looks like with one check under a minute? (9.1)
- MUST-KNOW. For each step assign the worker, a person, or the worker with a person's review, by cost of error, reversibility and who is accountable. The deciding factor is the screen whose answer would change the choice. (9.1, 10.1)
- MUST-KNOW. Simplest approach that works: a fixed path (scheduled job with a fixed brief), then an agent, then more. A schedule is a trigger, not a kind of worker. (9.1, 9.3)
- MUST-KNOW. Write every human gate as a rule: who reviews, what they check, when. "A human will review it" is an intention, not a control. (10.4)
- Cloud task runs with the laptop closed; desktop task needs the computer awake and the app open. Each run usually starts fresh, so keep inputs and outputs somewhere that lasts. (Work that runs while you sleep)
- When output disappoints, find the cause cheapest first: the brief, the inputs, tools and permissions, capacity, task fit. (11.2)

## DOMAIN 5, CONFIGURATION AND KNOWLEDGE MANAGEMENT (15 percent)
- Keep four things apart: instructions (standing rules), knowledge (the record it answers from), skill (the method), memory (continuity only). (8.3)
- Upload or connector: a connector reaches whatever its login can open, so grant only what the task needs. (8.3, 7.2)
- Put standing rules in persistent instructions; put the rest in each request. (8.3, Appendix C)
- KSoR is one approved record with a named owner and approver. An out-of-date concept is fixed through its owner and approval, never by pasting a correction into a chat. (4.2, 8.3, 11.3)
- When a setup that worked starts giving worse answers, find the layer that changed: instructions, knowledge, a skill, or memory. (11.2)

## DOMAIN 6, RESPONSIBLE USE, DATA PROTECTION, AND GOVERNANCE (17 percent)
- MUST-KNOW. Three answers for a proposed use: appropriate, appropriate with review (the exam guide says "appropriate with safeguards"), inappropriate. Classify the activity delegated, not the whole subject; name the deciding factor. (10.1)
- MUST-KNOW. Five screens: fit, reversibility, consequence of error, human judgment, accountability. Do not score and add; ask which one decides. (10.1)
- MUST-KNOW. Data tiers: green (public or approved), yellow (check first or add a control), red (only by an approved route: passwords, bank accounts, government IDs, health records, privileged advice). Unsure means choose the higher tier. Remove identifiers the task does not need, free text included, before upload; confirm the route; choose the control. (10.2)
- MUST-KNOW. A person must sign when an output: commits money above the set limit; changes an official record; goes to auditors, regulators, tax authorities or courts; states balances, amounts owed or a position in a dispute to someone outside; decides something about a person (hiring, pay, discipline). Accountability does not move to a tool. (10.4)
- MUST-KNOW. A defined gate names who reviews, what they check, and when they check (before the output becomes hard to undo). (10.4)
- A standing worker's initiative: observe and recommend freely to the people and channels you named; draft or execute only inside the Authority Envelope. (9.3)

## THE STRUCTURES YOU MUST BE ABLE TO NAME
- Three limits, outer to inner: Authority Envelope (written by the owner, kept in the Role Contract) > Autonomy in the brief (narrows only) > Permissions (the settings that enforce; they set the blast radius). (7.1, 7.2)
- Four rungs of autonomy: observe, recommend, draft, execute. Execute with approval is still execute. The line that matters most is between draft and execute. (7.1)
- Blast radius is everything the worker could affect if it went wrong; permissions set it, not the envelope. Three settings rules: grant what the task needs; make "can" no wider than "may"; know whose name it acts in. Where no setting can enforce a line, write a gap list and keep that action yourself. (7.2)
- Six layers: channels, runtime, memory, KSoR, SSoR, DSoR, with the human principal above. KSoR knows; memory remembers; SSoR tracks where the work stands; DSoR acts. (4.1)
- 10-80-10: the human defines the first 10 (intent, scope, authority, review contract); the worker runs the middle 80; the human verifies the final 10 (evidence review, correction, approval). (3.1)
- Role Contract: the portable business definition of a worker, sixteen elements plus kind (Delegated or Standing) and a change log, on one page. Portable, owned, checkable. (2.6)
- Two kinds of worker: a Delegated AI Worker completes a briefed task and stops; a Standing AI Worker holds an ongoing role, lasting identity, triggers. (2.3, 9.3)

## THE FIVE PATTERNS BEHIND THE RIGHT ANSWERS (Appendix C)
1. Verify independently. Check each figure and quote against the files or another trusted source; asking Claude to confirm its own work is not a check.
2. Find the layer that changed, and fix that. Stale price list points to knowledge; another client's words point to memory.
3. Protect data before it is shared. De-identify before upload, free text included; set memory to match. Incognito, a restricted project or "clean it after upload" all share it first.
4. Size the action to the problem. Deleting every figure throws away what was right; a stronger model fixes none of the real causes.
5. A person stays accountable. Claude drafts; the manager checks before it goes out.

## THE ANSWER METHOD TO MEMORISE
1. What is the cost of this step being wrong, and is it reversible?
2. Who is accountable for the outcome? Never the model.
3. Where is the gate, the point a person must stop and check?
4. Which layer is failing: the brief, the instructions, the knowledge source, a skill, or memory? Fix that layer.
5. Fix it in configuration, not in another round of chat.
If an answer is confident and fluent, that is a style, not a verdict.

## EXAM-WORD TO BOOK-WORD PAIRS (Appendix C)
- Prompt = Brief
- Role, context, task, output format = Outcome, context, format and constraints, with a role line where it helps
- Project instructions, persistent instructions = Standing instructions
- Scoped memory = A project's memory kept to that one body of work
- Appropriate with safeguards = Appropriate with review
- Anonymization = De-identified, pseudonymized or redacted data
- Needs human override = Requires human correction
- Under-specification = The brief never included what the work needed
- Stale configuration = A setup that drifted, such as a source out of date
- Least privilege = Grant what the task needs
- Approved knowledge the worker answers from = KSoR, the governed record of what is officially true
- The job a project's instructions describe = Role Contract
- Human oversight, and what the worker may do = Authority Envelope
