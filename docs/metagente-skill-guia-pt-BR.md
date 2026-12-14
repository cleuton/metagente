# Skill Metagente para o Claude Code: guia de uso

Este guia mostra como instalar a skill `metagente` no Claude Code, como criar um projeto Metagente com o
GitHub Spec Kit e como ir da especificação até o código rodando.

A skill ensina ao Claude Code a linguagem Metagente 0.1.5. Sem ela, o modelo não conhece a linguagem e
inventa sintaxe. Com ela, o Claude Code escreve arquivos `.ag` e `metagente.toml`, confere cada um com
`metagente check` e corrige até não haver problemas.

## 1. O que vem na skill

Os arquivos da skill ficam no repositório do Metagente, na pasta `docs/skill-claude/metagente`. Atenção: a
skill está um nível abaixo de `docs/skill-claude`. A pasta a instalar é a `metagente`, a que contém o
`SKILL.md`.

```text
docs/skill-claude/
└── metagente/
    ├── SKILL.md                 regras, resumo da linguagem, o que não existe, fluxo de trabalho
    ├── references/
    │   ├── syntax.md            referência oficial da linguagem (cópia de docs/syntax.md)
    │   ├── config.md            todas as seções do metagente.toml
    │   └── interop.md           link, remote, serve, MCP, https e tokens
    └── examples/
        ├── hello.ag             o menor agente
        ├── notes.ag             file, state, clock, if, for
        ├── team.ag              dois agentes ligados por link
        ├── web.ag               http
        ├── thinker.ag           think e modelos nomeados (using)
        ├── remote.ag            agentes remotos (A2A)
        ├── mcp-tool.ag          ferramenta MCP que já existe
        ├── metagente.toml       configuração dos exemplos
        └── README.md            o que cada exemplo mostra e como foi verificado
```

Três regras da skill valem para qualquer projeto:

1. Todo `.ag` passa por `metagente check` antes de ser dado como pronto.

2. O Claude Code não escreve código em outra linguagem, nem cria servidor MCP, script ou wrapper, a não
   ser que você peça esse arquivo pelo nome.

3. Quando um requisito não cabe na linguagem, ele para e pergunta, em vez de contornar.

## 2. Pré-requisitos

| Ferramenta | Para quê | Como conferir |
|------------|----------|---------------|
| Metagente 0.1.5 | Conferir e rodar os agentes | `metagente --version` |
| Claude Code | Gerar o código | `claude --version` |
| uv | Instalar o Spec Kit | `uv --version` |
| git | O Spec Kit trabalha com branches | `git --version` |
| Chave de modelo | Só para agentes que usam `think` | `echo $ANTHROPIC_API_KEY` |

O binário `metagente` precisa estar no PATH. A skill manda o Claude Code rodar `metagente check`, e sem
o binário ele não tem como conferir o que escreveu.

## 3. Instalar a skill no Claude Code

Instalar é copiar a pasta `docs/skill-claude/metagente` do repositório do Metagente para a pasta de skills do
Claude Code. Não há mais nada a configurar.

Se ainda não tem o repositório:

```bash
git clone https://github.com/cleuton/metagente.git
```

Há dois lugares para instalar. Nos comandos abaixo, copie a pasta `metagente` de dentro, e não a
`skill-claude`. A pasta instalada se chama `metagente`, que é o nome da skill.

**Pessoal**, vale para todos os seus projetos:

```bash
mkdir -p ~/.claude/skills
cp -r metagente/docs/skill-claude/metagente ~/.claude/skills/metagente
```

**No projeto**, vale para quem trabalhar naquele repositório e vai junto no git. Rode dentro da pasta do
seu projeto, trocando o caminho pelo lugar onde o repositório do Metagente foi clonado:

```bash
mkdir -p .claude/skills
cp -r /caminho/para/metagente/docs/skill-claude/metagente .claude/skills/metagente
```

No Windows (PowerShell):

```powershell
Copy-Item -Recurse metagente\docs\skill-claude\metagente "$HOME\.claude\skills\metagente"
```

Confira a instalação:

```bash
ls ~/.claude/skills/metagente      # ou .claude/skills/metagente
# SKILL.md  examples  references
```

O arquivo `SKILL.md` precisa ficar direto dentro de `skills/metagente/`, e não uma pasta abaixo.

Abra o Claude Code, digite `/` e procure `metagente` na lista. A skill também é carregada sozinha quando
a tarefa cita Metagente, um arquivo `.ag` ou o comando `metagente`.

Para atualizar, traga a versão nova do repositório, apague a pasta instalada e copie de novo:

```bash
cd metagente && git pull && cd ..
rm -rf ~/.claude/skills/metagente
cp -r metagente/docs/skill-claude/metagente ~/.claude/skills/metagente
```

## 4. Criar o projeto com o GitHub Spec Kit

Instale o CLI do Spec Kit uma vez:

```bash
uv tool install specify-cli
```

Crie o projeto já configurado para o Claude Code:

```bash
specify init meu-projeto --integration claude
cd meu-projeto
```

Em versões antigas do CLI a opção se chama `--ai claude`. Para usar uma pasta que já existe, entre nela e
rode `specify init --here --integration claude`.

Copie a skill para dentro do projeto, **depois** do `init`, porque ele também escreve em `.claude/`.
Se a skill já está instalada em `~/.claude/skills`, este passo é opcional:

```bash
mkdir -p .claude/skills
cp -r /caminho/para/metagente/docs/skill-claude/metagente .claude/skills/metagente
```

Guarde o ponto de partida no git. Se o Claude Code gerar algo que você não quer, dá para voltar:

```bash
git add -A
git commit -m "Spec Kit e skill metagente"
```

## 5. Da especificação ao código

Abra o Claude Code na pasta do projeto:

```bash
export ANTHROPIC_API_KEY=...       # só se os agentes usarem think
claude
```

Dentro da sessão, digite `/speckit` para ver os comandos que a sua versão instalou. A ordem é sempre a
mesma: constitution, specify, clarify, plan, tasks, analyze, implement.

### 5.1 Constitution: as regras do projeto

É o passo mais importante. A fase de planejamento escolhe a tecnologia, e sem uma regra clara o Claude
Code pode escolher Python ou TypeScript. Use este texto como está:

```text
/speckit.constitution

1. Linguagem única. Todo o código deste projeto é Metagente 0.1.5: arquivos .ag e um
   metagente.toml. Nenhum outro tipo de arquivo de código pode existir no repositório.

2. Proibido outras linguagens. É proibido criar, gerar ou sugerir código em Python,
   TypeScript, JavaScript, Go, Java, Rust, shell ou qualquer outra linguagem. Isso vale
   para ferramentas, servidores MCP, scripts de teste, scripts de build, validadores,
   wrappers e exemplos. Não existem exceções.

3. Só ferramentas que já existem. Os agentes usam apenas as ferramentas embutidas do
   Metagente (file, http, state, clock, env), o think, e outros agentes Metagente por
   link ou remote. É proibido declarar `tool ... from mcp`.

4. Sem contornar. Se um requisito não puder ser atendido com o item 3, pare e me
   pergunte. As únicas saídas aceitas são: mudar o requisito, ou deixar o think resolver.
   Nunca crie uma ferramenta para preencher a lacuna.

5. Um agente, um trabalho. Cada agente fica em seu próprio arquivo .ag, tem um único
   objetivo e pode ser executado sozinho com `metagente run`.

6. Configuração fora dos agentes. Modelo, nomes de variáveis de chave, endereços e
   limites de tempo ficam só no metagente.toml. Nenhuma chave é escrita em arquivo.

7. Verificação. Um .ag só está pronto quando `metagente check` responde "No problems
   found". Os testes são comandos `metagente check` e `metagente run` documentados no
   README, executados à mão. Não existem arquivos de teste.

8. Skill. Siga a skill metagente para a sintaxe. Onde a skill e o `metagente check`
   discordarem, vale o `metagente check`.
```

Se o seu projeto precisar de um servidor MCP que já existe, troque o item 3 e cite o servidor pelo nome.

### 5.2 Specify: o que o sistema faz

Descreva o que os agentes fazem e por quê, sem falar de tecnologia. Exemplo completo, um revisor de
README com quatro agentes:

```text
/speckit.specify

Revisor de README: uma equipe de quatro agentes que avalia o README de um projeto e
entrega um relatório de melhorias.

Por quê: mantenedores de projetos open source não têm um leitor de primeira viagem à
disposição. Quero uma revisão rápida e repetível, do ponto de vista de quem nunca viu
o projeto.

Quem usa: o mantenedor, pelo terminal. O README a revisar fica dentro da pasta do projeto.

Os agentes:
- Leitor: recebe o caminho de um arquivo e devolve o texto. Se o texto estiver vazio,
  para com uma mensagem que cita o arquivo.
- Crítico: recebe o texto de um README e o avalia como um visitante novato, em cinco
  critérios fixos, nesta ordem:
  1. Em 10 segundos dá para entender o que o projeto faz?
  2. Os passos de instalação estão completos e na ordem certa?
  3. Existe um exemplo mínimo que funciona copiando e colando?
  4. Está claro para quem o projeto serve e para quem não serve?
  5. Está claro como pedir ajuda ou contribuir?
  Responde com cinco linhas, uma por critério: bom, regular ou fraco, e uma frase que
  justifica.
- Editor: recebe o texto e a avaliação e escreve no máximo cinco sugestões, da mais
  importante para a menos importante. Cada sugestão diz onde mexer, o texto pronto para
  colar e o porquê em uma frase. Sem conselho genérico.
- Coordenador: recebe o caminho do README, chama o Leitor, o Crítico e o Editor nessa
  ordem, monta o relatório, grava em REVISAO.md e responde com um resumo de três linhas
  e o nome do arquivo gravado.

Regras:
- Todo o projeto é Metagente puro: só arquivos .ag e metagente.toml. É proibido código
  em Python ou em qualquer outra linguagem, e é proibido criar ferramentas ou servidores MCP.
- O README original nunca é alterado.
- O único arquivo gravado é REVISAO.md, na pasta do projeto, e só no fim, depois que os
  três agentes responderam. Se qualquer um falhar, nada é gravado.
- O relatório tem três partes, nesta ordem: avaliação, sugestões, data e hora.
- O relatório sai no mesmo idioma do README.
- Cada agente pode ser chamado sozinho.
- Quando um arquivo não existe ou um agente falha, a mensagem de erro do próprio
  Metagente é suficiente. Não é preciso tratar nem traduzir erros.

Critérios de aceite, todos verificados à mão pelo terminal:
- Com um README sem seção de instalação, o critério 2 sai como "fraco" e a primeira
  sugestão trata disso.
- Com um caminho inexistente, a mensagem cita o caminho e REVISAO.md não é criado.
- Com um arquivo vazio, o Leitor para e REVISAO.md não é criado.
- Rodar duas vezes substitui o REVISAO.md.

Fora do escopo: reescrever o README, ler arquivos fora da pasta do projeto, notas
numéricas, contagens, abrir issues, interface web, testes automatizados.
```

### 5.3 Como escrever uma spec que cabe no Metagente

O Metagente 0.1.5 é pequeno de propósito. Uma spec que pede o que a linguagem não faz é o que leva o
gerador a criar ferramentas por fora. Antes de rodar o `specify`, confira:

| A spec pede | O Metagente 0.1.5 | Escreva assim |
|-------------|-------------------|---------------|
| Somar, contar, calcular médias | Não tem aritmética | Notas em palavras (bom, regular, fraco), ou deixe o `think` estimar |
| Montar uma lista aos poucos | Não acrescenta itens a listas | Quantidade fixa de itens, ou texto acumulado |
| Tratar um erro e continuar | Erros não são capturados | "A mensagem do Metagente é suficiente" |
| Ler arquivos de qualquer lugar | `tool file` só lê dentro da pasta do projeto | "O arquivo fica na pasta do projeto" |
| Lembrar entre execuções | `tool state` vive só enquanto o processo roda | Grave em arquivo, ou sirva o agente com `metagente serve` |
| Listar uma pasta, ler PDF, consultar banco | Não há ferramenta embutida | Tire do escopo, ou autorize um servidor MCP existente na constitution |
| Testes automatizados | Não há framework de testes | "Verificado à mão com `metagente check` e `metagente run`" |

### 5.4 Clarify, plan, tasks e analyze

```text
/speckit.clarify
```

Responda às perguntas. Se alguma sugerir uma ferramenta externa, responda que não.

```text
/speckit.plan Metagente 0.1.5 puro, conforme a constitution. Quatro arquivos .ag ligados
por link e um metagente.toml.
```

Leia o plano antes de seguir. Ele deve listar só arquivos `.ag`, o `metagente.toml` e um README. Se
aparecer qualquer outra linguagem, corrija ali, antes de gerar tarefas.

```text
/speckit.tasks
```

Cada tarefa que cria ou altera um `.ag` deve terminar com `metagente check`. Se não terminar, peça:
"acrescente `metagente check` como critério de pronto em toda tarefa que toca um arquivo .ag".

```text
/speckit.analyze
```

Confere se spec, plano e tarefas dizem a mesma coisa e respeitam a constitution.

### 5.5 Implement: gerar o código

```text
/speckit.implement
```

O Claude Code escreve os agentes, roda `metagente check` em cada um e corrige o que o `check` apontar.
As mensagens do Metagente dizem a linha, o problema e a correção, e é isso que permite o ciclo fechar
sozinho.

## 6. Conferir e rodar o resultado

Confira você mesmo, na pasta do projeto:

```bash
ls                                  # só .ag, metagente.toml, README e as pastas do Spec Kit
metagente check coordenador.ag      # No problems found
```

Rode:

```bash
cp /caminho/do/README.md alvo.md    # o arquivo precisa estar dentro da pasta do projeto
metagente run coordenador.ag review path=alvo.md
cat REVISAO.md
```

Cada agente sozinho:

```bash
metagente run leitor.ag read path=alvo.md
metagente run critico.ag judge text="# Meu projeto ..."
```

Os nomes das mensagens (`review`, `read`, `judge`) são os que o Claude Code escolheu. Eles aparecem nas
linhas `accepts` de cada arquivo e no README gerado.

Passe pelos critérios de aceite da spec, um por um, e só então faça o commit:

```bash
git add -A
git commit -m "Revisor de README em Metagente"
```

## 7. Problemas comuns

**O Claude Code criou um arquivo em Python ou outra linguagem.** A constitution não proibiu, ou a spec
pediu algo que a linguagem não faz (veja a tabela da seção 5.3). Dentro do Claude Code:

```text
Apague todo código que não seja .ag ou metagente.toml e as tarefas que o criaram.
Liste quais requisitos da spec levaram você a escrever essa ferramenta, sem implementar nada.
```

Ajuste a spec no requisito que ele apontar e rode o fluxo de novo a partir do `plan`.

**A skill não foi usada.** Confira se a pasta `docs/skill-claude/metagente` foi copiada para
`.claude/skills/metagente/` ou `~/.claude/skills/metagente/` e se `SKILL.md` está direto dentro dela. Cite Metagente na constitution e
no plano: é isso que faz a skill ser carregada.

**`metagente: command not found`.** O binário não está no PATH. O Claude Code não consegue conferir o
código e deve avisar. Instale o Metagente ou informe o caminho do binário.

**`I did not expect within here`.** O `within N seconds` foi escrito na linha `tool ... from mcp`. Na
0.1.5 ele só é aceito no fim de uma chamada: `x.acao chave: valor within 60 seconds`.

**`... is outside the folder this agent may use`.** O agente tentou ler ou gravar fora da pasta do
projeto. Copie o arquivo para dentro, ou declare a pasta: `tool file "dados/"`.

**`there is no parameter called ...`** ou o modelo errado foi usado. O `metagente` procura o
`metagente.toml` na pasta onde foi iniciado, e nas pastas acima. Rode a partir da pasta do projeto.

**`the language model could not answer: the variable ... is not set`.** Exporte no terminal a variável
de chave citada no `metagente.toml`.

## 8. Resumo dos comandos

```bash
# uma vez
git clone https://github.com/cleuton/metagente.git
mkdir -p ~/.claude/skills
cp -r metagente/docs/skill-claude/metagente ~/.claude/skills/metagente
uv tool install specify-cli

# por projeto
specify init meu-projeto --integration claude
cd meu-projeto
mkdir -p .claude/skills                                                    # opcional: skill dentro do projeto
cp -r /caminho/para/metagente/docs/skill-claude/metagente .claude/skills/metagente
git add -A && git commit -m "Spec Kit e skill metagente"
export ANTHROPIC_API_KEY=...
claude
```

```text
/speckit.constitution   regras: só Metagente, nenhuma outra linguagem
/speckit.specify        o que os agentes fazem e por quê
/speckit.clarify        tirar dúvidas
/speckit.plan           Metagente 0.1.5 puro, um .ag por agente
/speckit.tasks          tarefas, cada uma terminando em metagente check
/speckit.analyze        conferir a coerência
/speckit.implement      gerar o código
```

```bash
metagente check coordenador.ag
metagente run coordenador.ag review path=alvo.md
```
