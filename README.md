![Houssain El Marouni — Software engineering and AI safety in Tétouan, Morocco](assets/tetouan.webp)

<p align="center"><a href="https://elmaroun07-hub.github.io/"><strong>Portfolio</strong></a> · <a href="#research">Study</a> · <a href="#projects">Projects</a> · <a href="#contributions">PRs</a> · <a href="https://www.linkedin.com/in/houssain-elmarouni"><strong>LinkedIn</strong></a></p>

**It’s the AI era, and I believe we can make the world a good place again.** I want to see AI help scientists make discoveries and develop better medicines. I’m working on making the tools themselves safer.

I’m Houssain, a solo founder in Tétouan. **Claude Code and Codex** help me turn an idea into a working experiment. I decide what to test, check the results and review the code before it ships.

- **Build software** · I develop web apps, APIs and command-line tools in TypeScript and Python.
- **Automate testing** · I reproduce bugs, turn them into regression tests and run them in CI.
- **Evaluate AI** · I’ve fine-tuned Qwen3 with LoRA and built a [rule-based judge](https://github.com/elmaroun07-hub/reported-or-invented#definitions) to check agent answers against tool responses.

<a name="research"></a>

## Silent failures in AI

What happens when an API returns a success code but the data is wrong? I tested four AI agent frameworks to find out. In **122 of 192 runs**, the agents passed bad data on as fact. In 38 of those, they went further and invented a value.

<p>
  <a href="https://github.com/elmaroun07-hub/reported-or-invented#third-result-four-frameworks-one-model">
    <picture>
      <source media="(max-width: 560px)" srcset="assets/outcomes-mobile.svg">
      <img width="100%" src="assets/outcomes.svg" alt="In 192 affected runs, agents invented a value 38 times, accepted bad data 84 times, flagged the problem 52 times and crashed or gave no answer 18 times.">
    </picture>
  </a>
</p>

In an [Apart Research sprint](https://apartresearch.com/sprints/projects/reported-or-invented-a-onesentence-instruction-stops-agents-inventing-data-after-silent-tool-failures-a-toolside-note-mostly-does-no-nt5i6ei5rh), I added one sentence to the instructions. In that [experiment](https://github.com/elmaroun07-hub/reported-or-invented/tree/main/results/epistemics-sprint), invented values fell to **zero**. Agents still passed bad data on as fact **83 times**. That’s why I started testing what they’d do next, including whether they’d issue a refund.

<details>
<summary>Experiment design, limitations and published runs</summary>

I tested gpt-oss-20b with LangGraph, Google ADK, the OpenAI Agents SDK and crewAI. Each framework contributed 48 affected runs to the figure. The 52 warnings include five answers that still gave an unsupported value. These results apply to the tasks and model I tested.

[Method](https://github.com/elmaroun07-hub/reported-or-invented#third-result-four-frameworks-one-model) · [Individual answers](https://github.com/elmaroun07-hub/reported-or-invented/blob/main/results/rows.md) · [1,008 follow-up runs on agent actions](https://github.com/elmaroun07-hub/reported-or-invented/tree/main/results/action-tier)

</details>

<a name="projects"></a>

## Open-source projects

| Project | What you can do with it |
| :--- | :--- |
| [**Reported or Invented?**](https://github.com/elmaroun07-hub/reported-or-invented) | Test how agents handle silent API failures. Explore [2,100 judged runs](https://github.com/elmaroun07-hub/reported-or-invented/tree/main/results) across four frameworks. |
| [**Voltura**](https://github.com/elmaroun07-hub/Voltura) | Compare summer heat risk across **32,431 residential buildings** in Córdoba. Trace each score to its sources and check its uncertainty. |
| [**TokenGuard**](https://github.com/elmaroun07-hub/tokenguard) | Find repeated text in prompts, measure token savings and estimate monthly costs. [Install from npm](https://www.npmjs.com/package/@houssain/tokenguard). |

**Early access** · [ApiDrift](https://elmaroun07-hub.github.io/#products) catches changes a schema check can miss, like a price switching from cents to euros while remaining a number.

<details>
<summary>Two cities, one solar estimate</summary>

Voltura once gave Tétouan and Fuengirola exactly **4,203 kWh a year**. My code asked for NASA data using `2022JAN`. The response used `202201`. Every lookup missed, and my calculator silently used a default while still crediting NASA.

[After the fix](https://github.com/elmaroun07-hub/Voltura#the-bug-that-shaped-it), the two estimates were 3,786 and 3,702 kWh respectively. You can [run the regression tests offline](https://github.com/elmaroun07-hub/voltura-proof).

</details>

<a name="contributions"></a>

## Merged pull requests

| Contribution | What changed |
| :--- | :--- |
| [**Google ADK #8097**](https://github.com/google/adk-python/pull/8097) | Agents now get an explicit message when a successful HTTP response is empty or whitespace-only. [Google imported the fix via Copybara](https://github.com/google/adk-python/commit/aebfa18aa3e6a841f0b27eb0f1052b05220f3a82). |
| [**GitNexus #4187**](https://github.com/abhigyanpatwari/GitNexus/pull/4187) | Centralized graph confidence values and added an ESLint rule. The maintainer [verified identical output on 36 projects](https://github.com/abhigyanpatwari/GitNexus/pull/4187#issuecomment-7539884038). |
| [**career-ops #6169**](https://github.com/career-ops-hq/career-ops/pull/6169) | Replaced a fixed delay with API lookups and a wait for the job text. The scanner could read **all 20 Workday postings** in my test. Previously it read none. |
| [**career-ops #6018**](https://github.com/career-ops-hq/career-ops/pull/6018) | Made the CV test build retry package downloads and report the underlying error. |
| [**career-ops #6017**](https://github.com/career-ops-hq/career-ops/pull/6017) | Increased the OpenRouter timeout from 15 to 120 seconds for slower models. |
| [**career-ops #5817**](https://github.com/career-ops-hq/career-ops/pull/5817) | Removed browsing instructions when the model had no browser tools. |
| [**career-ops #4504**](https://github.com/career-ops-hq/career-ops/pull/4504) | Stopped Gemini failures from looking like a successful scan with zero jobs. |
| [**career-ops docs #89**](https://github.com/career-ops-hq/career-ops-docs/pull/89) | Documented how to check for a failed scan before changing job filters. |

<details>
<summary>More contributions · Voltura, career-ops and Mastra</summary>

- **Voltura** · I worked on [solar irradiance calculations](https://github.com/elmaroun07-hub/Voltura/pull/1), the [social preview](https://github.com/elmaroun07-hub/Voltura/pull/17), [calculator labels](https://github.com/elmaroun07-hub/Voltura/pull/18) and [shared instructions for coding assistants](https://github.com/elmaroun07-hub/Voltura/pull/19).
- **career-ops** · I [proposed distinguishing an empty result from a failed scan](https://github.com/career-ops-hq/career-ops/issues/4416). During [code review](https://github.com/career-ops-hq/career-ops/pull/4441#issuecomment-5811339902), I spotted a dropped page limit and suggested a one-line fix.
- **Mastra** · I [reproduced a bug](https://github.com/mastra-ai/mastra/issues/25237) where workflow scorers received an empty record of the agent’s steps. The team [fixed it upstream](https://github.com/mastra-ai/mastra/pull/25269).

[All my public pull requests](https://github.com/pulls?q=is%3Apr+author%3Aelmaroun07-hub+is%3Apublic)

</details>

---

**Work with me** · I’m open to AI safety fellowships, engineering roles and [agent reliability audits](https://elmaroun07-hub.github.io/). I can work remotely or relocate. [Get in touch ↗](https://www.linkedin.com/in/houssain-elmarouni)
