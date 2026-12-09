---
title: "Skills do Claude funcionam no ChatGPT e no Codex?"
description: "Veja como reutilizar uma skill do Claude no ChatGPT e no Codex, com um SKILL.md pronto para copiar e exemplos do que precisa de adaptação."
category: "Tutoriais"
date: 2026-12-08
readingTime: "6 min"
image: "./images/skills-claude-chatgpt-codex.webp"
imageAlt: "Arquivo SKILL.md iluminado em primeiro plano, ligado a três notebooks em uma mesa escura"
---

**Sim, você pode reaproveitar uma skill do Claude no Codex e, quando o recurso estiver disponível no seu workspace, no ChatGPT.** O arquivo `SKILL.md` segue o padrão aberto Agent Skills. Uma skill que só organiza texto, como a que vamos criar aqui, pode levar as mesmas instruções para os três. Se ela roda comandos, consulta o GitHub ou usa recursos exclusivos do Claude Code, a migração também precisa cuidar dessas dependências. [Especificação Agent Skills](https://agentskills.io/specification) · [Skills no Claude Code](https://code.claude.com/docs/en/skills) · [Skills no ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## O que são as skills do Claude?

Imagine que, a cada release, você cola as notas da equipe e pede a mesma coisa. Agrupe as novidades, separe as correções e escreva em português claro. Uma skill guarda esse procedimento em uma pasta. Quando você pede um changelog, o agente usa a descrição para identificar a skill e lê as instruções para executar a tarefa. Você também pode selecionar a skill explicitamente.

O arquivo principal se chama `SKILL.md`. No topo, `name` identifica a skill e `description` explica quando ela deve ser usada. O restante do arquivo descreve o que fazer. A pasta também pode incluir referências, modelos e scripts. Um changelog simples cabe em um arquivo. Se a equipe tiver um modelo próprio, ele pode acompanhar a skill na mesma pasta. [Guia de criação de skills](https://learn.chatgpt.com/docs/build-skills)

![Pasta aberta com um arquivo SKILL.md e dois cartões que representam arquivos de apoio](./images/skills-claude-chatgpt-codex-estrutura.webp)

## Crie uma skill de changelog no Claude Code

Na raiz do projeto, crie o arquivo `.claude/skills/changelog-release/SKILL.md` e copie o conteúdo abaixo. O nome declarado no arquivo é o mesmo da pasta. [Guia do Claude Code](https://code.claude.com/docs/en/skills)

```markdown
---
name: changelog-release
description: Organiza notas de release enviadas pelo usuário em um changelog em português do Brasil.
---

# Escrever um changelog

Use as notas de release que o usuário enviar na conversa ou em um arquivo
indicado por ele. Se as notas estiverem faltando, peça que o usuário as envie.

Agrupe as mudanças nas seções Novidades, Melhorias e Correções, nessa ordem.
Omita as seções vazias. Escreva um item por mudança e descreva o que mudou
para quem usa o produto.

Preserve nomes de recursos e versões informadas nas notas. Quando uma nota
for ambígua, sinalize a dúvida em uma seção Pontos a confirmar.

Entregue o changelog em Markdown.
```

No Claude Code, digite `/changelog-release` e envie as notas do exemplo abaixo. No Codex e no ChatGPT, use o mesmo texto depois de selecionar a skill. Assim, dá para ver se as instruções foram aplicadas com a mesma entrada.

```text
Crie um changelog a partir destas notas de release:

- Agora é possível exportar relatórios em CSV.
- O painel de pedidos abre mais rápido.
- Corrigimos um erro ao aplicar cupons no celular.
```

O resultado esperado tem um item em cada seção. A exportação fica em **Novidades**, o desempenho em **Melhorias** e os cupons em **Correções**. Como as notas não trazem um número de versão, confira se a resposta deixou esse dado de fora.

## Como usar a mesma skill no Codex

Copie a pasta inteira de `.claude/skills/changelog-release/` para `.agents/skills/changelog-release/`, na raiz do projeto. Se a skill tiver modelos ou referências, mantenha a estrutura interna da pasta para preservar os caminhos relativos. Na CLI do Codex ou na extensão da IDE, digite `$` e selecione `changelog-release` para rodar o exemplo. [Locais de skills e formas de ativação no Codex](https://learn.chatgpt.com/docs/build-skills)

Se você já tem várias skills no Claude Code, o importador é outro caminho. No app desktop do ChatGPT, abra **Configurações → Importar** e selecione **Claude Code**. Na CLI do Codex, use `/import` em uma sessão ociosa e escolha o que levar. Depois, revise as permissões e as conexões que a skill usa. [Guia de importação da OpenAI](https://learn.chatgpt.com/docs/import)

![Dois notebooks exibindo fluxos parecidos, com um arquivo SKILL.md entre eles](./images/skills-claude-chatgpt-codex-migracao.webp)

## Como usar uma skill do Claude no ChatGPT

Abra **Plugins → Skills → Add → Upload from your computer** no ChatGPT e envie a skill se o upload estiver habilitado. Para o exemplo de um único arquivo, também dá para usar **Create with editor** e recriar a skill com o conteúdo do `SKILL.md`. Depois de instalar, digite `@` no chat, selecione a skill e envie as notas de release. [Central de Ajuda do ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Guia de ativação de skills](https://learn.chatgpt.com/docs/build-skills)

Se a aba **Skills** não aparecer, confira o workspace selecionado. A OpenAI lista usuários elegíveis dos planos Business, Enterprise, Healthcare e Edu, sujeitos às configurações do workspace e à disponibilidade do produto. Se a aba aparecer sem a opção de upload, confira as permissões do workspace. Para usar o procedimento em uma conversa avulsa, você pode colar as instruções do arquivo diretamente no chat. [Disponibilidade e permissões de skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## O que precisa de adaptação ao migrar uma skill?

| O que a skill usa | O que conferir ao migrar |
| --- | --- |
| Instruções, exemplos e modelos | Preserve o conteúdo e confira se o agente consegue abrir os arquivos referenciados. |
| Scripts em Python ou Node.js | Confira se o destino tem o runtime, as bibliotecas, os arquivos de entrada e as permissões necessárias. |
| GitHub, conectores ou servidores MCP | Configure e autorize a conexão no destino. Confira se a ferramenta exigida pela skill está disponível. |
| Sintaxe específica do Claude Code | Adapte a execução de comandos e as configurações próprias do Claude Code para a ferramenta de destino. |

Veja o caso da skill `pr-summary`, que já apareceu aqui no blog. Ela usa a sintaxe `!` do Claude Code para executar `gh pr diff` e inserir o resultado nas instruções antes de o agente gerar o resumo. Ao migrar, você pode preservar a lógica de resumo e trocar a coleta automática por uma entrada explícita. A instrução passa a ser: “Use o diff anexado ou colado na conversa. Resuma as principais mudanças em até três tópicos e sinalize riscos observáveis. Se o diff estiver faltando, peça que o usuário o envie.” [Exemplo de skill no blog](/claude-code-recursos-ocultos/) · [Injeção de contexto no Claude Code](https://code.claude.com/docs/en/skills#inject-dynamic-context)

## Dúvidas frequentes

### Preciso reescrever o SKILL.md para o Codex?

Para uma skill de instruções como a de changelog, você pode usar o mesmo arquivo. Copie a pasta, selecione a skill no Codex e repita o exemplo. Se a skill original chama um comando, teste também a etapa em que ele precisa rodar. [Guia de skills da OpenAI](https://learn.chatgpt.com/docs/build-skills)

### Tenho um ZIP do Claude. Posso usar no Codex?

No Claude pela web, as skills personalizadas são enviadas como ZIP. Para instalar manualmente no Codex, extraia o ZIP e coloque a pasta que contém o `SKILL.md` dentro de `.agents/skills/`. Confira se o arquivo ficou direto na pasta da skill e se os arquivos de apoio vieram junto. [Skills no Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Skills locais no Codex](https://learn.chatgpt.com/docs/build-skills)

### Como saber se a skill continua funcionando depois da migração?

Selecione explicitamente a skill e repita o pedido com a mesma entrada. Compare a estrutura da resposta e as etapas que a skill deveria seguir. Depois, tente um pedido parecido sem selecionar a skill para conferir se a descrição ajuda o agente a escolher o fluxo por conta própria. No exemplo do changelog, um segundo teste é enviar só uma correção e verificar se as duas seções vazias somem. [Ativação explícita e automática de skills](https://learn.chatgpt.com/docs/build-skills)
