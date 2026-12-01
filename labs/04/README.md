# Lab 4 · Agentic Coding

- **Pair partner (Tasks 2–7):** Melissa Kasterin
- **Team (Task 8, `AGENTS.md`):** Esma, Melissa, Muhammed Salih, Tanja
- **Our pair's repository:** [Melissakasterin/co2-pipeline](https://github.com/Melissakasterin/co2-pipeline)
- **Our pair's AI usage log:** [co2-pipeline/AI_USAGE.md](https://github.com/Melissakasterin/co2-pipeline/blob/main/AI_USAGE.md)
- **My team's pull request (`AGENTS.md`):** [Esmaa21/Data-Integration-3.3 #14](https://github.com/Esmaa21/Data-Integration-3.3/pull/14)
- **Task 1:** [setup.md](setup.md)
- **How I worked:** Claude (Anthropic) drafted this page for me; see `AI_USAGE.md`.

## What I will delegate, and what I will not

In our project, I will let an agent write the code that fetches and reshapes the data, such as the requests to the Wikimedia API, BigQuery queries and pandas transformations, as well as plotting code and first drafts of READMEs. I will not delegate the choice of artists and sources, checking every licence and URL, decisions on missing values and outliers (such as the Elton John peak in April 2021), our hypotheses before we see results, and the interpretation. Lab 4 showed me why: the script in the bug hunt looked finished and ran without an error, but it contained six silent errors, and only our own checks against independent numbers found them. Copilot also changed files that we had not asked it to change, so I read every diff before I commit. This matches the slide *Your project: delegate vs. own*: the agent can help with the code in every phase, but the decisions and the AI usage log stay with us.
