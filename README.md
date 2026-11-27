# Product Handbook

An [Agent Skill](https://agentskills.io) that makes and maintains two local HTML documents for a project. It works with any agent that supports the `SKILL.md` format, for example Claude Code, Codex, Cursor, Gemini CLI and GitHub Copilot.

1. **Product guide.** It explains the product in plain language: what it does, who uses it, how the parts work together, the status of each feature, the risks, and the open questions. It contains no file names and no code. People read it to understand the product before they give instructions to an AI assistant.
2. **Test criteria register.** People write plain-language criteria for the behaviour that production needs. The AI assistant writes tests from those criteria, so that tests prove real behaviour and do not only pass.

The skill works at every project stage: idea, early build, mid-development, near launch, and production. When it refreshes the documents, it keeps every criterion that a person wrote.

## Why

The test criteria register comes from the article [The Code Nobody Reads](https://addyo.substack.com/p/the-code-nobody-reads) by Addy Osmani. The article says that "a test written or controlled by the thing it's testing doesn't prove much." A second AI model does not fix this, because it shares the blind spots of the first model. The article says that real independence comes from a different source of truth, for example "a spec a person wrote".

The register is that source of truth. People write and own the criteria. The AI assistant writes tests from them, and it cannot change, weaken or delete a criterion that a person wrote.

The product guide is an addition to that idea. People cannot write good criteria for a product that they do not understand. The guide explains the product in plain language, so that people can write criteria and give clear instructions to an AI assistant.

## Install

The skill is the folder [`skills/product-handbook`](skills/product-handbook). It contains `SKILL.md` and two templates. Use one of these methods.

### Any agent, with the skills CLI

Run this command in your terminal:

```
npx skills add Abusadat18/product-handbook
```

The [skills CLI](https://github.com/vercel-labs/skills) asks which agents to install the skill for, and copies the folder to the correct place.

### Any agent, by hand

1. Download or clone this repository.
2. Copy the `skills/product-handbook` folder into the skills folder of your agent. For the location, see the documentation of your agent.

### Claude Code, as a plugin

Run these commands in Claude Code:

```
/plugin marketplace add Abusadat18/product-handbook
/plugin install product-handbook@abusadat18
```

To get a new version, run `/plugin marketplace update abusadat18`. In a plugin, the skill command is `/product-handbook:product-handbook`.

### Claude apps (claude.ai and desktop)

1. Make a zip file of the `skills/product-handbook` folder.
2. Upload the zip file in **Settings → Capabilities → Skills**.

## Use

Ask your agent in plain words. For example:

- "Create a product guide and test criteria for this project."
- "Refresh the product guide. We added billing."
- "Add a criterion: a customer must never see another customer's invoices."
- "Write tests for the AUTH criteria."

## What the skill does

- It finds existing documents and refreshes them. It does not make a second copy.
- It puts new documents in `docs/handbook/`, and it never puts them in a folder that a web server serves.
- It finds the project stage from the code, and it marks each feature `Built`, `Partial`, `Planned` or `Mock`.
- It suggests criteria only with the status `Proposed`. Only a person can accept a criterion.
- It writes tests only for accepted criteria, puts the criterion ID in the test name, and never weakens a test to make it pass.
- It asks before it adds a short rule block to the project instruction file, for example `AGENTS.md` or `CLAUDE.md`. This rule keeps the guide up to date in later sessions.

## Writing style

By default, the documents use ASD-STE100 Simplified Technical English. To use a different style, write it in your project instructions or tell your agent.

## License

MIT. See [LICENSE](LICENSE).
