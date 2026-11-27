# mvp-plan-agent — a Claude Code skill

Turns your digital product idea (app, website, system, automation) into a clear specification, ready for Claude Code to build stage by stage. Works in English and Portuguese.

Claude asks short questions about the problem, the audience, the MVP, the screens and the data, and writes `docs/SPEC.md` in your project (or `docs/ESPECIFICACAO.md` if you're talking in Portuguese).

## How to use

1. Download this repository (green **Code** button → **Download ZIP**), unzip it, and copy the `mvp-plan-agent` folder (with `SKILL.md` and both templates) to:
   - `~/.claude/skills/` to use it in any project (on Windows: `C:\Users\<your user>\.claude\skills\`; create the folder if it doesn't exist); or
   - `.claude/skills/` inside your project folder, to use it only there.
2. Open Claude Code in your project folder.
3. Ask, for example: *"I want to build a booking app for pilates studios. Can you help me write the product spec?"*
   Or call it directly: `/mvp-plan-agent`.
4. Answer the questions. If you don't know one, say "skip". At the end you'll have `docs/SPEC.md`, ready to ask: *"Build Stage 0 following the spec."*

## Como usar (português)

1. Baixe este repositório (botão verde **Code** → **Download ZIP**), descompacte e copie a pasta `mvp-plan-agent` (com o `SKILL.md` e os dois modelos) para:
   - `~/.claude/skills/` para usar em qualquer projeto (no Windows: `C:\Users\<seu usuário>\.claude\skills\`; crie a pasta se não existir); ou
   - `.claude/skills/` dentro da pasta do seu projeto, para usar só nele.
2. Abra o Claude Code na pasta do projeto.
3. Peça, por exemplo: *"Quero criar um app de agendamento para estúdios de pilates. Me ajuda a fazer a especificação do produto?"*
   Ou chame direto: `/mvp-plan-agent`.
4. Responda às perguntas. Se não souber alguma, diga "pula". No final você terá `docs/ESPECIFICACAO.md`, pronto para pedir: *"Construa a Etapa 0 seguindo a especificação."*
