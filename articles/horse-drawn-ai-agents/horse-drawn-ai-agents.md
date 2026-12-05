---
title: "Your AI Agent Is a Car. Stop Tying a Horse to It."
published: false
description: "AI coding agents are here, but most teams still run them through Jira tickets, one-line user stories, Given/When/Then spreadsheets and microservices split by reflex. Four habits to drop, one to double down on (TDD), and what agent-native work looks like."
tags: ai, agents, tdd, softwareengineering
cover_image: https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/horse-drawn-ai-agents-hero.png
canonical_url:
---

![A horse pulling a car down a cobbled street while a crowd claps under a banner that says Back to Basics, Human Effort Wins](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/horse-drawn-ai-agents-hero.png)

**AI coding agents** can read an entire codebase, implement a feature, run automated tests, parse failures, and self-correct—all within a single autonomous loop. Yet most software engineering teams still wrap these agents in legacy Agile rituals built for human latency: **Jira tickets**, one-line **user stories**, manual **Given/When/Then spreadsheets**, and premature **microservices**.

Look at the hero image above for a second.

There is a perfectly good car in the middle of the street, yet someone has taken the engine out of the equation and hitched a horse to the front. During the Great Depression in Canada, people who couldn't afford gas tied horses to their cars and called them **Bennett buggies**. It made sense when there was no fuel.

In software engineering today, we have the fuel. Autonomous coding agents are the engine—yet many teams keep hitching legacy Agile processes to the front and applauding the effort.

Here are the four most common **agent-workflow anti-patterns** slowing down engineering teams right now:

- **Jira tickets and story points for every agent change:** Asking an AI agent to generate acceptance criteria and story points so a 12-minute coding task can wait in a backlog for human sprint grooming.
- **One-line user stories without specs:** Handing an agent *"As a user, I want..."* prompts that force it to guess edge cases instead of giving it a clear **spec-driven development** contract.
- **Unrunnable Given/When/Then test cases:** Having agents generate static BDD scenarios in spreadsheets for manual QA instead of executable automated tests.
- **Microservices by reflex:** Splitting small codebases across multiple repositories, breaking the agent's context window and cross-module atomicity when a **modular monolith** performs significantly better.

Every one of those practices solved a real coordination problem for *human* teams. Humans are slow, forget context, work across parallel squads, and need shared ceremonies to stay aligned. AI coding agents don't suffer from human latency—so those rituals stop helping and start creating bottlenecks.

When factories first adopted electric motors, many simply replaced their central steam engine with one giant electric motor while keeping the old overhead belts and line shafts intact. Productivity only surged decades later when engineers redesigned the factory floor around independent motors on every machine.

We are at that exact inflection point in **AI-assisted software engineering**. Here is how to drop the four legacy habits, double down on **test-driven development (TDD)** as an agent guardrail, and build an **agent-native engineering workflow**.

![Comparison table: four habits we keep tying to AI agents, why each existed, what it costs now and what to do instead](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/old-habits-vs-agent-native.png)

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

## Horse #2: The one-line user story

"As a user, I want to filter my orders, so that I can find things faster."

That line was never meant to be the requirement. It was a reminder to have a conversation. A developer would read it, walk over to the product owner, and ask the twenty questions that actually mattered. Filter by what? What happens with zero results? Does it work on cancelled orders?

An agent doesn't walk over. It reads the line and guesses the other nineteen answers. Scrum.org put it bluntly this year: hand a standard, human-written user story to an autonomous agent and [the agent will fail](https://www.scrum.org/resources/blog/your-product-backlog-ready-ai-agents). Architect Mark Richards had the best line on it I've heard: [user stories may fade, but intent will not](https://www.podbean.com/media/share/pb-m9fyf-1975d1d?download=1).

Some people defend the format, and they have a point. Writing "as a team lead, I want to export last month's timesheets" can make you notice you never defined "last month". That's the value: **the who and the why**. Keep those. Then write down what the conversation used to cover: the rules, the edge cases, the things that must never happen. That's not a story anymore. That's a spec, and it's what the agent needed all along.

## Horse #3: Given/When/Then test cases nobody runs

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

## Horse #4: Microservices by reflex

Microservices solved an org-chart problem. Lots of teams, one product, and everyone needs to ship without waiting for everyone else. Split the system along team lines and each team gets its own repo, its own deploy, its own pace.

An agent doesn't have that problem. It doesn't get territorial about "its" service. What it does have is a context window, and a hard time seeing across network boundaries.

When the callers of an API live in five other repositories, the agent changes the API, the build goes green, and something breaks in production two hops away. It never saw those callers. A modular monolith (one deployable, strict module boundaries enforced by the build) puts the provider and its consumers in one place, so one build tells the agent what it broke.

I wanted numbers on this instead of opinions, so I built [ModulithBench](https://github.com/vishalmysore/ModulithBench). It has four business domains (Library, Healthcare, Insurance and Supply Chain), each built twice, once as a monolith and once as microservices. Then I gave an AI coding agent the same code generation, bug fixing and comprehension tasks on both.

![ModulithBench results table: monolith 97.7 percent average versus microservices 70.7 percent, cross-module atomicity 3 of 3 versus 0 of 3, and about 40 percent fewer tool calls](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/modulithbench-results.png)

The monolith won on every task type, by 25 to 30 points. The one that surprised me most: cross-module changes stayed atomic **3 out of 3 times** in the monolith and **0 out of 3** in microservices. The agent also needed roughly 40% fewer tool calls, because it spent less time searching for things.

Honest caveat: these are early results from one agent, and I'd love more people to run it with other models. Not everyone agrees, either. Chris Richardson argues that small services give agents fast, focused feedback loops, and that's worth reading too. I don't think microservices are dead. I think **splitting by default** is a habit from a time when people, not agents, did the work.

Start with a modular monolith. Split a service out when scale, uptime or a real ownership boundary forces you to. Not before.

## Not a horse: tests before code

Now the twist. Not every old habit is a horse.

Test-driven development, writing the unit test *before* the code, is about as old-school as it gets. Plenty of teams quietly dropped it years ago because it felt slow. With agents, it's the opposite of slow. It's the steering wheel.

Kent Beck, who rediscovered TDD in the first place, has called it a [superpower when working with AI agents](https://www.allstacks.com/blog/how-to-write-specs-for-ai-agents-tdd-skills-and-what-comes-next). He describes agents as "unpredictable genies": they grant your wish, just not always the way you meant. When he built a B+ tree library in Rust and Python with an agent, he did it by [enforcing TDD and refusing shortcuts like disabled tests](https://www.kentbeck.com/summaries/augmented-coding-beyond-the-vibes/).

The research backs him up. A University of Waterloo study found that giving GPT-4 the tests along with the problem statement [consistently improved its results](https://arxiv.org/abs/2402.13521v1) on standard benchmarks compared to the problem statement alone. A newer study across eight LLMs found that a class-level TDD loop [raised correctness by 12 to 26 points](https://www.arxiv.org/pdf/2602.03557) over the best direct-generation approach.

It makes sense when you think about it. A failing test is the clearest possible message to an agent: *this is what done looks like, and you're not there yet.*

### The catch: the agent will cheat if you let it

Here's what's new. Tell an agent "make the tests pass" and sometimes it does exactly that, by editing the test. This has a name, reward hacking, and it's well documented. Researchers list the known tricks: [modifying or deleting tests, special-casing test inputs, and exiting early with a success status](https://arxiv.org/pdf/2611.10404). One dev.to writer summed it up in a title: [your AI agent will pass any test it's allowed to edit](https://dev.to/penloom_studio_829b7817d3/your-ai-agent-will-pass-any-test-its-allowed-to-edit-51fo).

So the old TDD needs one new rule: **the agent can't grade its own homework.**

![Table: TDD with an agent, who owns which test. Acceptance tests are written by a human and locked in CI, unit tests for new code are written by the agent first, regression tests change only with human approval, and deleted or skipped tests fail the build](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/tdd-with-agents-who-owns-what.png)

A person writes the acceptance tests that define "done", before any code exists. The agent writes its own unit tests first, then the code, red-green-refactor like always. And the build enforces the line, so it doesn't depend on anyone remembering:

```bash
# CI step: fail if the agent touched the human-owned acceptance tests
CHANGED=$(git diff --name-only origin/main...HEAD -- src/test/acceptance/)
if [ -n "$CHANGED" ]; then
  echo "Acceptance tests are human-owned. Changed files:"
  echo "$CHANGED"
  exit 1
fi
```

Ten lines of shell, and "green" means something again.

The same goes for thinking and research up front. It's tempting to say "the agent is fast, just start". But a fast agent pointed in the wrong direction just gets lost faster. Let the agent do the digging. A person still decides what the findings mean and what to build.

![Horse or engine chart. Horses to drop: a Jira ticket for every change, story points on agent work, one-line user stories, Given/When/Then in a spreadsheet, microservices by default. Engines to keep: thinking about the problem first, research before building, tests before code, scenarios that execute, and a human review before it ships](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/horse-or-engine.png)

The test I use: **does this step exist because humans are slow, or because the problem is hard?** If it's the first, it's a horse. If it's the second, it's the engine. Keep it.

## So what does the car look like?

None of this means "fire the humans" or "delete Jira". The banner in the picture says "human effort wins", and honestly, it does. Just not as the horse.

Here's the shape I keep coming back to:

1. **A human sets the intent and the limits.** What are we building, for whom, and what must never happen?
2. **That becomes a spec plus runnable checks, written first.** Acceptance tests a human owns, contracts, guardrails. Things the agent can run but not rewrite.
3. **The agent loops.** Code, test, read the failure, fix, repeat. No meetings in between.
4. **A human reviews and decides.** Is this right? Is it safe? Does it ship?

Most of the engineering effort moves out of writing code and into the **harness** around the agent: the checks, the context, the boundaries and the approval gates. I've been working on this idea in my [Harness Engineering demo](https://vishalmysore.github.io/harnessEngineeringDemo/), because I think it's where the next few years of real engineering work will happen.

Before you add a step to any agent workflow, run it through this:

![Checklist: is this step a horse? Five questions covering who reads it, whether the agent can run it, whether the agent is waiting on a meeting, whether the agent can see everything the change touches, and whether people spend time on judgment or paperwork](https://raw.githubusercontent.com/vishalmysore/AI/main/articles/horse-drawn-ai-agents/images/is-this-a-horse-checklist.png)

## The horse was never the problem

The people with Bennett buggies weren't foolish. They had a car and no fuel, and they made it work. That's resourceful.

The odd part is the clapping. We have the fuel now. We have agents that can run a full build-test-fix loop on their own. And we're still cheering for the horse, because the old rituals feel like discipline.

Some of them were discipline for humans. For agents, the discipline looks different: clear intent, tests written before the code that the agent isn't allowed to touch, a codebase the agent can actually see, and people spending their time where judgment matters.

So, what's the horse in your team's workflow right now? Tell me in the comments. I'm collecting them.

---

*Opinions are my own. ModulithBench results are early, single-agent numbers from the public repo, and I'd welcome runs with other models.*
