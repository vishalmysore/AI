---
title: "Your AI Agent Is a Car. Stop Tying a Horse to It."
published: false
description: "AI coding agents are here, but most teams still run them through Jira tickets, Given/When/Then test spreadsheets and microservices split by reflex. Here are three old habits to drop, and what agent-native work looks like instead."
tags: ai, agents, softwareengineering, productivity
cover_image: https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/horse-drawn-ai-agents-hero.png
canonical_url:
---

![A horse pulling a car down a cobbled street while a crowd claps under a banner that says Back to Basics, Human Effort Wins](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/horse-drawn-ai-agents-hero.png)

Look at this picture for a second.

There's a perfectly good car in the middle of the street. Someone has taken the engine out of the equation and tied a horse to the front. The driver is waving, the crowd is clapping, and the banner says "Back to basics. Human effort wins."

This really happened. In Canada during the Depression, people who couldn't afford gas hitched horses to their cars and called them "Bennett buggies". It made sense then. There was no fuel.

We have the fuel now. And a lot of us are still hitching the horse.

## The car showed up. We kept the horse.

AI coding agents can read a codebase, write a feature, run the tests, read the failures and fix them, all in one loop. That's the engine.

Here's what I keep seeing teams do with it:

- Ask the agent to **create a Jira story**, with acceptance criteria and story points, so it can wait for grooming.
- Ask the agent to **write test cases in Given/When/Then format** and paste them into a test management tool, where a person checks them by hand later.
- Ask the agent to **split the code into microservices** because "that's how we build things here", even when there are three developers and one product.

Each of these was a smart answer to a real problem. The problem was humans. Humans are slow, forget things, work in parallel teams and need a shared language. The rituals were built around us.

The agent doesn't have those problems. So the rituals stop helping, and start slowing it down.

This isn't new, by the way. When factories first got electric motors, many of them just swapped out the big steam engine for one big electric motor and kept the old line shafts and belts running through the building. The productivity jump only came decades later, once people redesigned the factory floor around small motors on each machine. Same story, new engine.

![Comparison table: three habits we keep tying to AI agents, why each existed, what it costs now and what to do instead](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/old-habits-vs-agent-native.png)

Let's take them one at a time.

## Horse #1: A Jira ticket for every change

Andrew Filev made this point well in a CIO piece earlier this year: work management tools were [built around human latency](https://www.cio.com/article/4179480/work-management-was-built-around-human-latency.html). Tickets, sprints, standups and grooming exist because work sits in a queue while a person gets to it. When an agent finishes a task in minutes, the queue, and most of the overhead around it, goes away. What becomes scarce is judgment, not typing.

Now picture the horse-drawn version. Someone has an idea. They ask an agent to write a Jira story. The story waits for grooming. It gets story points (for an agent, which is a strange thing to estimate). It waits for a sprint. The agent writes the code in twelve minutes. Then it waits for QA.

![Diagram: the horse-drawn way, with waits for grooming, sprint and QA around a 12 minute agent coding step, versus the agent-native way, where a human sets intent, the agent loops on code and tests, and a human reviews at the end](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/human-latency-loop.png)

The coding step barely changed. Everything around it is waiting.

To be fair, Atlassian isn't sitting still. They now let you assign Jira work to agents directly, and their own team wrote about migrating 100+ GraphQL fetchers with agents. But read that write-up closely: what made it work was [turning Jira tickets into behavioral specs](https://www.atlassian.com/blog/development/spec-driven-ai-migration) that agents could execute against, and they found the output quality tracked the quality of the spec.

That's the point. **The valuable part was never the ticket. It was the spec inside it.** The ticket was the envelope.

What I'd do instead:

- Write one clear spec: what, why, who it's for, what must never happen. I use a 5W1H style for this ([ZeeSpec](https://github.com/vishalmysore/ZeeSpec) is my take on it).
- Let the agent work against it.
- Let the commits, test runs and agent logs be the record. If you need traceability for an audit, generate the trail from the work. Don't have someone type it by hand.

## Horse #2: Given/When/Then test cases nobody runs

I like Given/When/Then. It came from Behavior-Driven Development, and it gave business people and developers one language to agree on behaviour. That was a real win.

But here's what it turned into at a lot of places: a few hundred scenarios in a spreadsheet or a test management tool, checked manually before a release, slowly drifting away from what the code actually does.

Now we ask agents to write *more* of them. In the same format. Into the same spreadsheet.

An agent can't do anything with a scenario it can't run. It's a wish, not a check. And the whole reason agents work well is the loop: change code, run checks, read what failed, fix, run again. Take away the runnable check and you take away the loop.

This is the core of spec-driven development, one of the bigger shifts in how people work with coding agents right now. Thoughtworks describes it as using well-written requirement specs as the prompt that drives the agent, and notes that [Given/When/Then is still a good way to structure scenarios](https://www.thoughtworks.com/en-cl/insights/blog/agile-engineering-practices/spec-driven-development-unpacking-2025-new-engineering-practices). So the format isn't the problem. Where it lives is.

Here's the difference in practice.

The horse-drawn version, sitting in a test tool:

```gherkin
Scenario: Expired coupon is rejected
  Given a cart with one item
  And a coupon that expired yesterday
  When the user applies the coupon
  Then they see "This coupon has expired"
```

The agent-native version, sitting next to the code, run on every change:

```java
@Test
void expiredCouponIsRejected() {
    Cart cart = cartWith(item("book", 20.00));
    Coupon coupon = couponExpiring(LocalDate.now().minusDays(1));

    ApplyResult result = checkout.apply(cart, coupon);

    assertThat(result.accepted()).isFalse();
    assertThat(result.message()).isEqualTo("This coupon has expired");
}
```

Same thinking. Same scenario. But the second one tells the agent, within seconds, whether it got it right. If your team loves Gherkin, keep it, just wire it to something like Cucumber or Playwright-BDD so every scenario actually executes.

**Keep the scenario thinking. Drop the scenario paperwork.**

## Horse #3: Microservices by reflex

Microservices solved an org-chart problem. Lots of teams, one product, and everyone needs to ship without waiting for everyone else. Split the system along team lines and each team gets its own repo, its own deploy, its own pace.

An agent doesn't have that problem. It doesn't get territorial about "its" service. What it does have is a context window, and a hard time seeing across network boundaries.

When the callers of an API live in five other repositories, the agent changes the API, the build goes green, and something breaks in production two hops away. It never saw those callers. A modular monolith (one deployable, strict module boundaries enforced by the build) puts the provider and its consumers in one place, so one build tells the agent what it broke.

I wanted numbers on this instead of opinions, so I built [ModulithBench](https://github.com/vishalmysore/ModulithBench). It has four business domains (Library, Healthcare, Insurance and Supply Chain), each built twice, once as a monolith and once as microservices. Then I gave an AI coding agent the same code generation, bug fixing and comprehension tasks on both.

![ModulithBench results table: monolith 97.7 percent average versus microservices 70.7 percent, cross-module atomicity 3 of 3 versus 0 of 3, and about 40 percent fewer tool calls](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/modulithbench-results.png)

The monolith won on every task type, by 25 to 30 points. The one that surprised me most: cross-module changes stayed atomic **3 out of 3 times** in the monolith and **0 out of 3** in microservices. The agent also needed roughly 40% fewer tool calls, because it spent less time searching for things.

Honest caveat: these are early results from one agent, and I'd love more people to run it with other models. Not everyone agrees, either. Chris Richardson argues that small services give agents fast, focused feedback loops, and that's worth reading too. I don't think microservices are dead. I think **splitting by default** is a habit from a time when people, not agents, did the work.

Start with a modular monolith. Split a service out when scale, uptime or a real ownership boundary forces you to. Not before.

## So what does the car look like?

None of this means "fire the humans" or "delete Jira". The banner in the picture says "human effort wins", and honestly, it does. Just not as the horse.

Here's the shape I keep coming back to:

1. **A human sets the intent and the limits.** What are we building, for whom, and what must never happen?
2. **That becomes a spec plus runnable checks.** Tests, contracts, guardrails. Things the agent can run itself.
3. **The agent loops.** Code, test, read the failure, fix, repeat. No meetings in between.
4. **A human reviews and decides.** Is this right? Is it safe? Does it ship?

Most of the engineering effort moves out of writing code and into the **harness** around the agent: the checks, the context, the boundaries and the approval gates. I've been working on this idea in my [Harness Engineering demo](https://vishalmysore.github.io/harnessEngineeringDemo/), because I think it's where the next few years of real engineering work will happen.

Before you add a step to any agent workflow, run it through this:

![Checklist: is this step a horse? Five questions covering who reads it, whether the agent can run it, whether the agent is waiting on a meeting, whether the agent can see everything the change touches, and whether people spend time on judgment or paperwork](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/is-this-a-horse-checklist.png)

## The horse was never the problem

The people with Bennett buggies weren't foolish. They had a car and no fuel, and they made it work. That's resourceful.

The odd part is the clapping. We have the fuel now. We have agents that can run a full build-test-fix loop on their own. And we're still cheering for the horse, because the old rituals feel like discipline.

They were discipline, for humans. For agents, the discipline looks different: clear intent, checks that run, a codebase the agent can actually see, and people spending their time where judgment matters.

So, what's the horse in your team's workflow right now? Tell me in the comments. I'm collecting them.

---

*Opinions are my own. ModulithBench results are early, single-agent numbers from the public repo, and I'd welcome runs with other models.*
