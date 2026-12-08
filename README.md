# n8n-triage-test

# Autonomous GitHub Issue Triage & PR Documentation Bot (n8n)

An event-driven developer automation workflow built in **n8n** that automatically triages incoming GitHub issues, detects duplicate reports, summarizes pull request diffs, and posts structured developer feedback directly on GitHub.

---

## Key Features

- **Automated Issue Classification:** Categorizes new issues (`bug`, `enhancement`, `question`, `documentation`) and assigns priority levels using an LLM with strict JSON schema validation.
- **Duplicate Issue Detection:** Compares incoming issues against historical repository issues to flag potential duplicates before maintainers spend time investigating.
- **Pull Request Diff Summarization:** Fetches raw `.diff` payloads via the GitHub REST API, safely truncates large diffs to prevent context-window overflows, and posts concise PR review comments highlighting breaking changes and potential risks.
- **Event Filtering & Loop Prevention:** Uses conditional routing (`Switch`) to ignore bot-generated comments and closed events, preventing infinite webhook loops.

---

## Architecture & Workflow Pipeline

1. **Trigger (`GitHub Trigger`):** Listens for `issues` (`opened`) and `pull_request` (`opened`, `synchronize`) webhook events.
2. **Event Router (`Switch`):** Splits incoming payloads into two dedicated branches:
   - **Issue Triage Branch:** Fetches existing issues $\rightarrow$ shapes and filters context in a JavaScript `Code` node $\rightarrow$ runs LLM structured classification $\rightarrow$ applies labels and posts a formatted triage report comment.
   - **PR Review Branch:** Retrieves the PR diff via `HTTP Request` $\rightarrow$ truncates diff text in a `Code` node $\rightarrow$ generates a structured summary and risk checklist $\rightarrow$ posts a review comment on the pull request.

---

## Tech Stack

- **Workflow Orchestration:** n8n (Cloud / Self-Hosted)
- **Integrations:** GitHub Webhooks & REST API
- **AI & Parsing:** OpenAI / LLM Chain with Structured Output Parser (JSON Schema)
- **Data Transformation:** Custom JavaScript (`Code` nodes)

---

## Setup & Reproduction

1. **Import Workflow:** Download the exported workflow JSON from this repository and import it into your n8n workspace (**Workflows $\rightarrow$ Import from File**).
2. **Configure Credentials:**
   - Add a **GitHub** credential (Personal Access Token with `repo` and `admin:repo_hook` scopes).
   - Connect your **LLM** provider credential.
3. **Set Target Repository:** Open the **GitHub Trigger** node and enter your `Repository Owner` and `Repository Name`.
4. **Publish:** Toggle the workflow to **Published** so n8n registers the repository webhook automatically.

---

## Live Demo

- **Test Issue Triage:** Open a new issue in the **Issues** tab (for example, describing a bug or feature request) to see the bot automatically label and comment on it within seconds.
- **Test PR Review:** Open a Pull Request modifying any file to trigger an automated diff summary comment.
