---
title: "Everyone Is a Product Manager Now"
description: "Claude put building in everyone's hands. Ideas now arrive as working prototypes from every corner of the company. What that changes for product teams, what a prototype cannot carry, and a simple approach to make it work."
date: 2026-12-06
tags: ["product", "AI"]
cover: "./01-cover.webp"
---

Something changed this year.

Claude, Claude Code and artifacts stopped being tools for engineers. They went company-wide. Today, anyone with an idea can turn it into a working prototype in an afternoon. Sales, operations, support, finance, marketing. No ticket, no spec, no waiting for a sprint.

Which means everyone is, in a way, a product manager now.

I think this is mostly great news. But it also changes what product teams receive, and what they have to do with it. This post is about that shift, and a simple approach to make it work for everyone.

## It is happening everywhere

This is not one company's story. It is the default direction of 2026.

- [Intercom](https://ideas.fin.ai/p/we-gave-claude-code-to-everyone-at) gave Claude Code to over 1,000 non-engineers.
- [Uber](https://www.uber.com/en-US/blog/ai-prototyping/) opened AI prototyping to operations and platform teams.
- [JPMorgan Chase](https://claude.com/resources/articles/jpmorganchase-expands-claude-code) and [Amazon](https://www.thedailystar.net/news/tech-startup/news/amazon-rolls-out-claude-code-and-codex-its-employees-report-4169101) are expanding it across their workforce.

AI tools did not turn everyone into engineers. They turned everyone into the person deciding what should exist. That is the product manager's job description.

## Why this is a good thing

Let's start here, because it matters.

- **The people closest to the problem can now show, not tell.** The person who handles a messy process every day knows things no product manager will learn from a dashboard.
- **Ideas get concrete faster.** A clickable prototype beats a long message thread. You can react to it in minutes.
- **Good ideas come from everywhere.** Some of the best ideas I have seen this year came from outside the product team.
- **Discovery gets cheaper.** A prototype is a great way to start a conversation with a customer.

None of this should be slowed down. The question is what happens after the prototype is built.

## What a prototype cannot carry

Building was never the hardest part of product management. The hard part was always the thinking around the building. Jeff Gothelf puts it simply in [When AI makes shipping cheap, learning gets expensive](https://jgothelf.substack.com/p/when-ai-makes-shipping-cheap-learning):

> AI removes the execution bottleneck. It does not remove the need for judgment.

A prototype shows the "what." By design, it leaves out most of the "why":

- **The problem.** Who has it, how often, and how much it hurts.
- **The evidence.** How many customers it affects, what it costs today, what should move if it ships.
- **The current flow.** How the product works now, which step this changes, what stays the same.
- **The people around it.** The teams and processes that will need to live with it every day.
- **The trade-offs.** What we will not build, and what we give up by building this.
- **The ownership.** Who maintains it, measures it and fixes it after launch.

This is nobody's fault. The tools make the building part effortless, and they say nothing about the rest. [The Prototype Trap](https://newsletter.uxuniversity.io/p/the-prototype-trap) describes the gap in one line:

> A prototype is evidence of what can be built. It is not automatically evidence of what should be built.

There is also a subtle effect. A written idea invites questions. A prototype looks finished, so it invites launch dates. PostHog's [Stop asking users what they want](https://newsletter.posthog.com/p/user-interviews) is about customers, but it applies inside companies too:

> If you ask users what they want, they will tell you what they think they want.

A prototype is the most convincing version of "what I think I want." That makes it a great starting point and a risky end point.

## The cost moves downstream

When building gets cheap, the cost does not disappear. It moves.

Faros AI's [2026 engineering report](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf), based on about 22,000 developers, found that under high AI adoption median review time is up 441% and incidents per pull request are up 243%. More things get built faster, and more of the work shows up later: in review, in decoding, in maintenance.

Jason Wingard in Forbes describes [how a quick internal app](https://www.forbes.com/sites/jasonwingard/2026/04/23/vibe-coding-will-break-your-company/) can travel from a forward to an exec meeting to customers within a week. His diagnosis is about systems, not people:

> The prototype became a product because the organization had no system for telling the difference.

Rian van der Merwe [sums it up](https://elezea.com/2026/08/how-ai-is-changing-product-management/): "Building got cheap. Deciding what to build got expensive."

## What changes for product managers

If everyone can build, the product manager's value is no longer in getting things built. It moves to three places.

**From author to editor.** Josh Elman at a16z, in [Product management is still all about telling stories](https://a16z.com/product-management-is-still-all-about-telling-stories/), says the question shifts from "does it fit in the schedule?" to "does it fit in the product?"

> Demos are almost free now. Working products are not.

**From gatekeeper to context-giver.** Bolt's Eric Simons, [at Mind the Product](https://www.mindtheproduct.com/the-pm-job-when-building-is-free-three-lessons-from-bolt-co-founder-eric-simons-at-mind-the-product-chicago/), argues that when anyone can build, the advantage is context, and "your context is all about the conversations that you have with your customers." Product managers hold a lot of that context. The job now is to share it, early and widely.

**From shipping to choosing.** Jiaona Zhang, in Reforge's [The Executive Builder](https://www.reforge.com/blog/the-executive-builder), is direct: "Eighty percent of your prototypes should die." Prototypes are for exploring options, not a queue of things to ship.

## A simple approach

Here is a generic approach any company can adapt. None of it is about taking tools away. It is about giving prototypes a clear path.

**1. Agree on what a prototype is for.** Marty Cagan's distinction, as [ZURB summarizes it](https://radar.zurb.com/article/ai-made-it-cheap-to-ship-the-wrong-thing-now-what), is building to learn versus building to earn. Most prototypes are for learning, and that is great. Shipping one is a different conversation with a different bar.

**2. Share the context before the build.** The best moment to think about the current flow is before the first screen exists. Give people the context they need: the current flows, the key numbers, the constraints, what customers have said. A shared Claude skill or project that already knows the product can ask the right questions before it writes any code.

**3. Pair every prototype with a short brief.** Uber's product managers [still write PRDs](https://www.uber.com/en-US/blog/ai-prototyping/): the prototype shows the "what," the document records the "why." It does not need to be long. Five questions are enough:

- **Problem:** Who has it, and how often?
- **Today:** How is it handled right now? Who does what?
- **Numbers:** How many customers, how much time or money, what should move?
- **Our flow:** Which step of the current product does this change? What stays the same?
- **Trade-off:** If we can only build 30% of this, which 30%?

**4. Give prototypes a path.** A prototype gets a review slot, not a sprint. From there it goes into discovery, into the roadmap, or into the archive. All three are good outcomes.

**5. Treat it as a signal, then go to customers.** A prototype from a colleague is a strong signal that a problem exists. It is a starting point for customer conversations, not a replacement for them.

**6. Make ownership clear.** Before anything ships, decide who owns it after launch. Wingard's fix is exactly this: be clear who owns a prototype, and make it normal to say "not now" to a demo that looks good.

## Everyone is a product manager now

I do not want fewer prototypes. I want better paths for them.

When everyone can build, the product manager's job is not to protect the roadmap from new ideas. It is to help everyone do the product part well: bring the problem, the numbers and the context along with the prototype.

Everyone is a product manager now. The best thing product managers can do is help everyone be a good one.

Until the next one, keep iterating and stay curious.
