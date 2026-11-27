# mvp-plan-agent — a Claude Code skill

Turns your digital product idea (app, website, system, automation) into a clear specification, ready for Claude Code to build stage by stage. Works in English and Portuguese.

Claude asks short questions about the problem, the audience, the MVP, the screens and the data, and writes `docs/SPEC.md` in your project (or `docs/ESPECIFICACAO.md` if you're talking in Portuguese).

> 🇧🇷 Em português: transforma sua ideia de produto digital numa especificação clara, que o Claude Code segue para construir em etapas. Instruções abaixo, em "Como usar".

**Requirements:** Claude Code installed and signed in.

## How to use

1. Download and unzip the package (on GitHub: green **Code** button → **Download ZIP**), then copy the `mvp-plan-agent` folder (with `SKILL.md` and both templates) to:
   - `~/.claude/skills/` to use it in any project (on Windows: `C:\Users\<your user>\.claude\skills\`; create the folder if it doesn't exist); or
   - `.claude/skills/` inside your project folder, to use it only there.

   On Mac, the `.claude` folder is hidden: in Finder press `Cmd+Shift+.` to show it, or run `mkdir -p ~/.claude/skills` in Terminal.
2. Open Claude Code in your project folder (if it was already open, close it and open it again).
3. Ask, for example: *"I want to build a booking app for pilates studios. Can you help me write the product spec?"*
   Or call it directly: `/mvp-plan-agent`.
4. Answer the questions. If you don't know one, say "skip". At the end you'll have `docs/SPEC.md`, ready to ask: *"Build Stage 0 following the spec."*

## Como usar (português)

**Requisito:** Claude Code instalado e com login feito.

1. Baixe e descompacte o pacote (no GitHub: botão verde **Code** → **Download ZIP**) e copie a pasta `mvp-plan-agent` (com o `SKILL.md` e os dois modelos) para:
   - `~/.claude/skills/` para usar em qualquer projeto (no Windows: `C:\Users\<seu usuário>\.claude\skills\`; crie a pasta se não existir); ou
   - `.claude/skills/` dentro da pasta do seu projeto, para usar só nele.

   No Mac a pasta `.claude` fica oculta: no Finder aperte `Cmd+Shift+.` para mostrá-la, ou rode `mkdir -p ~/.claude/skills` no Terminal.
2. Abra o Claude Code na pasta do projeto (se já estava aberto, feche e abra de novo).
3. Peça, por exemplo: *"Quero criar um app de agendamento para estúdios de pilates. Me ajuda a fazer a especificação do produto?"*
   Ou chame direto: `/mvp-plan-agent`.
4. Responda às perguntas. Se não souber alguma, diga "pula". No final você terá `docs/ESPECIFICACAO.md`, pronto para pedir: *"Construa a Etapa 0 seguindo a especificação."*

## License

You may use this skill, including in your own or your company's commercial projects, and modify it for your own use. You may not resell, sublicense, redistribute or publish it, original or modified, alone or in a bundle, in any marketplace or repository. The documents you generate with it are yours. Provided as is, without warranty. Full terms in [LICENSE](LICENSE).

**Licença (resumo em português):** você pode usar a skill, inclusive em projetos comerciais seus ou da sua empresa, e modificá-la para uso próprio. Não pode revender, sublicenciar, redistribuir nem publicar a skill (original ou modificada), sozinha ou em pacote, em nenhum marketplace ou repositório. Os documentos que você gerar com ela são seus. Sem garantia. Termos completos (em inglês) em [LICENSE](LICENSE).

## Support / Suporte

Questions or problems: leandro@veriddan.com

Dúvidas ou problemas: leandro@veriddan.com
