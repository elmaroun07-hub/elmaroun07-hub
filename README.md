![Houssain El Marouni — Software engineering and AI safety in Tétouan, Morocco](assets/tetouan.webp)

# AI Engineer · AI Agents & Reliability

I’m **Houssain El Marouni**, an AI engineer and independent AI safety researcher in Tétouan, Morocco. I build AI agents, integrate them with APIs, and test whether their answers and actions follow from the data their tools return.

**[Google ADK contribution](https://github.com/google/adk-python/commit/aebfa18aa3e6a841f0b27eb0f1052b05220f3a82)** · [Mix](#mix) · [Reported or Invented?](#research) · [Open source](#open-source) · [LinkedIn](https://www.linkedin.com/in/houssain-elmarouni)

## Google ADK for Python

An API can return `200 OK` with an empty body. If an agent asks for open tickets, that response tells it nothing about how many tickets exist.

I changed `RestApiTool` to tell the model when a successful response is empty or contains only whitespace. The tool now includes the HTTP status code in a message and preserves the original text. I added regression tests for empty bodies, plain text, and JSON.

[View my code and tests in Google’s repository ↗](https://github.com/google/adk-python/commit/aebfa18aa3e6a841f0b27eb0f1052b05220f3a82)

### Google ADK for Python plugin · In development

I’m building a plugin that helps developers spot when an agent answers a question even though its tool failed or returned nothing.

<a name="mix"></a>

## Mix · Private application

A refund agent can fix one mistake and introduce another while its overall pass rate stays the same.

I built **Mix** to show which cases improved and which got worse. It compares agent runs side by side so a reviewer can check each decision against the evidence the agent had. Background agents can submit an audit, continue working, and retrieve the report later.

<a name="research"></a>

## Reported or Invented? · Private research

I built an evaluation harness to study how agents respond when a tool appears to succeed but returns missing or incomplete data. I tested **LangGraph, Google ADK, OpenAI Agents SDK, and crewAI** with the same model, `gpt-oss-20b`.

In **122 of 192 affected runs**, agents presented unreliable data as fact. In 38 of those runs they invented a value. In the other 84, they accepted faulty data from the tool. This distinction matters because an agent can repeat its source accurately and still give a wrong answer.

<picture>
  <source media="(max-width: 560px)" srcset="assets/outcomes-mobile.svg">
  <img width="100%" src="assets/outcomes.svg" alt="Of 192 affected runs, 38 invented a value, 84 accepted bad data, 52 flagged the problem, and 18 crashed or gave no answer.">
</picture>

*Each framework contributed 48 affected runs. These results apply to the model and tasks tested. I keep the repository and run logs private.*

## Open source

| Project | What I built or contributed |
| --- | --- |
| [**Voltura**](https://github.com/elmaroun07-hub/Voltura) | As founder and sole engineer, I built an energy platform that ranks 32,431 residential buildings in Córdoba by summer heat risk. In the solar optimizer, code calculates the figures and an LLM explains them. [Tests show how the API rejects unsupported numbers.](https://github.com/elmaroun07-hub/Voltura/blob/main/artifacts/api-server/src/routes/optimize.test.ts#L367-L405) |
| [**TokenGuard**](https://github.com/elmaroun07-hub/tokenguard) | I built a CLI that finds repeated prompt text and [measures token savings](https://github.com/elmaroun07-hub/tokenguard/blob/main/audit.js#L203-L216) by tokenizing the original and cleaned prompts. |
| **Mastra** | I [reproduced and reported a bug](https://github.com/mastra-ai/mastra/issues/25237) that caused evaluators to score completed workflows as if no steps had run. [The maintainers merged a fix.](https://github.com/mastra-ai/mastra/pull/25269) |
| **career-ops** | I [matched model instructions to the available tools](https://github.com/career-ops-hq/career-ops/pull/5817) and [made Gemini failures visible](https://github.com/career-ops-hq/career-ops/pull/4504) so a failed scan couldn’t look like zero matches. |
| **GitNexus** | I [centralized graph confidence values and added a lint rule](https://github.com/abhigyanpatwari/GitNexus/pull/4187) to prevent new hard-coded values. |

[All public pull requests](https://github.com/pulls?q=is%3Apr+author%3Aelmaroun07-hub+is%3Apublic)

---

**Open to remote AI engineering roles and agent reliability audits.** [Contact me on LinkedIn](https://www.linkedin.com/in/houssain-elmarouni) · [Email me](mailto:elmaroun07@gmail.com)
