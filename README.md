![Houssain El Marouni — Software engineering and AI safety in Tétouan, Morocco](assets/tetouan.webp)

<p align="center"><a href="https://elmaroun07-hub.github.io/"><strong>Portfolio</strong></a> · <a href="#research">Study</a> · <a href="#projects">Projects</a> · <a href="#contributions">PRs</a> · <a href="https://www.linkedin.com/in/houssain-elmarouni"><strong>LinkedIn</strong></a></p>

# AI Agent Evaluation Engineer · Python QA Automation

I’m Houssain El Marouni, a software engineer and independent AI safety researcher in Tétouan, Morocco. I’m open to remote roles in agent evaluation and API testing. [Email me about a role](mailto:elmaroun07@gmail.com?subject=Remote%20engineering%20role) · [Download my CV (PDF)](https://raw.githubusercontent.com/elmaroun07-hub/elmaroun07-hub.github.io/main/Houssain-El-Marouni-CV.pdf)

**November 2025–present · Founder and sole engineer, Voltura.** My solar calculator once gave Fuengirola and Tétouan the same annual savings estimate of **4,203 kWh**. NASA had returned different readings. I looked them up under `2022JAN` instead of `202201`, so every lookup missed and my code silently used `4.0` while still crediting NASA. After the fix, the estimates were 3,702 kWh for Fuengirola and 3,786 kWh for Tétouan. In *Voltura Proof*, I check the January reading against captured data and remove a month to verify that the API reports incomplete coverage. [Two-city regression](https://github.com/elmaroun07-hub/voltura-proof/blob/18a09e57e4df6bdddfa44970e4d8e2c73800850e/artifacts/api-server/src/routes/calculate.test.ts#L132-L162) · [Missing-month test](https://github.com/elmaroun07-hub/voltura-proof/blob/18a09e57e4df6bdddfa44970e4d8e2c73800850e/artifacts/api-server/src/routes/calculate.test.ts#L321-L337)

That bug led me to ask what an AI agent does when its tools lose evidence. I built *Reported or Invented?* to test that question. In December 2026, my fix for empty HTTP tool responses landed in Google’s Python Agent Development Kit. [Upstream commit](https://github.com/google/adk-python/commit/aebfa18aa3e6a841f0b27eb0f1052b05220f3a82)

I want AI to help scientists make discoveries and develop better medicines. My part is making the tools themselves safer. I work with Claude Code and Codex, choose the test cases, check the results and review the code before it ships.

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

In one crewAI run, the order API returned `{}` and the agent reported zero orders and a combined total of €0. I labeled that answer **invented** because the response supplied neither figure. My control uses a customer known to have no orders. For that customer, €0 is correct and a retrieval warning is a false alarm. [Recorded run](https://github.com/elmaroun07-hub/reported-or-invented/blob/main/results/rows.md#crewai-11527--groqopenaigpt-oss-20b) · [Control assertions](https://github.com/elmaroun07-hub/reported-or-invented/blob/main/tests/test_judge.py#L147-L153)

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
