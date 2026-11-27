---
name: product-handbook
description: Create or update two local HTML documents for any project — a product guide (what the product does, who uses it, how the parts fit, feature status, risks) and a test criteria register (plain-language criteria that people own and that tests are written from). Works at any stage — idea, early build, mid-development, near launch, or in production — and refreshes existing documents without losing human-written criteria. Also adds criteria and writes tests from them. Use when the user asks for a product guide, developer onboarding guide, handbook, test requirements, test criteria, or "docs so people understand the product".
---

# Product Handbook

This skill makes and maintains two documents for a project:

1. **Product guide** (`product-guide.html`). It explains the product to people: what it does, who uses it, how the parts work together, what is built, and what is missing. People read it to understand the product, then they give instructions to an AI assistant. It contains no file names, no code, no database tables, and no config keys.
2. **Test criteria** (`test-criteria.html`). People write plain-language criteria for the behaviour that production needs. The AI assistant writes tests from those criteria. Its purpose is to stop tests that only pass. They must prove real behaviour.

Templates: `templates/product-guide.html` and `templates/test-criteria.html` (in this skill's folder). Copy a template, then fill it. Keep the CSS and the structure.

## Modes

Find the mode from the request and from the files that exist.

| The user wants | Mode |
|---|---|
| New documents, and none exist | **Create** |
| Documents exist, and the product changed | **Refresh** |
| "Add this criterion …" or a list of criteria | **Add criteria** |
| "Write tests for …" or "cover the criteria" | **Write tests** |

## Step 1: Find the location

1. Look for existing documents first. Search for `product-guide.html`, `test-criteria.html`, and older names such as `developer-guide.html` or `test-requirements.html`. If you find them, use their folder and their file names, and go to Refresh mode. Do not rename them, because other people and documents link to them. If an old document uses a different structure, move its content into the template structure, and keep every criterion that a person wrote.
2. For a new single repository, use `docs/handbook/`.
3. For a workspace with many repositories, ask the user which repository holds the documents. Suggest the main backend or the repository with the most docs.
4. Make sure that no web server or build serves the folder. Check `public/`, `static/`, `wwwroot/`, and the frontend build input. Never put the files in a served folder.

## Step 2: Find the project stage

Look at the evidence. Do not ask the user if the evidence is clear.

| Stage | Evidence | Effect on the guide |
|---|---|---|
| **Idea** | No code, or only a scaffold. Specs, notes or a description from the user. | Describe the intended product. Mark every feature `Planned`. Add many open questions. The guide is short. |
| **Early build** | Some features work. Many screens or modules are empty. | Mark each feature from the code. Keep the planned features in the guide, so that people see the full product. |
| **Mid-development** | Most main features exist. Some are partial or mock. | Verify each feature in the code. Use all four status labels. Add the risks that you find. |
| **Near launch or production** | Deploy pipelines, production config, real users or data. | Add "How we ship", risks for security, reliability and money, and an operations view. Treat the risks as the most important section. |

At the Idea stage, if the user gave no description, ask a short set of questions in one message: what the product is, who uses it, the main features, the markets, and how it earns money. Then write the guide from the answers.

## Step 3: Collect the facts

- **Trust order:** working code first, then recent commits, then the user's words, then design documents. Old design documents often describe a different plan. When a document and the code disagree, the code describes the current product. Record the disagreement as a risk only when it can mislead people.
- **Large codebases:** if your agent can start subagents, start them in parallel, one for each area (for example auth and roles, each main feature area, billing, integrations, deploy). Ask each one for product facts: what a user can do, the rules that change behaviour, the status, and the gaps. Tell them that file names are only for their own verification and do not go in the report.
- For each feature, find:
  - What the user can do, in user words.
  - The rules that a product person must know. For example limits, legal rules, or a choice that prevents a disaster. Include the reason when it is not obvious.
  - The status: `Built` (works from screen to data), `Partial` (some parts work; say which are missing), `Planned` (a design only), or `Mock` (a screen with fixed sample data).
  - What is missing.
- Check claims about the status. A screen that exists is not proof that a feature works. Look for the backend, the stored data, and the calls to the outside provider.

## Step 4: Write or refresh the product guide

Use the outline in the template. Remove the sections that do not apply, and add sections for the project's own feature areas. Keep this order: purpose → people → system → data and access → features → money → reliability features → how we ship → status table → risks → open questions → glossary.

Content rules:

- **No implementation detail.** No file paths, class or function names, endpoints, table names, config keys, code samples, or library versions. Name products and providers (for example "Amazon SES", "Stripe") because people need them. Name the main technology of each part in one phrase at most.
- **Explain the why.** A good line is "A CSV import does not start automations. This prevents a large import from sending thousands of emails by mistake." It is not "Imports skip trigger X."
- **Write for a product person who will prompt an AI.** Tell the reader early that the AI assistant in the repository can find the code details.
- **Numbers that change behaviour stay.** For example limits, windows and thresholds. Internal numbers do not stay, for example cache times or batch sizes, unless users notice them.
- **No secret values.** Write about a leaked secret as a risk, in general words. Never give the value or the location.
- **Size target:** about 25 to 45 KB of HTML for a large product, and less for a small one. If the guide grows past this, cut detail, not features.
- **Language:** by default, use ASD-STE100 Simplified Technical English: short sentences, active voice, one term for one meaning, and imperative instructions. If the project instructions or the user set a different writing style, use that style. Keep product names and quoted messages as they are.
- **Dates:** set "Last updated" to today. In Refresh mode, also update the status table, and remove text that is no longer true.

## Step 5: Write or refresh the test criteria register

- **Create mode:** copy the template. Make one area for each feature area in the guide, with short area codes (for example `AUTH`, `CRM`, `PAY`). Leave the tables empty with "No criteria yet." unless the user asks for suggestions.
- **Suggestions:** when the user asks for them, or at the Idea or Early build stage when the register is empty, you can add suggested criteria with the status `Proposed`. Suggest the criteria that protect production: data separation, money, unwanted messages, access rules, and recovery after a failure. Never mark your own suggestion `To do`. Only a person can accept it.
- **Refresh mode:** never change, renumber or delete a criterion that a person wrote. You can add new areas, and you can add `Proposed` criteria. If a criterion no longer matches the product, do not edit it. Tell the user, and suggest a change.
- **IDs:** `<AREA>-<NNN>`, numbered in sequence in each area from 001. Never use an ID again. A removed criterion keeps its line, with the status `Removed`.

## Mode: Add criteria

1. Rewrite each criterion that the user gives into one of these forms:
   - When …, then ….
   - … must never ….
   - … must be true, also when ….
2. Keep the user's meaning. Make it testable: a stranger must be able to say "pass" or "fail". If a criterion is vague (for example "the inbox must be fast"), ask for a number, or suggest one and mark it clearly.
3. Use the priority that the user gives. If there is none, use P1. Use P0 for data leaks between customers, money errors, unwanted messages to customers, and outages.
4. Add the criterion to the correct area with the next ID and the status `To do`.
5. Show the user the final wording of each line.

## Mode: Write tests

Follow the rules in section 2 of the register. The most important rules:

1. Write tests only for criteria with the status `To do` or `Tested`. Never write a test for a `Proposed` criterion.
2. Put the criterion ID in the test name.
3. Test the criterion as written, not the current behaviour of the code.
4. Prove that the test can fail. Break the behaviour for a short time, run the test, see it fail, and then restore the code.
5. When a test fails because the code is wrong, fix the code, or report the defect to the user. Never weaken the test.
6. Use a real database with two customers for data separation, real balances and history for money, and the real response format for outside providers.
7. Set the status to `Tested` in the register in the same change.

## Step 6: Connect the documents to the project instructions

A skill starts only when a request matches its description. A request such as "fix the resend bug" does not mention documents, so the guide goes out of date. The project instruction file is loaded in every session, so put the update rule there.

Do this step in Create and Refresh mode.

1. Find the project instruction files at the repository root, for example `AGENTS.md`, `CLAUDE.md`, `.claude/CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md` and the files in `.cursor/rules/`. In a workspace with many repositories, also look at the workspace root.
2. Look for a block between `<!-- product-handbook:start -->` and `<!-- product-handbook:end -->`.
   - If the block exists, replace it with the current block. Do not add a second block.
   - If the block does not exist, show the block to the user and ask before you add it. The instruction file belongs to the team.
3. Add the block to each instruction file that exists. If no instruction file exists, ask the user before you create one. Suggest `AGENTS.md`, because many agents read it. If the user uses Claude Code, suggest `CLAUDE.md`.
4. Use the real paths of the two documents in the block, relative to the location of the instruction file.

The block:

```markdown
<!-- product-handbook:start -->
## Product handbook
- Product guide: <path>/product-guide.html
- Test criteria: <path>/test-criteria.html
- When a change adds, removes or changes what users can do, update the product
  guide in the same change: the section of that feature and the status table.
  Use the product-handbook skill. Do not update it for refactors, styling or
  internal fixes.
- Write tests only from criteria with the status To do or Tested in the test
  criteria document. Put the criterion ID in the test name. Never weaken a test
  to make it pass.
- Never change, renumber or delete a criterion that a person wrote.
- Keep both documents local. Do not serve or publish them.
<!-- product-handbook:end -->
```

Do not change any other text in the instruction file.

## Finish

- Do not commit or push unless the user asks.
- Tell the user if you added or replaced the instruction block, and in which files.
- Report: the mode, the stage that you found, where the files are, what changed, and what the user must decide (open questions, proposed criteria to accept, mismatches between criteria and the product).
- Tell the user to open the files in a browser from the disk.
