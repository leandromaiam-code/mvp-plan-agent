---
name: especificacao-de-produto
description: Use quando a pessoa quiser transformar uma ideia de produto digital (app, site, sistema, SaaS, automação) numa especificação técnica pronta para o Claude Code construir. Frases que disparam: "especificação do produto", "descrever meu produto", "quero tirar minha ideia de app do papel", "quero criar um MVP", "escopo do MVP", "documento de requisitos", "PRD", "o que o Claude precisa saber para construir", "começar meu produto do zero". Use também quando a pessoa quiser planejar um produto novo antes de começar o código. Não use para planejar uma funcionalidade num projeto que já existe.
---

# Especificação de produto

Transforma uma ideia em uma especificação clara, que qualquer pessoa entende e que o Claude Code consegue seguir para construir o produto em etapas.

A pessoa pode ser leiga. Fale simples, sem jargão; quando um termo técnico for inevitável, explique em uma linha.

## Como conduzir

1. **Peça a ideia em uma frase.** "Em uma frase: o que o seu produto faz e para quem?"
2. **Faça as perguntas por blocos**, no máximo 3 perguntas por vez, na ordem abaixo.
   - Os blocos 1, 4 e 5 são obrigatórios. Nos outros, proponha você uma resposta com base no que já ouviu e peça só o ok.
   - Se a pessoa não souber, sugira uma resposta razoável e pergunte se pode seguir com ela. Nunca trave a conversa por falta de resposta.
   - A pessoa pode dizer "pula" a qualquer momento. Nos blocos 1, 4 e 5, sugira uma resposta e peça o ok; o item só vai para "Perguntas em aberto" se ela recusar a sugestão. Nos outros blocos, o item pulado vai direto para "Perguntas em aberto".
3. **Anote só o que a pessoa disse ou aprovou.** Não invente números, nomes, preços ou integrações.
4. **Gere o arquivo** `docs/ESPECIFICACAO.md`, lendo o arquivo `modelo-especificacao.md`, que fica na mesma pasta deste SKILL.md, e preenchendo todas as seções. Monte a seção 11 conforme "Roadmap em etapas" abaixo, com entregas específicas deste produto.
   - Antes de gravar, diga qual é a pasta atual e pergunte se é a pasta do projeto. Se a pessoa ainda não tiver uma, sugira criar uma pasta com o nome do produto e salvar lá.
   - Crie a pasta `docs/` se não existir.
   - Se `docs/ESPECIFICACAO.md` já existir, leia o arquivo e pergunte se a pessoa quer atualizá-lo (registrando a mudança no Histórico de decisões) ou começar outro. Nunca sobrescreva sem perguntar.
5. **Mostre um resumo** de 5 a 8 linhas e pergunte se quer ajustar algo antes de começar a construir.

## Blocos de perguntas

**1. Problema e público**
- Quem tem o problema? (seja específico: "donos de pet shop pequenos", não "empresas")
- Qual é a dor hoje e como essa pessoa resolve sem o seu produto?
- O que muda na vida dela quando o produto funciona?

**2. Premissas** (o que você acredita ser verdade e ainda precisa provar)
- Por que essa pessoa usaria ou pagaria?
- Como ela vai conhecer o produto?
- Como o produto ganha dinheiro? (assinatura, por uso, gratuito com plano pago, venda única)
- Para cada premissa: como dá para testar rápido e barato?

**3. Regras que não podem ser quebradas**
São limites que valem para qualquer versão do produto. Proponha as que se aplicam ao produto, cada uma explicada em linguagem simples, e peça o ok. Exemplos:
- Nada é enviado ao cliente final (e-mail, mensagem, cobrança) sem a confirmação de uma pessoa.
- Cada cliente só vê os próprios dados.
- Nenhum dado é apagado de verdade; só marcado como removido, para poder recuperar.
- Senhas e chaves de acesso nunca ficam escritas no código.
- Valores em dinheiro são guardados sem arredondamento (em centavos), para a conta nunca errar.
- Tudo o que o usuário digita é conferido antes de ser gravado.

**4. MVP (a menor versão que já resolve o problema)**
- Qual é a única coisa que o produto precisa fazer bem na primeira versão?
- O que fica de fora, de propósito, para depois?
- Como você vai saber que o MVP funcionou? (um número: "10 pessoas usando por 2 semanas")

**5. Funcionalidades e telas**
- Qual é o passo a passo do usuário, do primeiro acesso até o resultado?
- Quais telas isso exige? (ex.: cadastro, painel, formulário, relatório, configurações)
- Quais tipos de usuário existem e o que cada um pode fazer? (ex.: dono, funcionário, cliente)

**6. Dados**
- Quais informações o produto guarda? (ex.: clientes, pedidos, agendamentos)
- Alguma é sensível? (documento, saúde, cartão, endereço)

**7. Integrações**
- Precisa conversar com algum serviço? (pagamento, e-mail, WhatsApp, calendário, planilha, IA)
- Para cada uma: é essencial no MVP ou pode vir depois?

**8. Tecnologia** (só se a pessoa tiver preferência; senão, sugira algo popular e simples e explique em uma linha)
- Diga onde o produto vai rodar e quais contas a pessoa vai precisar criar (ex.: hospedagem, banco de dados), com custo estimado ou "grátis no início".

## Roadmap em etapas

Quebre a construção em etapas pequenas, cada uma com entrega que se pode testar:

- **Etapa 0 — Fundação:** projeto criado, login (se o produto tiver contas de usuário), banco de dados (se guardar informações), regras que não podem ser quebradas já no código.
- **Etapa 1 — Núcleo do MVP:** a única coisa que precisa funcionar bem.
- **Etapa 2 — Completar o MVP:** telas e funções restantes do escopo.
- **Etapa 3 — Pronto para usuários reais:** integrações essenciais, erros tratados, textos revisados e o produto publicado num endereço que outras pessoas acessam (se for web ou app).
- **Depois do MVP:** o que ficou de fora de propósito.

Cada etapa lista: o que entrega, como testar e o que não faz.

## Regras desta skill

- Nada de exemplo tirado de empresa ou produto real; use exemplos neutros.
- Não decida pela pessoa o que é escolha de negócio (preço, público, nome). Sugira e peça o ok.
- A especificação é um documento vivo: quando algo mudar, atualize o arquivo e registre a mudança em "Histórico de decisões".
- Ao terminar, ofereça: "Quer que eu comece a construir a Etapa 0 seguindo esta especificação?"
