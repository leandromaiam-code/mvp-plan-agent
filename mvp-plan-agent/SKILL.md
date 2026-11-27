---
name: mvp-plan-agent
description: Use when someone wants to turn a digital product idea (app, website, system, SaaS, automation) into a clear specification that Claude Code can build from. Works in English and Portuguese. Trigger phrases (English) "product spec", "describe my product", "turn my app idea into reality", "I want to build an MVP", "MVP scope", "requirements document", "PRD", "what does Claude need to know to build this", "start my product from scratch". Trigger phrases (Portuguese) "especificação do produto", "descrever meu produto", "quero tirar minha ideia de app do papel", "quero criar um MVP", "escopo do MVP", "documento de requisitos", "o que o Claude precisa saber para construir", "começar meu produto do zero". Also use when someone wants to plan a new product before writing code. Do not use to plan a feature in an existing project.
---

# mvp-plan-agent

Turns an idea into a clear specification that anyone can understand and that Claude Code can follow to build the product step by step.

The person may not be technical. Speak plainly, no jargon; when a technical term is unavoidable, explain it in one line.

## Language

- Talk and write the spec in the language the person writes in: English or Portuguese.
- If you can't tell (for example, the first message is only `/mvp-plan-agent`), ask once: "English or Portuguese? / Inglês ou português?" If they write in another language, ask once which of the two they prefer.
- Keep that language for the whole conversation and the file. If they switch language midway, follow them and confirm the file language before saving.
- English: use `spec-template.md` and write `docs/SPEC.md`.
- Portuguese: use `modelo-especificacao.md` and write `docs/ESPECIFICACAO.md`.
- Both templates are in the same folder as this SKILL.md. The question blocks below are written in English; in Portuguese, ask them naturally in Portuguese, never as a literal translation.
- Section names in Portuguese: Open questions = "Perguntas em aberto", Decision log = "Histórico de decisões", Non-negotiable rules = "Regras que não podem ser quebradas", Roadmap = "Roadmap".

## How to run it

1. **Get the idea in one sentence.** If the person already described it, restate it in one sentence and ask for the OK; otherwise ask: "In one sentence: what does your product do, and for whom?"
2. **Ask the questions in blocks**, in the order below, at most 3 questions at a time (split a block if it has more).
   - Blocks 1, 4 and 5 must be asked. In the others, propose an answer based on what you've heard so far and just ask for the OK.
   - If the person doesn't know or says "skip" ("pula"), suggest a reasonable answer and ask for the OK. If they turn it down, the item goes to "Open questions". Never stall the conversation.
3. **Write down only what the person said or approved**, including suggestions they accepted. Never add numbers, names, prices or integrations they haven't seen and approved. Cost estimates are allowed only in Technology, marked as estimates.
4. **Write the file** by reading the template for the chosen language and filling in every section. If a section has nothing, write "None for now" ("Nada por enquanto"). Build the Roadmap section from "Roadmap in stages" below, with deliverables specific to this product.
   - Before saving, say what the current folder is and ask if it's the project folder. If they don't have one yet, suggest creating a folder named after the product and saving there.
   - Create the `docs/` folder if it doesn't exist.
   - If the spec file already exists, read it and ask whether they want to update it (recording the change in the Decision log) or start a new one. Never overwrite without asking.
5. **Show a summary** of 5 to 8 lines and ask if they want to adjust anything before building starts.
6. **Offer to link the spec**, so future Claude Code sessions find it: ask if you can add one line to the project's `CLAUDE.md` (create it if missing): "Product spec: docs/SPEC.md — follow its Roadmap one stage at a time." (Portuguese: "Especificação do produto: docs/ESPECIFICACAO.md — siga o Roadmap uma etapa por vez.") Only with their OK.

## Question blocks

**1. Problem and audience**
- Who has the problem? (be specific: "owners of small pet shops", not "businesses")
- What's the pain today, and how do they handle it without your product?
- What changes in their life when the product works?

**2. Assumptions** (what you believe is true and still need to prove)
- Why would this person use it or pay for it?
- How will they find out about the product?
- How does the product make money? (subscription, pay per use, free with a paid plan, one-time purchase)
- For each assumption: how can you test it quickly and cheaply?

**3. Non-negotiable rules**
These are limits that hold for any version of the product. Propose the ones that apply, each explained in plain language, and ask for the OK. Examples:
- Nothing is sent to the end customer (email, message, charge) without a person confirming it.
- Each customer only sees their own data.
- Deleting something first marks it as removed, so it can be recovered; it's only erased for good when the owner of the data asks for it.
- Passwords and access keys are never written in the code.
- Money amounts are stored without rounding (in cents), so the math is never wrong.
- Everything the user types is checked before it's saved.

**4. MVP (the smallest version that already solves the problem)**
- What is the one thing the product must do well in the first version?
- What is left out, on purpose, for later?
- How will you know the MVP worked? (a number: "10 people using it for 2 weeks")

**5. Features and screens**
- What are the user's steps, from first visit to result?
- Which screens does that need? (e.g. sign-up, dashboard, form, report, settings)
- What kinds of users are there, and what can each one do? (e.g. owner, staff, customer)

**6. Data**
- What information does the product store? (e.g. customers, orders, appointments)
- Is any of it sensitive? (ID documents, health, card, address)

**7. Integrations**
- Does it need to talk to any service? (payments, email, WhatsApp, calendar, spreadsheet, AI)
- For each one: essential for the MVP, or can it come later?

**8. Technology**
- Do you already have a preference for technology or a place to run it? If not, suggest one popular, simple option, explain it in one line, and ask for the OK.
- Say where it will run and which accounts the person will need to create (e.g. hosting, database), with an estimated cost or "free to start".

## Roadmap in stages

Break the build into small stages, each with a deliverable that can be tested:

- **Stage 0 — Foundation:** project created, login (if the product has user accounts), database (if it stores information), and the non-negotiable rules already built in.
- **Stage 1 — MVP core:** the one thing that must work well.
- **Stage 2 — Complete the MVP:** the remaining screens and features in scope.
- **Stage 3 — Ready for real users:** essential integrations, errors handled, copy reviewed, and the product published at an address other people can open (if it's web or an app).
- **After the MVP:** what was left out on purpose.

Each stage lists: what it delivers, how to test it, and what it doesn't do.

In Portuguese, the stages are: Etapa 0 — Fundação, Etapa 1 — Núcleo do MVP, Etapa 2 — Completar o MVP, Etapa 3 — Pronto para usuários reais, Depois do MVP.

## Rules for this skill

- No examples taken from real companies or products; use neutral examples.
- Don't decide business choices for the person (price, audience, name). Suggest and ask for the OK.
- The spec is a living document: when something changes, update the file and record the change in the Decision log.
- When done, offer: "Want me to start building Stage 0 following this spec?" (in Portuguese: "Quer que eu comece a construir a Etapa 0 seguindo esta especificação?")
