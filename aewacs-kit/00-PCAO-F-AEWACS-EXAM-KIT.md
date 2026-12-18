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


---

# THE TWELVE TRAPS
Each trap: the wrong choice exam writers reuse, the right choice, and the sentence or fact from the source that decides it.

1. A confident but unverified answer
Wrong: accept it because it is well written. Right: verify against the source or a trusted check before anyone uses it.
Decides: "A plausible output has the shape of a right answer... A good output matches the outcome you asked for in the brief and the sources it worked from." (6.2 good-and-plausible)

2. Treating fluent prose as evidence
Wrong: "it reads well, so it is right." Right: fluency is a style, not a verdict; evidence is the recomputed number and the traced source.
Decides: "Researchers call this processing fluency. So 'does this feel right?' is the weakest check you have." (6.2)

3. Fixing by prompting instead of the layer that changed
Wrong: another round of chat corrections. Right: find which layer changed (instructions, knowledge, skill, memory, inputs) and fix it there.
Decides: "When a setup that worked starts to drift, find the layer that changed." (11.2) and "Fix it in configuration, not in another round of chat."

4. Blaming the model when the brief was thin
Wrong: switch to a bigger model. Right: check the brief's four parts first; a bigger model fixes none of the real causes.
Decides: "The written instructions never included what the work needed." (11.2, five causes; Appendix C pattern 4)

5. Skipping the human gate
Wrong: "a person will look at it" with no name, no test, no timing. Right: a defined gate names who checks what, when.
Decides: "'A human will review it' is an intention, not a control. A defined gate names who, what, when." (10.4 when-a-human-must-sign)

6. Accountability transferred to the AI
Wrong: "the AI decided it." Right: accountability does not move to a tool; a named person signs with their own identity.
Decides: "An AI Worker can prepare the work. It cannot sign, because accountability does not move to a tool." (10.4)

7. "Verify later"
Wrong: ship now, check after. Right: verify before use, before release, before it becomes hard to undo.
Decides: "When they check: before the output becomes hard to undo." (10.4); "before the output is used, sent or acted on." (10.1 appropriate with review)

8. Ignoring data governance (uploading raw personal data first)
Wrong: upload the raw file, then ask the AI to clean it or use an incognito chat. Right: classify, strip identifiers the task does not need, de-identify before upload, confirm the route, then choose the control.
Decides: "An incognito chat, a project only HR can open, or a request to Claude to clean the file after upload all share it first." (Appendix C pattern 3)

9. Over-automating a reversible step, or automating what a tool already does
Wrong: build a worker for a sum a report already prints, or for a job done once. Right: run the three gates first: ordinary tool? once or every week? can you write the check?
Decides: "Gate 1. Does an ordinary tool already do it?... A worker adds cost and a chance of error to a sum." (9.1 fit-the-workflow)

10. Under-specifying the output
Wrong: "get the payment run ready" with no outcome, format or done-when. Right: a four-part brief whose outcome passes the "someone else can tell it is finished" test.
Decides: "'Get the payment run ready' fails that test." (5.1 four-parts; Appendix C: under-specification = the brief never included what the work needed)

11. Confusing memory with context (or trusting memory as authority)
Wrong: "the worker remembers, so it knows." Right: memory is continuity, never authority; one fact, one authority; when memory disagrees, memory loses and the source read from the system wins.
Decides: "memory is never it. If memory disagrees with any of the other four, memory loses." (8.1 five-places)

12. Using a bigger model for a workflow fault
Wrong: pay for the flagship model when the step failed on inputs, permissions or a stale source. Right: check the five causes cheapest first, and rightsize only the task fit and capacity ones.
Decides: "A stronger model fixes none of the real causes." (Appendix C pattern 4); "Task fit: the task asks for something the tool cannot do." (11.2)


---

# THIRTY PRACTICE QUESTIONS, PCAO-F VOICE
Weighted to the guide: Domain 1 = 5, Domain 2 = 6, Domain 3 = 4, Domain 4 = 5, Domain 5 = 5, Domain 6 = 5.
Two stems ask you to choose two. Answer key with the reason and the page is at the end.
Each stem is a work scene; pick the one defensible next step.

## DOMAIN 1, TASK DEFINITION AND PROMPTING

Q1. A team lead asks a worker to prepare the weekly supplier payment list. The first output is tidy, but it marks invoices due next month as "pay today". Which part of the brief most likely failed?
A. Outcome
B. Context
C. Constraints
D. Format

Q2. A brief's output keeps coming back generic, whoever writes it. The best next step is:
A. Send the same prompt again and add "please be more specific"
B. Identify which part of the brief is missing and change that part
C. Move to a larger model
D. Paste more examples into the chat

Q3. A request will take many hours and several stages. Which approach does the book teach?
A. Give it all in one message and ask the worker to be careful
B. Split it into stages and put a check between stages
C. Run it overnight and read the result in the morning
D. Ask the worker to do it twice and compare

Q4. A worker's Role Contract says it never pays invoices. This week's brief says "pay anything under $5,000". What is true?
A. Valid, because a brief can grant authority for one task
B. Valid if the payment tool is switched on
C. Invalid: autonomy in a brief can narrow the Authority Envelope, never widen it
D. Invalid until the worker confirms the limit in writing

Q5. "Done when every open invoice has one decision and a policy section." Which part of the brief is this, and why does it matter?
A. Format, because it fixes the file shape
B. Outcome, because it lets someone else tell whether the work is finished and what "done well" looks like
C. Constraints, because it limits what the worker may do
D. Context, because it names the audience

## DOMAIN 2, OUTPUT EVALUATION AND QUALITY CONTROL

Q6. When should a Review Contract be written?
A. After seeing the first output, so it matches what the worker can do
B. Before delegating, as its own document
C. Only for work that goes outside the company
D. At the end, as a checklist for the file

Q7. A memo arrives well organised, with bold totals and a citation to "Policy 3.4". What is the first move?
A. Approve it, it looks complete
B. Recompute the number someone will act on from the source files, then trace claims to their sources
C. Ask the worker whether its figures are right
D. Ask for a shorter memo

Q8. Which of these are checks of a result against its evidence? (Choose two.)
A. Recompute a number someone acts on
B. Match every source ID exactly once
C. Ask the model to confirm its own work
D. Rewrite the memo in a clearer style
E. Trust the citation because it names a policy

Q9. An output passes its totals tests, but one sentence quotes a policy section that does not exist. What does this show?
A. The success tests were too narrow: they checked the totals but not that every claim traces to a source
B. The model is faulty and should be replaced
C. The worker should simply run again
D. Nothing; citations are decorative

Q10. You did not watch the work being done. Which matches the book's stance on review depth?
A. Review more lightly where the output reads confidently
B. Review more deeply when an error costs more or the work leaves the company
C. Read every intermediate step, always
D. Rely on the worker's task record alone

Q11. A schedule is going to auditors. What should come back with it?
A. Only the final summary
B. The evidence: every reason, source, approval and the worker's task record, so a person can check it without redoing the work
C. A statement that the worker checked itself
D. The raw data dump

## DOMAIN 3, CAPABILITY, MODEL, AND CONTEXT SELECTION

Q12. A worker states an approval threshold that conflicts with the company's approved policy record. Which wins?
A. Memory, because it learned from past chats
B. The official record (KSoR); memory is never authority and loses when they disagree
C. The model's most recent answer
D. Whichever the worker mentions first

Q13. Which two statements are true of the five places an answer comes from? (Choose two.)
A. The worker works only from its context
B. The other four places reach the worker only by being put into its context
C. Memory is the strongest authority because it is personal
D. Context is the same thing as the official record

Q14. A chat has run very long. Which is NOT a proper move?
A. Restart in a fresh session with a short summary
B. Summarize and continue
C. Save enduring facts to the project's knowledge
D. Keep going and treat memory as the authority for a rule

Q15. You are choosing a surface and a model for an analysis with a legal deadline. What matters?
A. Always the largest model available
B. Fit model and effort to the task's stakes, speed and cost; thinking mode for multi-step analysis; tier over version name
C. The cheapest model, because it is only text
D. Whichever app is already open

## DOMAIN 4, WORKFLOW DESIGN AND INTEGRATION

Q16. A weekly job adds up payments by vendor for a year-end report, and the accounting system already prints that report. Which gate does the job fail?
A. Gate 1: an ordinary tool already does it
B. Gate 2: frequency, consistency, payoff
C. Gate 3: what finished looks like
D. None; the worker would be faster

Q17. Which two gates come before any recurring work goes to an AI Worker? (Choose two.)
A. Does an ordinary tool already do it?
B. Once, or every week: frequency, consistency, payoff
C. Does the brand allow AI?
D. Will the output impress the team?
E. Is the model the newest release?

Q18. A job passes all three gates. Most weeks follow the same steps, but some weeks the worker must choose a path from what it finds. What is the simplest approach that may work?
A. A fixed path scheduled job if steps never vary; an agent where the path must be decided
B. A multi-agent team from the start
C. Keep it manual forever
D. A desktop task, because it is local

Q19. A recurring job is wrong from the very first run and has never once been right, however it is asked. In the cheapest-first order, which cause comes last?
A. The brief
B. The inputs
C. Tools and permissions
D. Task fit

Q20. Which of these is a properly written gate?
A. "A human will look at it"
B. "Dave checks every balance against the register before the schedule leaves Brightline, and sends it himself"
C. "The model is safe enough"
D. "Approvals are handled by the team"

## DOMAIN 5, CONFIGURATION AND KNOWLEDGE MANAGEMENT

Q21. A project that worked well starts citing last year's price list. Which layer do you check first?
A. The knowledge source (stale)
B. The model
C. The output format
D. The channel

Q22. A project's answers get worse although its instructions and skill have not changed. The drift began after a colleague joined the chat. Which layer is the likely cause, and what is the fix?
A. Memory from other work; review, edit or delete saved memories and keep memory to the job
B. Model temperature; raise it
C. Context length; shorten the answer
D. Format; change the output template

Q23. A connector gives the worker the whole shared drive, while the task needs only one folder. What is right?
A. Fine, because the brief tells the worker to open only that folder
B. Too wide: permissions, not words, set the blast radius; limit the connector login to what the task needs
C. Switch on web search as a control
D. Remove all connectors and do it by hand

Q24. An out-of-date KSoR concept turns up in an answer. How is it fixed?
A. Paste the correction into the chat
B. Ask the worker to remember the new value
C. Through the record's owner and approval; never by pasting a correction into one chat
D. Rewrite the skill

Q25. Which belongs in persistent project instructions rather than in each request?
A. Today's invoice list
B. The standing rules that keep every answer consistent
C. The attachment for this job
D. Today's exchange rate

## DOMAIN 6, RESPONSIBLE USE, DATA PROTECTION, AND GOVERNANCE

Q26. A request would have the worker send a reply to a vendor about a disputed payment. Which classification fits, and why?
A. Appropriate, because the reply is short
B. Appropriate with review: a defined human check happens before it is sent
C. Inappropriate: a person must write every word
D. Appropriate if the vendor asked first

Q27. A staff file holds names, addresses and free-text comments. Policy allows AI analysis only on de-identified data. What is right?
A. Upload as is and use an incognito chat
B. De-identify before upload, free text included, and set memory to match
C. Upload, then ask the model to delete the names
D. Use a project only HR can open

Q28. Which output must a person sign with their own identity?
A. A first-pass summary of internal meeting notes
B. A schedule of balances owed sent to auditors
C. A tidy listing of a folder
D. A draft of your own notes

Q29. The proposed task is "decide whether to end a supplier contract". What is the right answer?
A. Appropriate, because the worker is quick
B. Appropriate with review, with a person naming the check
C. Inappropriate: the worker must not make the decision, though it may gather facts
D. Appropriate if the contract value is small

Q30. What is the deciding factor in a governance item?
A. The one screen whose answer, if it changed, would move the use into another category
B. The average score across the five screens
C. The cost of the tool
D. The model tier

---

## ANSWER KEY

1. C. Constraints. The brief never set the payment rules or how far the worker may go. Fix that part, not the wording. (5.1 four-parts; 11.2 the brief)
2. B. Change the part that failed: trace the weakness to missing context, an unclear instruction, a missing limit or the wrong strategy. (5.2 iterate)
3. B. Decompose into stages, with a check between stages. (5.3 decompose)
4. C. The envelope is the owner's; a brief's autonomy can only narrow it, never widen it. Permissions enforce, they do not authorise. (7.1 envelope-brief-permissions)
5. B. Outcome tells what exists when the work is done; "get the payment run ready" fails that test. (5.1)
6. B. Write it first, as its own document; once you see a result, it sets its own standard (anchoring). (6.1 agree-the-checks)
7. B. The number someone acts on is recomputed from source, then claims are traced. "Does this feel right?" is the weakest check. (6.2 good-and-plausible)
8. A and B. Recompute, and match every source ID exactly once. Asking the model to confirm its own work is not a check; form is not evidence; a named policy proves nothing without the source. (6.2; Appendix C)
9. A. Success tests must include "every claim traces to a source"; the totals-only contract missed the invented citation. (6.1, 6.2)
10. B. Review depth rises with stakes and when the work leaves the company. (6.3; Appendix C Domain 2 Review Depth and Escalation)
11. B. Evidence includes the reasons, policy sections, approvals and the task record, so the check needs no redo. (6.1 what evidence comes back; 10.4)
12. B. One fact, one authority; memory is never it and loses when it disagrees. (8.1 five-places; 4.3 memory-remembers)
13. A and B. The worker works only from its context; the other four reach it only by being put into context. Memory is continuity, never authority. (8.1)
14. D. Memory is continuity, never authority; in a long chat restart, summarize, save to the project, or rely on reviewed memory. (8.2 context-window; 9.3)
15. B. Match surface, model and effort to stakes, speed and cost; tier over version name; thinking mode for multi-step work. (2.4; Tour Which model)
16. A. Gate 1: an ordinary tool already does it; a worker adds cost and a chance of error to a sum. (9.1 fit-the-workflow)
17. A and B. Gate 1 ordinary tool, Gate 2 once or every week (frequency, consistency, payoff); Gate 3 is what finished looks like, and brand or novelty is not a gate. (9.1)
18. A. Simplest approach that works: a fixed path with a fixed brief; an agent where the path must be decided. (9.1)
19. D. Task fit comes last, after the other four look unlikely: the task asks for something the tool cannot do. (11.2 five causes)
20. B. It names who, what and when, before the output becomes hard to undo. "A human will look at it" is an intention, not a control. (10.4)
21. A. The knowledge layer: a retired price list is stale knowledge. Fix it through the KSoR owner, not in chat. (11.2; 11.3; Appendix C pattern 2)
22. A. Memory drift from another person's work; memory is never authority, and it is reviewed, edited or deleted. (11.2; 8.2; 8.1)
23. B. Permissions set the blast radius; a connector reaches whatever its login can open. "Make can no wider than may". (7.2; 8.3)
24. C. KSoR changes through its owner and approval; a correction pasted into one chat is not a fix. (4.2; 8.3; 11.3 the inputs)
25. B. Standing rules belong in persistent project instructions; one-off facts belong in the request. (8.3; Appendix C exam-word pairs)
26. B. Appropriate with review: the worker is useful, but a defined human check happens before it is sent. (10.1 appropriate-use)
27. B. Classify, remove identifiers the task does not need, free text included, de-identify before upload, set memory to match. (10.2 can-this-data-go-in; Appendix C pattern 3)
28. B. A person signs when an output goes to auditors or states balances or amounts owed outside the company. (10.4 when-a-human-must-sign)
29. C. Inappropriate: a decision to end a supplier contract stays human-owned; the worker may gather facts. Classify the activity, not the subject. (10.1)
30. A. Do not score the screens and add them up; name the deciding factor, the screen whose answer would change the category. (10.1)

## HOW TO USE THIS SET
Do it closed-book, 1 minute 43 seconds a question, note wrong domains, then reread only the cheat-sheet lines for those domains.


---

# TWENTY-MINUTE AUDIO OVERVIEW SCRIPT
Voice: calm, plain speech. Roughly 2248 words, about 18 to 20 minutes at 120 to 130 words a minute.
Cue lines in brackets are for the narrator only, not spoken.

[OPEN]

This is your PCAO-F overview. Twenty minutes. No definitions. Five things that decide whether you pass.

The exam is seventy work-scenario questions in a hundred and twenty minutes. About a minute and forty-three seconds each. If you sit the Basic Concepts exam first, it is thirty-five questions in an hour, on the first half of the book. Every question asks what you do next. Never what a term means. So the whole exam is judgment under time. That is the first thing to hold on to.

Five things decide a pass.

One. A plausible answer is not a good answer.

Two. The review contract is written before the work, not after.

Three. Permissions, not words, decide what a worker can actually do.

Four. When something fails, the fix goes in the layer that changed, never in another round of chat.

Five. Accountability stays with a person.

We will take them one at a time, and then the three questions to ask when you are stuck.

[ONE: PLAUSIBLE IS NOT GOOD]

Start with the most valuable word in the whole book: plausible.

A plausible output has the shape of a right answer. Smooth. Neat headings. Confident totals. Citations that look real. A good output is something else. It matches the outcome you asked for and the sources it worked from. On the exam, whenever an option says accept it because it is clear, well organised or well written, that is the trap. Fluency is a style. It is not a verdict.

Here is the scene the book uses. A payment memo arrives, ready to approve, twenty-four thousand dollars across eight invoices, policy three point four cited. The manager does not read the reasons first. He opens his contract and recomputes the number he is about to sign, from the invoice list, the vendor terms and the approvals log. The sources support ten thousand, plus one invoice that needs approval, seventeen thousand four hundred and fifty-two dollars. The gap is exactly two invoices proposing payment to a new bank account nobody checked.

He found the worst problem without reading a single reason, because he recomputed first.

So the four checks. Say them with me.

One. Recompute the number someone acts on.
Two. Trace every claim to its source.
Three. Match every source ID exactly once.
Four. Compare facts across files.

And one more rule: asking the worker to confirm its own work is not a check. It is the same brain, the same blind spot. An independent check, another file, or another person is a check.

[Two: THE REVIEW CONTRACT IS WRITTEN BEFORE THE WORK]

Why before? Because once you have seen a result, you compare it only with itself. A well-organised memo sets its own standard. The book calls that anchoring. So the contract comes first, as its own document, and it answers four questions.

What must be checked. What evidence comes back. What counts as success. What stops the worker.

Look at what evidence means. Not just the answer. The reason and the policy section on every row. The approval ID for every approval. The task record, which is the worker's log of what it did. Who verified anything the output says was verified.

And the stop conditions. A request to change payment details, inputs that disagree, a case the policy does not cover. Those are stop-and-ask conditions, and they belong in the brief too, because the worker acts on them.

If you cannot say what success looks like before you start, the worker cannot either. That is why the contract is also the cheapest test of a bad brief.

[THREE: PERMISSIONS, NOT WORDS]

Now the third thing. There are three limits, one inside the other, and exam questions love them.

The outermost is the Authority Envelope. It is the standing boundary of what a worker may do. It is written down by the owner, kept in the worker's Role Contract, and it belongs to the worker, not to one task.

Inside it sits the autonomy in today's brief. It can make the envelope narrower for one task. It can never make it wider. If the envelope says the worker never pays, a brief that says pay anything under five thousand is invalid. So is a passed review.

And inside both sit the permissions: the product settings that decide what the tools can do. Which connectors are on. Which tools need approval. Which folders and logins the worker can reach.

The envelope decides. The brief narrows. Permissions enforce. And permissions set the blast radius: everything the worker could affect if it went wrong.

Three rules for settings. Grant what the task needs. Make can no wider than may. Know whose name it acts in.

One line to keep: a rule in a brief is something the worker will usually follow; a permission that is switched off is a limit it cannot cross.

[FOUR: THE FIX GOES IN THE LAYER THAT CHANGED]

When an output is wrong, most people's first instinct is a better prompt. That is the fourth trap. The book gives five causes, cheapest to check first.

The brief. The written instructions never included what the work needed. Wrong from the first output.

The inputs. A source is wrong, renamed or out of date. It used to work.

Tools and permissions. A connector failed, or access is too wide or too narrow. Look for the first error in the step list.

Capacity. Too much context, a usage limit, the wrong feature or model. Gets worse over time, or stops at a limit.

Task fit. The task asks for something the tool cannot do. Never right, however you ask. Check this last.

Five causes. Brief, inputs, tools and permissions, capacity, task fit. The three levers to pull are the brief, the inputs, the permissions. Most fixes pull one.

One more line. When a setup that used to work starts to drift, find the layer that changed: the instructions, the knowledge, a skill, or memory. A retired price list is stale knowledge. Another client's words are memory from other work. A stronger model fixes none of these.

And the fixed setup has to be proven. The brief gets a line that must be present. The input is pointed at by link and checked for its date. The permission is narrowed on the login. Then you run a test and check it worked.

[FIVE: ACCOUNTABILITY AND THE HUMAN GATE]

Fifth. Accountability does not move to a tool. An AI Worker can prepare the work. It cannot sign.

When must a person sign? When an output commits the company to money above the limit. When it changes an official record, such as a vendor's bank details. When it goes to auditors, regulators, tax authorities or courts. When it states balances, amounts owed or a position in a dispute to someone outside the company. When it decides something about a person: hiring, pay, discipline.

And what is a real gate? "A human will review it" is an intention, not a control. A defined gate names who reviews, what they check, and when they check, before the output becomes hard to undo. If you cannot write the gate that way, the workflow is not ready.

While we are here: three answers for any proposed use. Appropriate. Appropriate with review, which the exam guide calls appropriate with safeguards. Inappropriate. Classify the activity you delegate, not the whole subject. Drafting a recommendation to end a supplier contract can be appropriate with review. Making the decision itself is not.

Five screens help. Fit, reversibility, consequence of error, human judgment, accountability. Do not score them and add them up. Ask which one decides the case, and name it.

And data. Green, yellow, red. If unsure, use the higher tier until the policy owner says otherwise. Ask whether the task needs the identifier or only the pattern. Remove the rest, free text included, before the upload, not after. And choose the approved route. An incognito chat or a private project still shares the data first.

[WHAT THE 2.0 BOOK ADDS: THE BASIC CONCEPTS HALF]

The first half of the book has its own vocabulary, and the Basic Concepts exam asks about it. Six ideas.

The borrowed desk. When Claude or ChatGPT runs a job in the cloud, it works on a borrowed desk: a computer the company lends the session. Anything left on it is gone when the work ends. Stay away long enough and the desk is cleared. Your conversation, your files saved to Drive, your memory and your connected apps survive, because they belong to your account. The rule: keep important things somewhere that lasts.

The harness. Behind the chat there is a small team. The backend saves your message. The harness, the organizer, makes the calls, keeps notes and does the tasks. The model, the consultant, thinks and then forgets; the harness calls it again at every step. When you press send, the loop runs: think, act on the desk, report back, repeat until done.

The locked office. The desk sits in a locked office at the AI company. It reaches only approved websites, and your keys for connected apps stay at reception. That limits where the worker can work and the damage it can do. It does not limit what it is allowed to do. That is the second signature.

The second signature. Permissions and approvals decide which actions need a person's yes. Important actions, paying, sending, deleting, should always need one. And the yes is checked by the system that performs the action, not only by the AI. A web page or an email can hide instructions, the book calls that prompt injection, so the lock and the signature work together.

The project coordinator. A Claude project is one conversation that starts threads, one per job. The coordinator hands out jobs and reads each thread's report. Each thread gets its own borrowed desk. The project instructions and memory are the shared binder; the library is the shared shelf.

Scheduled tasks. A saved instruction that runs by itself. A cloud task runs with your laptop closed. A desktop task runs on your computer, with the app open and the computer awake. Each run usually starts a fresh session. So write the task that a stranger could follow, and save what matters somewhere that lasts.

Six ideas, all from Behind the Screen and the architecture pages. If a question mentions the borrowed desk, the organizer, the sandbox, the second signature, the coordinator, or a cloud task, it is testing this half.

[THE STRUCTURES, QUICKLY]

A few structures to carry into the room.

The four rungs of autonomy. Observe, recommend, draft, execute. Each rung includes the ones below. Execute with approval is still execute. The line that matters most is between draft and execute: at draft a person sends, at execute the worker does.

The six layers. Channels, runtime, memory, KSoR, SSoR, DSoR, with the human principal above. KSoR knows, the approved record wins. Memory remembers, and never wins. SSoR tracks where the work stands. DSoR acts, reading the company's systems.

Five places an answer can come from: context, memory, the case file, the official record, current state. One fact, one authority. The worker works only from its context; the others reach it only by being put in there.

Ten, eighty, ten. The human defines the first ten percent: intent, scope, authority, review contract. The worker runs the middle eighty. The human verifies the final ten: evidence review, correction, approval.

Two kinds of worker. A delegated worker finishes a briefed task and stops. A standing worker holds an ongoing role, has a lasting identity, and is started by triggers. A schedule is a trigger, not a kind of worker.

Scheduled tasks. A cloud task runs with your laptop closed. A desktop task needs the computer awake and the app open. Each run usually starts fresh, so write the task a stranger could follow, and save the inputs and outputs somewhere that lasts.

Three gates before any recurring job. Does an ordinary tool already do it? Once, or every week: frequency, consistency, payoff? What does finished look like, with one check you can do in under a minute?

[THREE QUESTIONS WHEN STUCK]

When you are stuck on an item, ask three questions.

First. What is the cost of this step being wrong, and is it reversible?

Second. Who is accountable for the outcome? Never the model.

Third. Where is the gate, the point where a person must stop and check?

And then two more that finish the job. Which layer is failing: the brief, the instructions, the knowledge source, a skill, or memory? Fix that layer. And fix it in configuration, not in another round of chat.

[CLOSE]

Five things. Plausible is not good. The review contract comes before the work. Permissions, not words. Fix the layer that changed. A person stays accountable.

When two answers both sound defensible, pick the one that keeps accountability with a human and sizes the action to the problem. On the day: a minute and forty-three seconds each, answer every question, and do not leave one blank.

You have the whole book in front of you. Short sentences. Read the rule, then ask what it would make you do. Good luck.


---

# SLIDE DECK OUTLINE, TEN SLIDES
Each slide: title, three to five on-slide lines, and the one line to say. Built for a 10-minute revision talk.

1. PCAO-F in one line
- 70 work-scenario questions, 120 minutes
- Judgment: "what do you do next"
- Basic Concepts first: 35 questions, 60 minutes
Say: the exam tests what you would do, not what you remember.

2. The six domains and where the marks are
- 1 Task Definition and Prompting 15
- 2 Output Evaluation and Quality Control 20
- 3 Capability, Model, and Context Selection 15
- 4 Workflow Design and Integration 18
- 5 Configuration and Knowledge Management 15
- 6 Responsible Use, Data Protection, and Governance 17
Say: domains 2, 4 and 6 are 55 percent; every revision hour goes there first.

3. Domain 2 deep: plausible is not good
- Fluency, structure, confident totals, citations = shape, not evidence
- Four checks: recompute, trace, match IDs once, compare across files
- Asking the worker to confirm its own work is not a check
Say: "does this feel right" is the weakest check you have.

4. Domain 2 deep: the Review Contract
- Written first, as its own document (anchoring)
- What must be checked; what evidence comes back; what counts as success; what stops the worker
- Evidence = reasons, sources, approvals, the task record
Say: if you cannot say what success looks like, the brief is not ready.

5. Domain 4 deep: workflow design
- Three gates: ordinary tool? once or weekly? what does finished look like?
- Assign each step: worker, person, or worker with a person's review
- Simplest approach: fixed path, then agent; schedule is a trigger
- Five causes, cheapest first: brief, inputs, tools and permissions, capacity, task fit
Say: the fix goes in the layer that changed, not in another round of chat.

6. Domain 6 deep: governance
- Three answers: appropriate, appropriate with review, inappropriate
- Five screens; name the deciding factor
- Who signs; a gate names who, what, when
- Data: green, yellow, red; de-identify before upload
Say: accountability does not move to a tool.

7. The structures you must name
- Envelope > brief autonomy > permissions
- Rungs: observe, recommend, draft, execute
- Six layers: channels, runtime, memory, KSoR, SSoR, DSoR
- 10-80-10: define, execute, verify
Say: permissions set the blast radius; a rule in a brief is only a rule.

8. The twelve traps
- Confident but unverified; fluent as evidence; fix by prompting; blame the model
- Skip the gate; AI accountability; verify later; raw data first
- Over-automate; under-specify; memory as authority; bigger model for a workflow fault
Say: wrong answers are the same mistakes, reused.

9. The exam-word dictionary
- Prompt = Brief
- Scoped memory = a project's memory kept to that one body of work
- Appropriate with safeguards = appropriate with review
- Anonymization = de-identified, pseudonymized or redacted data
- Least privilege = grant what the task needs
Say: on the exam, think in the exam's words.

10. The answer method and the last hour
- Cost and reversibility
- Who is accountable (never the model)
- Where is the gate
- Which layer is failing: brief, instructions, knowledge, skill, memory
- Fix it in configuration
Say: one minute forty-three seconds an item; answer everything; pick the option that keeps a human accountable.


---

# THE FIVE PATTERNS BEHIND THE RIGHT ANSWERS
From Appendix C, Preparing for PCAO-F and CCAO-F (agentfactory2.panaversity.org/appendices/exams/associate-foundations/overview). Each pattern, the sample question it answers, the decision rule, and the page that teaches it.

## 1. Verify independently
Sample from Anthropic's guide: a client brief Claude drafted from two research files the manager has not opened.
Rule: check each figure and the quote against the files or another trusted source, and flag what you cannot confirm. Asking Claude to confirm its own work is not a check.
Pages: 6.2 good-and-plausible (the four checks); Lab 6, Task 5 "do the sections hold up".

## 2. Find the layer that changed, and fix that
Sample: a proposals project that drifted although its instructions and skill did not change.
Rule: a retired price list points to stale knowledge (KSoR); another client's words point to memory. Fix that layer through its owner, not in chat.
Pages: 11.2 where-a-failure-lives (five causes); 8.1 five-places (one fact, one authority).

## 3. Protect data before it is shared
Sample: a staff file with names, addresses and comments, where policy allows AI analysis only on de-identified data.
Rule: remove or code everything that identifies a person, free text included, before the upload, and set memory to match. An incognito chat, a project only HR can open, or a request to Claude to clean the file after upload all share it first.
Pages: 10.2 can-this-data-go-in (green/yellow/red tiers, identifiers vs pattern); Lab 10, Task 3.

## 4. Size the action to the problem
Sample: the first and second samples.
Rule: deleting every figure throws away what was right; a stronger model fixes none of the real causes. Pick the smallest step that removes the cause: rewrite the brief, open the named source, fix a permission, fix the right layer.
Pages: 6.2; 11.2; 11.3 three-levers (the brief, the inputs, the permissions are three levers; most fixes pull one).

## 5. A person stays accountable
Sample: the first sample; Claude drafts and the manager checks the brief before it goes to the client.
Rule: a person signs with their own identity; a defined gate names who, what, when; accountability does not move to a tool.
Pages: 10.4 when-a-human-must-sign; 6.1 agree-the-checks.

## HOW THE QUESTIONS THINK, FROM APPENDIX C
- One choice is the careful step, sized to the problem. The others skip a check, trust the wrong thing, or go too far.
- The five patterns above sit behind the right answers.
- Read the number of answers a question asks for ("Choose two" exists).
- One of the five screens usually decides; the answer to a governance item is usually the middle one when a named human review, a control or a route is named.


---

# FLASHCARDS, PCAO-F (38 cards)
Read front, answer aloud, then check the back line. Source page in brackets.

1. Q: What is the exam? A: 70 work-scenario questions in 120 minutes; Basic Concepts exam first: 35 in 60 minutes. [Appendix C]
2. Q: The six domains and weights? A: 1 Task Definition and Prompting 15; 2 Output Evaluation and Quality Control 20; 3 Capability, Model, and Context Selection 15; 4 Workflow Design and Integration 18; 5 Configuration and Knowledge Management 15; 6 Responsible Use, Data Protection, and Governance 17. [Appendix C]
3. Q: The four parts of a brief? A: Outcome, Context, Format, Constraints. [5.1]
4. Q: When do you write the Review Contract? A: Before you delegate, as its own document. [6.1]
5. Q: The four questions of the Review Contract? A: What must be checked; what evidence comes back; what counts as success; what stops the worker. [6.1]
6. Q: The four checks on an output? A: Recompute the number someone acts on; trace every claim to its source; match every source ID exactly once; compare facts across files. [6.2]
7. Q: Is asking the AI to confirm its own work a check? A: No. Independent verification or another trusted source is. [Appendix C]
8. Q: Plausible output, one line? A: Fluent, organised, confident, cited: the shape of an answer, not the evidence. [6.2]
9. Q: The five places an answer can come from? A: Context, memory, the case file (SSoR), the official record (KSoR), current systems (DSoR). [8.1]
10. Q: Which place wins when memory disagrees with the rest? A: Memory loses; one fact, one authority, and memory is never it. [8.1, 4.3]
11. Q: The three limits, outer to inner? A: Authority Envelope (owner, in the Role Contract) > autonomy in the brief (narrows only) > permissions (enforce; set blast radius). [7.1, 7.2]
12. Q: The four rungs? A: Observe, recommend, draft, execute. Execute with approval is still execute. [7.1]
13. Q: Where is the line that matters most? A: Between draft and execute: at draft a person sends; at execute the worker does. [7.1]
14. Q: Blast radius, one line? A: Everything the worker could affect if it went wrong; permissions set it, not the envelope. [7.2]
15. Q: The three rules for permission settings? A: Grant what the task needs; make "can" no wider than "may"; know whose name it acts in. [7.2]
16. Q: The six layers? A: Channels, runtime, memory, KSoR, SSoR, DSoR; human principal above. [4.1]
17. Q: What does each KSoR / SSoR / DSoR do? A: KSoR knows (approved record); SSoR tracks where the work stands (case file); DSoR acts (reads company systems, checks before any action). [4.2-4.5]
18. Q: The 10-80-10 rhythm? A: Human defines the first 10 (intent, scope, authority, review contract); worker executes the middle 80; human verifies the final 10. [3.1]
19. Q: Role Contract, one line? A: The portable business definition of a worker: sixteen elements plus kind (Delegated or Standing) and a change log, on one page. [2.6]
20. Q: Delegated vs Standing worker? A: Delegated completes a briefed task then stops; Standing holds an ongoing role with lasting identity and triggers. A schedule is a trigger, not a kind. [2.3, 9.3]
21. Q: The three gates before recurring work? A: Does an ordinary tool already do it? Once, or every week (frequency, consistency, payoff)? What does finished look like with a one-minute check? [9.1]
22. Q: Simplest approach first? A: A fixed path (scheduled job, fixed brief); an agent only when the path must be decided; more only if needed. [9.1]
23. Q: The five causes of a failure, cheapest first? A: The brief, the inputs, tools and permissions, capacity, task fit. [11.2]
24. Q: The three levers to fix a failure? A: The brief, the inputs, the permissions; most fixes pull one. [11.3]
25. Q: Cloud task vs desktop task? A: Cloud task runs with your laptop closed; desktop task needs your computer awake and the app open. Each run starts fresh. [Work that runs while you sleep]
26. Q: A defined gate names what three things? A: Who reviews, what they check, when they check (before the output becomes hard to undo). [10.4]
27. Q: The three answers for a proposed use? A: Appropriate, appropriate with review (exam word: appropriate with safeguards), inappropriate. [10.1]
28. Q: The five screens? A: Fit, reversibility, consequence of error, human judgment, accountability; name the one that decides, do not add them up. [10.1]
29. Q: The three data tiers? A: Green (public or approved), yellow (check first or add a control), red (only by an approved route). Unsure means the higher tier. [10.2]
30. Q: Five outputs a person must sign? A: Commits money over the limit; changes an official record; goes to auditors, regulators, tax or courts; states balances or a dispute position externally; decides something about a person. [10.4]
31. Q: Why cannot the AI sign? A: Accountability does not move to a tool. [10.4]
32. Q: What may a standing worker's initiative do? A: Observe and recommend freely to named people and channels; draft or execute only inside the envelope. [9.3]
33. Q: The four parts of the Answer Method, first three? A: Cost and reversibility; who is accountable (never the model); where is the gate. [Prompt + Appendix C]
34. Q: Exam word "prompt" in book words? A: Brief. [Appendix C]
35. Q: Exam word "appropriate with safeguards"? A: Appropriate with review. [Appendix C]
36. Q: Exam word "under-specification"? A: The brief never included what the work needed. [Appendix C]
37. Q: Exam word "least privilege"? A: Grant what the task needs. [Appendix C]
38. Q: The five patterns behind the right answers? A: Verify independently; find the layer that changed and fix it; protect data before sharing; size the action to the problem; a person stays accountable. [Appendix C]


---

# MIND MAP, PCAO-F ON ONE SCREEN
Root: PCAO-F, 70 questions, 120 minutes. Judgment, not recall.

- The exam
  - Exam 1 Basic Concepts: 35 questions, 60 minutes, over Claude and ChatGPT 2.0, Five Horizons, Preface, Part 0
  - Exam 2 Full Certification: 70 questions, 120 minutes, adds Part I and Part II
- Domain 1 Task Definition and Prompting, 15 percent
  - Four-part brief: outcome, context, format, constraints
  - Change the part that failed
  - Decompose into stages with a check between
  - Autonomy can narrow the envelope, never widen it
- Domain 2 Output Evaluation and Quality Control, 20 percent
  - Review Contract written before delegating (four questions)
  - Plausible is not good
  - Four checks: recompute, trace, match IDs once, compare across files
  - Self-confirmation is not a check
  - Review depth by stakes and whether it leaves the company
- Domain 3 Capability, Model, and Context Selection, 15 percent
  - Five places: context, memory, SSoR, KSoR, DSoR
  - One fact, one authority; memory never
  - Tier over version name; thinking mode for hard multi-step work
  - Restart, summarize, save to a project, or rely on memory
- Domain 4 Workflow Design and Integration, 18 percent
  - Three gates: ordinary tool? once or weekly? what does finished look like?
  - Worker / person / worker with review, by cost, reversibility, accountability
  - Simplest approach: fixed path first, then agent
  - Cloud task vs desktop task; fresh run each time
  - Five causes cheapest first: brief, inputs, tools and permissions, capacity, task fit
- Domain 5 Configuration and Knowledge Management, 15 percent
  - Instructions, knowledge, skill, memory kept apart
  - Upload vs connector; least privilege on the connector login
  - KSoR: one approved record, named owner and approver
  - Drift: find the layer that changed
- Domain 6 Responsible Use, Data Protection, and Governance, 17 percent
  - Three answers: appropriate, appropriate with review, inappropriate
  - Five screens: fit, reversibility, consequence, human judgment, accountability
  - Data: green, yellow, red; de-identify before upload, free text included
  - Who signs, what a real gate names (who, what, when)
  - Initiative rungs for a standing worker
- Structures
  - Envelope > brief autonomy > permissions
  - Rungs: observe, recommend, draft, execute (with approval is still execute)
  - Six layers: channels, runtime, memory, KSoR, SSoR, DSoR
  - 10-80-10: define, execute, verify
  - Role Contract; Delegated vs Standing worker
- Answer method
  - Cost and reversibility, accountability, gate, failing layer, fix in configuration


---

# WHAT THE CLAUDE AND CHATGPT 2.0 BOOK ADDS THAT THE V1 CRASH COURSES DO NOT
One paragraph each, with the v2 page that teaches it.

**The borrowed desk.** Cloud work runs on a borrowed desk: a computer the AI company lends the session. Anything left on it is gone when the work ends. In Claude Code cloud sessions a short break only puts the desk to sleep with your files still on it; stay away longer and Anthropic takes the desk back and you get a fresh one. Memory and connected apps stay, because they belong to your account, not the desk. The rule: keep important things somewhere that lasts. Page: Why the borrowed desk gets cleared (/claude-and-chatgpt-2/behind-the-screen/why-the-borrowed-desk-gets-cleared).

**The harness (the organizer).** Behind the chat, a small team works. The backend saves your message; the harness (the organizer) makes the calls, keeps notes and does the tasks; the model (the consultant) thinks, then forgets, and is called again at every step. Steps: you type; the app saves it; the harness calls the model with the conversation so far; the harness runs the task on the desk; the harness calls the model again with the earlier steps and the new result; repeat until done. Page: What happens when you send a message (/claude-and-chatgpt-2/behind-the-screen/what-happens-when-you-send-a-message).

**The sandbox that gets cleared.** The borrowed desk sits in a locked office at the AI company. It usually reaches only approved websites, and your keys for connected apps stay at reception, not on the desk. Two protections work together: a locked office limits where the worker can work and the damage it can do; a second signature (permissions and approvals, checked by the system that performs the action, not only by the AI) decides what it may do. Important actions like paying, sending or deleting should always need a person's yes. Pages: Why the borrowed desk gets cleared; Staying safe: a locked office and a second signature.

**The coordinator and threads in a project.** A Claude project is one conversation that starts threads, one per job. The coordinator (the project conversation) hands out jobs and reads each thread's report, not every step. Each thread gets its own borrowed desk and its own harness. The shared binder is the project instructions and project memory; the shared shelf is the Library of added and produced files. Page: Projects: one coordinator, many desks (/claude-and-chatgpt-2/behind-the-screen/projects-one-team-lead-many-desks).

**Scheduled tasks in the cloud.** A scheduled task is a saved instruction that runs by itself. Two kinds: a cloud task runs on a borrowed desk in the cloud with your laptop closed; a desktop task runs on your computer and needs the computer awake and the app open. Each run usually starts a brand-new session: it remembers neither the chat that created it nor the last run, so write a task a stranger could follow and save inputs and outputs somewhere that lasts. Page: Work that runs while you sleep (/claude-and-chatgpt-2/behind-the-screen/work-that-runs-while-you-sleep); architecture detail at /claude-and-chatgpt-2/architecture/scheduled-tasks.

**The second signature.** Approval is a person saying yes before an important action happens, like a second signature on a large payment. The locked office limits where the AI Worker can work, not what it is allowed to do; that is permissions and approvals. The yes should be checked by the system that performs the action, not only by the AI. In Brightline's case the payment system blocks the worker, and the worker cannot pay at all. Page: Staying safe: a locked office and a second signature.

**The 10-80-10 operating rhythm.** Humans define intent; AI Workers execute; humans verify outcomes. The human defines the first 10 percent (intent, scope, authority, review contract: checks, evidence, stop conditions); the worker plans and executes the middle 80; the human verifies the final 10 (evidence review, correction, approval). The pattern is Dan Martell's rule for delegating to people, applied to AI Workers. What AI adds: the worker brings back evidence you can check, flags what is unusual, and waits for a person before any risky action. The three failures are covered at 3.6. Page: One rhythm in three parts (/ai-worker-paradigm/the-10-80-10-operating-rhythm/one-rhythm).

**The six layers, KSoR, memory, SSoR, DSoR.** Every AI Worker is drawn the same way: channels, runtime, memory, KSoR, SSoR, DSoR, with a human principal above and the company's own systems (the till, the register, the supplier list) staying the authority on their numbers. KSoR knows (the approved record, with a named owner and approver); memory remembers (what the product writes from your chats); SSoR tracks where the work stands (one case file per matter); DSoR acts (the layer between the worker and the company's real systems, with its six checks before any action). Memory is helpful; the record wins. The six verbs: one layer each. Page: Six layers, six verbs (/ai-worker-paradigm/the-architecture-in-one-picture/five-layers); chapters 4.2 KSoR knows, 4.3 Memory remembers, 4.4 SSoR tracks where the work stands, 4.5 DSoR acts, 4.6 Rented above, owned below.
