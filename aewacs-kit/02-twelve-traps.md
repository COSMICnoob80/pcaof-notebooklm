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
