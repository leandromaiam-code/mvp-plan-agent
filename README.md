# Especificação de produto — skill do Claude Code

Transforma a sua ideia de produto digital (app, site, sistema, automação) em uma especificação clara, pronta para o Claude Code construir etapa por etapa.

O Claude faz perguntas curtas sobre o problema, o público, o MVP, as telas e os dados, e gera o arquivo `docs/ESPECIFICACAO.md` no seu projeto.

## Como usar

1. Baixe este repositório (botão verde **Code** → **Download ZIP**), descompacte e copie a pasta `especificacao-de-produto` (com o `SKILL.md` e o `modelo-especificacao.md`) para:
   - `~/.claude/skills/` para usar em qualquer projeto (no Windows: `C:\Users\<seu usuário>\.claude\skills\`; crie a pasta se não existir); ou
   - `.claude/skills/` dentro da pasta do seu projeto, para usar só nele.
2. Abra o Claude Code na pasta do projeto.
3. Peça, por exemplo: *"Quero criar um app de agendamento para estúdios de pilates. Me ajuda a fazer a especificação do produto?"*
   Ou chame direto: `/especificacao-de-produto`.
4. Responda às perguntas. Se não souber alguma, diga "pula". No final você terá `docs/ESPECIFICACAO.md`, pronto para pedir: *"Construa a Etapa 0 seguindo a especificação."*
