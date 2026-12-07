---
layout: post
published: true
title: "4 hours to prep for a big presentation: how I used Omnigent"
subtitle: One goal, three sessions, and agents doing the building
meta-description: "How I prepped for a big presentation in 4 hours with Omnigent: one goal, forked sessions, a work tally, and Claude Code builders reviewed by a second model."
tags: [ai, agents, omnigent]
---

When I use AI in my day-to-day work, I'm usually working on several things at once. I kick off multiple AI runs, then keep jumping between them. The AI is fast. The context switching is what slows me down.

Last week I had an important presentation and about 4 hours to prep. Because the meeting was high priority, I tried a different approach. Instead of juggling multiple tasks like I usually do, I turned off every other AI run and worked only on this one. Turns out the time crunch, and sticking to just one task, taught me a lot of tricks for using AI efficiently.

The other important point: I relied fully on Omnigent for those 4 hours, and this post should show how powerful Omnigent is. *Omnigent is an open-source (Apache 2.0) framework for running AI coding agents. It lets you run agents like Claude Code, Codex and Pi side by side, fork sessions, and watch all of them from one UI.* You can find it at [omnigent.ai](https://omnigent.ai/).

For this post I've swapped the real subject for a simulated pharma case. "Meridian Biopharma" is a fictional company, and the names and data in the screenshots are made up. Its drug safety team had two problems. Adverse-event reports were piling up faster than reviewers could triage them, and duplicate reports of the same case were inflating the counts, so nobody trusted the weekly safety numbers. I needed a diagnosis, a few working prototypes and a plan they could act on.

Here's how the 4 hours looked:

![One goal, three sessions, agents doing the building](/img/omnigent-4-hours/1_process_diagram.png)

**One session to read everything.** I started with a single session and gave it the context (emails, Slack messages and so on) and the logs. No building yet, just understanding the problem.

**Fork once it knows enough.** Once that session had a good grasp of the problem, I forked it. The fork keeps the full conversation, so I didn't have to explain anything again.

![Fork from any message](/img/omnigent-4-hours/1_fork_button.png)

![The fork shows up as its own session](/img/omnigent-4-hours/2_forked_work_tally.png)

I used the fork to build a work tally. Its only job was to track what needed to be built and what was done. I also had it write me a technical study guide so I could handle the hard questions in the room.

![The work tally (a few of the 24 items shown): what's done, what's partial, what's left](/img/omnigent-4-hours/2_work_tally.png)

**Build in parallel.** Back in the original session, I started building: a report parser, a duplicate-report check, a weekly safety-signal summary, and a small triage app. Omnigent's orchestrator (Polly) handed these out to Claude Code agents running in parallel, and had Pi, a different model, review each change before it counted as done. I could see all of it in one panel.

![Claude Code builders and Pi reviewers, all in one view](/img/omnigent-4-hours/3_agents_panel.png)

**GitHub as the source of truth.** Every build task ended in a pull request on a private GitHub repo, and that list of PRs became the system of record for all three sessions. The work tally session checked the PRs to decide what was actually done, and the deck session read them to know what had been built before anything went on a slide. If it wasn't in a closed PR, it didn't count.

![The build session's closed PRs: one record every session could check](/img/omnigent-4-hours/4_closed_prs.png)

**A separate session for the deck.** Finally I opened a third session just for the presentation. By then I wasn't writing slides, I was editing them, mostly with one-line asks like "really reduce the text on slide 3".

The presentation itself went fine. What stuck with me:

- The 4 hours spent building the presentation, and what they taught me about using time and resources well with a powerful AI meta-harness like Omnigent.

If you work with AI agents every day, give Omnigent a try. It's open source: [omnigent.ai](https://omnigent.ai/). Start with one goal and fork a session when it gets crowded. Happy to answer any questions if you're trying out Omnigent.
