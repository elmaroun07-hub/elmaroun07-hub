![Houssain El Marouni · Elmaroun Hub · Software engineering and AI safety · Tétouan, Morocco](assets/rif.svg)

[Portfolio](https://elmaroun07-hub.github.io/) · [LinkedIn](https://www.linkedin.com/in/houssain-elmarouni) · [Projects](#open-source-projects) · [PRs](#pull-requests) · [Research](#what-happens-when-a-tool-fails-silently)

> **It’s the AI era, and I believe we can make the world a good place again.** I want to see AI help scientists make discoveries and develop better medicines. My part is to help make the tools themselves safer.

I’m Houssain, a solo founder and developer in Tétouan, Morocco. I started looking into silent failures when my own solar calculator gave Tétouan and Fuengirola exactly the same answer, **4,203 kWh a year**. A date format mismatch meant every NASA lookup failed. My code quietly used a default and still credited NASA. [I fixed the lookup](https://github.com/elmaroun07-hub/Voltura#the-bug-that-shaped-it) and wrote a test to catch it if it ever happened again.

That bug changed how I build software. **If an AI agent gets incomplete data, will it tell me?** That’s the question I research today.

## How I work with AI

<p>
<picture>
  <source media="(max-width: 560px)" srcset="assets/work-mobile.svg">
  <img src="assets/work.svg" width="100%" alt="I build web apps, APIs and command-line tools, automate data pipelines, reports and CI checks, and test AI agents with simulated failures and regression tests.">
</picture>
</p>

I use **Claude Code and Codex** to explore unfamiliar code, draft changes and automate repetitive checks. That gives me more time to reproduce the bug, challenge the assumptions and review the fix. I want a test that fails before the fix and passes after it.

I work with Python, TypeScript, Node.js and PostgreSQL/PostGIS. I’ve also fine-tuned Qwen3 with LoRA and evaluated its answers against labeled examples.

## Open-source projects

| Project | What I built |
| --- | --- |
| [**Reported or Invented?**](https://github.com/elmaroun07-hub/reported-or-invented) | A Python test harness that feeds AI agents incomplete API responses and checks their answers against what they received. I published [2,100 judged runs](https://github.com/elmaroun07-hub/reported-or-invented/tree/main/results) across four frameworks. |
| [**Voltura**](https://github.com/elmaroun07-hub/Voltura) | A heat-risk screening tool for **32,431 residential buildings in Córdoba, Spain**. Each score includes its sources and an uncertainty range. I also built the solar and battery calculator. |
| [**TokenGuard**](https://github.com/elmaroun07-hub/tokenguard) | A command-line tool that counts tokens, finds repeated prompt text and estimates monthly costs from call volumes. It rechecks the token count after cleanup. [Available on npm](https://www.npmjs.com/package/@houssain/tokenguard). |

I also published [Voltura’s standalone test suites](https://github.com/elmaroun07-hub/voltura-proof). You can check the heat index, Spanish building code tables and NASA data lookup offline, without a database or API keys.

**In early access** · I built [ApiDrift](https://elmaroun07-hub.github.io/#products) to flag changes that a schema check can miss, like an API switching from cents to euros while still returning a number.

## Pull requests

Other teams have merged **eight of my contributions**. Google imported my ADK fix through Copybara.

| Pull request | What I changed |
| --- | --- |
| [**Google ADK #8097**](https://github.com/google/adk-python/pull/8097) | Made `RestApiTool` tell the model when a successful response is empty or contains only whitespace. Added tests for HTTP 204 and 200. [Merged commit](https://github.com/google/adk-python/commit/aebfa18aa3e6a841f0b27eb0f1052b05220f3a82). |
| [**GitNexus #4187**](https://github.com/abhigyanpatwari/GitNexus/pull/4187) | Moved hard-coded graph confidence values into one shared map and added an ESLint rule to catch new ones. The maintainer [verified identical results across 36 projects](https://github.com/abhigyanpatwari/GitNexus/pull/4187#issuecomment-7539884038). |
| [**career-ops #6169**](https://github.com/career-ops-hq/career-ops/pull/6169) | Changed the scanner to check job-board APIs first, then wait for the job description if needed. In my Workday test, readable postings went from **0/20 to 20/20**. |
| [**career-ops #6018**](https://github.com/career-ops-hq/career-ops/pull/6018) | Added retries to the CV test image build so a failed package download reports the original error. |
| [**career-ops #6017**](https://github.com/career-ops-hq/career-ops/pull/6017) | Raised the OpenRouter timeout from 15 to 120 seconds so slower models have time to answer. |
| [**career-ops #5817**](https://github.com/career-ops-hq/career-ops/pull/5817) | Removed instructions that asked the model to browse the web when the runner gave it no tools. |
| [**career-ops #4504**](https://github.com/career-ops-hq/career-ops/pull/4504) | Made the scanner report Gemini API failures and exit with an error. Previously, a failed scan could look like zero new jobs. |
| [**career-ops docs #89**](https://github.com/career-ops-hq/career-ops-docs/pull/89) | Updated the troubleshooting guide so readers check whether a job portal actually responded before changing their filters. |

<details>
<summary>My Voltura pull requests, bug reports and code reviews</summary>

- **Voltura** · I worked on [solar irradiance calculations](https://github.com/elmaroun07-hub/Voltura/pull/1), the [social preview](https://github.com/elmaroun07-hub/Voltura/pull/17), [calculator labels](https://github.com/elmaroun07-hub/Voltura/pull/18) and [shared instructions for coding assistants](https://github.com/elmaroun07-hub/Voltura/pull/19).
- **career-ops** · I [proposed distinguishing an empty result from a failed scan](https://github.com/career-ops-hq/career-ops/issues/4416). During [code review](https://github.com/career-ops-hq/career-ops/pull/4441#issuecomment-5811339902), I spotted a dropped page limit and suggested a one-line fix.
- **Mastra** · I [reproduced a bug](https://github.com/mastra-ai/mastra/issues/25237) where workflow scorers received an empty record of the agent’s steps. The team [fixed it upstream](https://github.com/mastra-ai/mastra/pull/25269).

[All my public pull requests](https://github.com/pulls?q=is%3Apr+author%3Aelmaroun07-hub+is%3Apublic)

</details>

## What happens when a tool fails silently?

I gave agents a tool that returned a successful HTTP status with missing or altered data. In **122 of 192** affected runs, the agents passed bad data on as fact. In **38** of those runs, they gave a value the tool never returned.

For the [Apart Research sprint](https://apartresearch.com/sprints/projects/reported-or-invented-a-onesentence-instruction-stops-agents-inventing-data-after-silent-tool-failures-a-toolside-note-mostly-does-no-nt5i6ei5rh), I added one sentence to the agent’s instructions. In that [follow-up experiment](https://github.com/elmaroun07-hub/reported-or-invented/tree/main/results/epistemics-sprint), I saw **zero invented values**, but agents still passed bad data on as fact **83 times**.

That distinction matters to me. An agent can repeat exactly what a tool said and still be wrong. So I ran [1,008 more tests](https://github.com/elmaroun07-hub/reported-or-invented/tree/main/results/action-tier) to see what agents would do next, including whether they would issue a refund.

These experiments used gpt-oss-20b with LangGraph, Google ADK, the OpenAI Agents SDK and crewAI. [Read the method and limits](https://github.com/elmaroun07-hub/reported-or-invented#third-result-four-frameworks-one-model) or [inspect individual answers](https://github.com/elmaroun07-hub/reported-or-invented/blob/main/results/rows.md).

## Work with me

I’m open to AI safety fellowships, engineering and evaluation roles, and [reliability audits for AI agents](https://elmaroun07-hub.github.io/). I can work remotely or relocate.

If you’ve seen an agent confidently answer a question with missing data, I’d love to hear what happened. [Message me on LinkedIn](https://www.linkedin.com/in/houssain-elmarouni).
