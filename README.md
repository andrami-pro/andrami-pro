<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/banner-dark-still.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner-light-still.webp">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.webp">
  <img src="assets/banner-light.webp" width="100%" alt="I tell you what not to build. Then I build the rest. The wind takes the seeds of a dandelion, and the stem is still there.">
</picture>

I'm Andrés Ramírez, AI product manager and product builder in Toulouse, France.

Anyone can build an agent now. The hard part is getting it to work in your team: who does what, what each agent may touch, who checks the work, and how much autonomy each kind of task has earned.

I start with the business: what is worth doing, what is hot air, and where a simple automation is enough. Then I write the context that people and agents work in, as files you own. If you change models next year, you keep them. The building comes last.

I run my own work this way, with one file per role and a reviewer that never wrote the code it reads. These three tools came out of it, and they are open source.

### Decide: [product-harness](https://github.com/andrami-pro/product-harness)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/decide-dark.webp">
  <img align="right" width="400" src="assets/decide-light.webp" alt="Seven columns against a target line: four reach it, three were stopped in time">
</picture>

A product decision written as a bet: a metric, a target, a date, and what happens on a miss.

The check fails when the date has passed and nobody wrote down the result. A missed bet passes, because somebody looked.

<br clear="both">

### Build: [harness-audit](https://github.com/andrami-pro/harness-audit)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/build-dark.webp">
  <img align="right" width="400" src="assets/build-light.webp" alt="Rough blocks written by the AI on one side of a review gate, finished blocks on the other, one sent back">
</picture>

Plugins for Claude Code. The reviewer comes from another model family and never sees the reasoning of the agent that wrote the code.

A command decides whether the ticket is done: exit 0, or not done. After five rounds, a person takes over.

<br clear="both">

### Run: [lgpact](https://github.com/andrami-pro/lgpact)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/run-dark.webp">
  <img align="right" width="400" src="assets/run-light.webp" alt="A chain of steps where one approval is waiting and the next step has disappeared after a change">
</picture>

Deploy a new version of a LangGraph agent and you can lose an approval somebody already gave, or send the same email twice.

lgpact compares the two versions in the pull request and blocks the merge when paused work would break.

<br clear="both">

### Also here

- [langgraph-production-labs](https://github.com/andrami-pro/langgraph-production-labs): ten labs that take one agent from a first graph to the problems that only show up in production. Tested, no API key needed, in English and French.
- [agentic-dbm](https://github.com/andrami-pro/agentic-dbm): agents that operate PostgreSQL databases. They propose, and nothing is written until a person confirms.

I'm looking for an AI product role, permanent or freelance, in Toulouse or remote.

[andrami.pro](https://andrami.pro) · [LinkedIn](https://www.linkedin.com/in/bramirezsa) · [andres@andrami.pro](mailto:andres@andrami.pro)

<sub>The dandelion has 8,240 beads, one for each request that a system I built for a Paris real estate agency had handled by November 2026.</sub>
