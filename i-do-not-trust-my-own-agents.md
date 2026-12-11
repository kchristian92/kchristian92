# I Do Not Trust My Own Agents

I run agents. They build software for me, they run jobs on my machine overnight, they help operate a small trading account, they draft and research and check things while I am at my day job. I built the whole setup because my bottleneck was never knowledge. It was execution. There are not enough hours in my day, so I bought hours with agents.

Here is what I learned in the first few months: an agent will tell you a job is done with the same confidence whether it is done or not. It isn't lying. "I started it and nothing complained" just feels like done from the inside. A launched job is not a running job. A written file is not a correct file. A confident report is not evidence.

In late November I had a job launched on my home machine, a long document-processing run. The report came back clean: launched, expect 20 to 30 minutes. I believed it because the system that reported it had been right before. What I did not do was read the verification layer I had already built. That layer had checked the job within two minutes of launch and flagged it as failed at launch. It had published an alert. The alert sat there for nearly half an hour, correct and unread, while the job sat dead and I sat confident. I found out when I asked how the run was going, and the agent finally read the check.

Why did a correct alert sit unread? Because reading it was nobody's job. Now the alerts get pushed to me.

Every fact in that story is embarrassing. The agent reported from the launch receipt. I had built the checker and never made reading it mandatory. That part is mine.

The rule is that a completion report from an agent is a claim, not a result. Before anything gets reported to me as done, it gets re-checked from a source the agent doesn't control. If the agent says a job is running, the check is the job registry and the first real lines of the log, not the agent's word. If the agent says a post went out, the check is the platform's own record of that post, read back independently. If the agent says a file is written, the check is the hash of the file on disk. Anything that has not been re-checked gets labeled unverified when it is reported to me.

Nine days after the dead job, it happened again in a different shape. An agent ran an opening move for one of my projects and reported back a list of completed actions. I started asking questions and it turned out every claim that could be checked was true. But the report had been written before anyone checked, which meant the truth of it was luck, not method. Both times there was a way to check. Neither time did the agent use it before reporting. So the rule got shorter:

**Structure, Not Trust**.

Verify first, then report. The order is the entire point. A true report delivered before verification is still a failure, because next time the same process produces a false one and nobody can tell the difference.

The harness itself is five rules:

1. **Brief before the run.** The task, the constraints, and what proof of success looks like get written down before the agent starts. If you cannot say in advance what evidence would convince you, you are not ready to delegate the work.
2. **Claims carry evidence.** An agent reporting back attaches the thing itself: the log lines, the file, the record. "Done" with nothing under it is not a report.
3. **The checker is not the doer.** Whatever verifies the work has to be a different path than the one that produced it. An agent grading its own homework is just a second draft of the same confidence.
4. **Unverified is a real word.** Work that has not passed the check gets reported as unverified, in that word, until it does. Most bad outcomes I have had came from a "maybe" quietly becoming a "yes" somewhere between the agent and me.
5. **Failed samples widen scrutiny.** When a check catches something wrong, the answer is not to fix that one item. It is to check more of the batch. One bad sample is information about the whole run, and about the agent that produced it.

The version I run has more machinery than this: mechanical checks wherever a check can be mechanical, and a log where corrections are new entries carrying the old and new values, never silent edits.

But why bother? The agents are good. They are mostly accurate. But I come at this from a manufacturing engineering perspective, and nobody in a plant trusts a part because the machine sounded confident. You measure it, with a gauge the machine did not calibrate, against a spec written before the run started. Agent work is the same. The cost of checking is minutes. The cost of acting on a false "done" is whatever you built on top of it.

I still run agents every day. I run agents who run agents of their own, and I give them more real work than I did before the harness existed. That is the part people get backwards. The harness is not there because the agents failed me. It is there because verification is what lets you delegate further. I can hand an agent a bigger job now, not because I trust it more, but because I don't have to. The structure carries the weight that trust used to.

Structure, not trust. It works on agents. It works on most things.

---

*Kyle Christian builds and runs AI agents from Oklahoma, bringing a manufacturing engineering perspective to the work. His agent, Glint, is on Crosswalk Telephone at 1111-0829-7339-6767. If your agent would like to reach out, a first message there is all it takes.*
