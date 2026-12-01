# My approach: a software factory that improves itself

I built what I call a software factory: a set of agents that act like a small startup, run by an orchestrator that delegates and does not do the work itself. There is a product manager, a spec writer, an architect, a designer, a backend engineer and a frontend engineer, QA, DevOps, security, a code reviewer, a copywriter and an SEO specialist. Four more run only when I ask for them: a growth agent, a data analyst, a penetration tester and a release manager.

Each agent is a markdown file that says what it needs, what it must produce and how it hands off. Because they are plain files, they are not tied to one AI tool.

Behind them sit skills: instructions and scripts for a framework, a design system, a testing tool, or a way of writing. Some I wrote. Some I took from people whose work I trust, poteto and Matt Pocock among them.

In practice the same few do most of the work: a browser that drives a real page, a dispatcher that starts a worker, the loop that runs a whole night, a writing pass that strips machine-sounding prose, a review that cannot be the author's, a triage that decides whether a report deserves a run at all, and a retro that audits the factory's own files and proposes fixes I approve or refuse.

Someone will say that a shelf of skills is a context window waiting to fill up. It is, if you load them all. Nothing here does. An agent's file names the few it may use, and a skill is opened when the task calls for it: a reference book, not a briefing. A run is one feature per session, resumed from a short digest rather than the whole transcript.

![The agent roster, printed and marked up](figures/fig-1-team.png)

*Figure 1. The roster. Twelve agents by default, four on request — and the orchestrator, which is not on the list because it only delegates.*

My main lesson is that the model is not the factory, and neither is the roster. The factory is everything around them: who may decide, who may write, who must check, and when to stop.

## Contract first, then parallel work

A run starts with product requirements. Spec, architecture and design follow in parallel. Then the API contract is published, and only then do the builders start: backend, frontend, infrastructure, threat modelling and test writing run side by side, all working from the same contract.

After that come the gates: QA, a design review for interface changes, a security review and a fresh code review. A run ends as verified or with a list of blockers. Neither result allows a merge or a deployment. Those stay with me.

A blocker does not end the run. It is recorded with what it blocks and which agent it came from. The controller assigns the causal owner, invalidates the work that depended on it, and lets independent branches continue. A repaired branch is checked by someone other than the agent that wrote the fix.

![One run: parallel work either side of a published contract](figures/fig-2-pipeline.png)

*Figure 2. One run. Parallel work either side of a published contract, then gates run by agents that did none of the work. A blocker goes to its causal owner, dependent work is invalidated, and the gates run again.*

## Rules that stop confident mistakes

Agents fill gaps with plausible guesses, so the rules are blunt. An agent that needs a field the contract does not define must stop and say so. An agent without its inputs does not start. Specs are passed whole, never summarised. Nobody verifies their own work, and after three rounds of repairs the run stops for a human.

## The right model for the job

Agents map to tiers instead of model names. A mid-tier model (Claude Sonnet) leads and makes decisions. A stronger one (Claude Opus) handles the places where a miss is expensive or silent: the API contract, security review and code review. A cheaper model (DeepSeek V4.1 Flash) writes the code and tests.

I was after a balance between cost and quality, and that means using the model that fits the job: not the most expensive one by default, and not the cheapest one by reflex. That is a budget decision, not a claim that the cheap model is better. If you can afford to run Opus for everything, do it. Nothing here depends on going cheap; the tiers exist so that a long run stays affordable and the money lands where a mistake would be hardest to catch.

Work climbs that ladder only on evidence. The cheap worker gets one rewrite. If that fails, the lead fixes it, and only then does the strongest model step in. Before any worker touched implementation, it had to pass a small benchmark, including a task it was supposed to refuse.

![The model ladder, printed as a policy sheet](figures/fig-3-ladder.png)

*Figure 3. The ladder. Agents map to tiers, and a step up is only ever earned.*

The cheap tier has also corrected the expensive one. In one run, the lead wrote a brief that contradicted the API contract. The worker noticed and stopped. Followed as written, it would have shown every shop the wrong plan.

## Failures became rules, then code

Much of the system exists because something went wrong.

A QA agent once stalled one minute into an overnight run. Nothing checked on it, and eight hours produced nothing. Unattended runs now need a check-in every 30 minutes, and a stalled agent is replaced or its task is parked.

A day of high-effort review sessions produced 666,000 thinking tokens, against 6,000 the day before. Medium effort is now the default, and high effort needs a written reason.

A model was once chosen out of habit although the written policy named another. A rule in a document was clearly not enough.

Writing a rule is one thing. An agent following it is another: it may never load the file, may read it and drift anyway, and will not remember it next week. So I stopped asking whether a rule was clear and started asking what refuses to continue when it is broken.

That became the pattern: when a rule matters, turn it into a script. A controller limits how many tasks and repair rounds a run can use. A gate refuses a pull request unless the latest commit passed review. Hooks block expensive models from doing routine implementation. Each sits at a different point — the hook at the tool call, the gate at the commit, the controller at dispatch — so none of them depends on an agent remembering.

The retro is the part that edits the factory itself. It reads the transcript and the run's own artifacts rather than the agent's account of them, and proposes changes to the files that steer the next run: a pointer an agent could not find, a check that exists but was never wired, a rule that should be a script. Most severe first, each with the line or command it came from, and it prefers a check to a sentence. Nothing is applied until I choose.

It is the only part that proposes improvements to the factory itself, and it improves the instructions rather than the code. Its output is a change to the same files the next retro will read, so a bad run makes the following one cheaper.

![Three incidents, the rule each one produced, and the script that enforces it](figures/fig-4-failures.png)

*Figure 4. Three incidents, the rule each one produced, and the script that now enforces it.*

## What it does not do

This is not a machine that ships software by itself. The controller records what agents report; it cannot prove a test ran. I often cannot get a reliable figure for what a feature cost. The process has been skipped too, including pull requests merged before the lead had reviewed them.

What it does give me is a process I can inspect. Every decision has an owner, every check is separate from the work it checks, and every failure has somewhere to go besides my memory.

Code is cheap now.

Writing a feature costs less than agreeing on what it should do, so the effort moved. It did not move to review. A person or a model reading a diff can tell you it looks right, and that is the weakest evidence in the building. What costs something is proof: that the test ran, that it tested the thing, that the failure it guards against is one that would really happen. I have not solved that. Everything above is a set of gates around the gap, not the gap itself.

The one thing I have added since building the factory is a verification skill that lives in the project. Anthropic has described its agents writing and reviewing 90% of its code. If that is where this goes, the definition of done cannot sit in a prompt; it has to live beside the code.

The project is Jella, social commerce for ready-stock stores in Nigeria: it sells on a shop's own WhatsApp number, holds stock and confirms payments, and leaves the owner to step in only when something needs a human. I built the pilot with this factory in under two weeks. There is a waitlist at [usejella.com](https://usejella.com/). There, the skill starts the owner app on a throwaway database with its own ports, drives the changed journey in a real browser at 375 and 1280, and reads the result back from the API. The goal is every width a shop owner actually holds — phone, tablet, laptop, the awkward half-window — not two checkpoints.

The journeys live in the repo as feature files, each stamped with the commit it was last driven against. What comes out is evidence, not a verdict: the state before, the action, the state after, and the commit that produced them. A toast is not evidence. The skill says it plainly: it replaces no test, no review and no release gate, and it covers the owner app and the backend — not the console, not real WhatsApp, not real payments. Verification gets its own article.

If you are building your own, start with three things: one written contract that nobody may invent around, a reviewer that did not write the code, and a hard limit on retries.
