# Product Handbook

An [Agent Skill](https://agentskills.io) that makes and maintains two local HTML documents for a project. It works with any agent that supports the `SKILL.md` format, for example Claude Code, Codex, Cursor, Gemini CLI and GitHub Copilot.

1. **Product guide.** It explains the product in plain language: what it does, who uses it, how the parts work together, the status of each feature, the risks, and the open questions. It contains no file names and no code. People read it to understand the product before they give instructions to an AI assistant.
2. **Test criteria register.** People write plain-language criteria for the behaviour that production needs. The AI assistant writes tests from those criteria, so that tests prove real behaviour and do not only pass.

The skill works at every project stage: idea, early build, mid-development, near launch, and production. When it refreshes the documents, it keeps every criterion that a person wrote.

## Why I built this

AI agents write most of my code now. I do not read every line anymore, and I think most people who work this way do not either.

Addy Osmani's article [The Code Nobody Reads](https://addyo.substack.com/p/the-code-nobody-reads) put a name on what bothered me about that. His point is not that skipping the reading is wrong. It is that "nothing replaced the reading." Teams stop looking at diffs, and green checks quietly take the place of trust.

But who writes those checks? Usually the same agent that wrote the code. A test written by the thing it tests does not prove much. It checks what the agent built, not what you needed. In the worst case, it passes without checking anything at all. A second model does not fix this, because it shares the same blind spots. Addy's answer is a separate source of truth: a spec that a person wrote.

That is the **test criteria register**. You write, in plain words, what must be true. For example: "a customer must never see another customer's invoices." The agent writes tests from those lines, and it must show that each test can fail. It cannot edit your criteria, and it cannot weaken a test to turn it green. When the code is wrong, it fixes the code or tells you.

The **product guide** came from a second problem. You cannot write good criteria for a product that you do not understand. When an agent builds most of it, you lose track of what the product really does. Addy says it simply: "You can only really be accountable for what you can explain." The guide is a plain-language map of the product. It shows what works, what is half-built, what is only a mock, and what can hurt you in production. Read it, understand the product, and then decide what must never break.

Neither document replaces careful reading where it matters. They give you a way to know what you ship when you cannot read all of it.

## Install

The skill is the folder [`skills/product-handbook`](skills/product-handbook). It contains `SKILL.md` and two templates. Use one of these methods.

### Ask your agent

Paste this message into your agent:

```
Install the product-handbook skill from https://github.com/Abusadat18/product-handbook.
Copy the skills/product-handbook folder, with SKILL.md and the templates folder,
into the user-level skills folder that you read skills from, so that the skill
works in every project. If you do not know that folder, ask me. Then confirm
that the skill is available.
```

The agent finds the correct skills folder for itself and copies the files. Start a new session after the install, because most agents load skills when a session starts.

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
