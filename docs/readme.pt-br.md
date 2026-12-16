<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-light.svg" alt="As logos do Taiga e do Model Context Protocol" width="325">
  </picture>
</p>

<h1 align="center">Servidor MCP do Taiga</h1>

<p align="center">
  <a href="https://github.com/CamposCodes/taiga-r2da-mcp/actions/workflows/ci.yml"><img src="https://github.com/CamposCodes/taiga-r2da-mcp/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.npmjs.com/package/@campos-codes/taiga-r2da-mcp"><img src="https://img.shields.io/npm/v/%40campos-codes%2Ftaiga-r2da-mcp.svg" alt="npm"></a>
  <a href="https://www.npmjs.com/package/@campos-codes/taiga-r2da-mcp"><img src="https://img.shields.io/npm/dm/%40campos-codes%2Ftaiga-r2da-mcp.svg" alt="downloads no npm"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg" alt="Licença: MIT"></a>
  <a href="../package.json"><img src="https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg" alt="Node 20+"></a>
</p>

<p align="center"><a href="readme.md">English</a></p>

Servidor do [Model Context Protocol](https://modelcontextprotocol.io) que liga ferramentas de IA a uma instalação
do [Taiga](https://taiga.io) 6. Com ele, o Claude Code, o Claude Desktop, o Codex ou qualquer cliente MCP lê
projetos, sprints, histórias de usuário, tarefas, problemas, épicos e os anexos deles em nome de quem fez o login, e
responde perguntas como "o que está aberto na sprint atual?" ou "quais tarefas estão sem responsável?".

Por padrão o servidor **só lê**: toda chamada ao Taiga é um `GET`. Iniciado com `TAIGA_WRITE=1` ele também cria,
edita e move histórias de usuário, tarefas e problemas, anexa arquivos a eles, cria e edita épicos e põe histórias
neles, cria e altera sprints e escreve páginas da wiki. Ele só exclui quando `TAIGA_DELETE=1` também está
definida, e mesmo assim em duas chamadas: a primeira só mostra o que seria excluído.

Este arquivo está todo em português, com a lista de tools e os diagramas. A documentação detalhada, em `docs/`,
está em inglês.

## Recursos

- **32 tools**: 16 de leitura, 13 de escrita, 3 de exclusão.
- **Somente leitura por padrão**: escrever e excluir são duas chaves separadas, as duas desligadas.
- **Nomes, não ids**: o modelo diz `"In progress"` ou um nome de usuário, e o servidor encontra o id.
- **Respostas curtas**: uma linha de resumo por item, com paginação, para um quadro de centenas de itens caber
  no contexto.
- **Funciona com login único (SSO)**: usa o token de sessão do navegador, então não precisa de senha do Taiga.
- **Segue as permissões do Taiga**: quando o papel do usuário não permite criar, alterar ou excluir um item,
  nada é enviado e o modelo é informado do que esse papel pode fazer no lugar.
- **Pergunta antes de excluir**: o item é mostrado primeiro e, onde o cliente consegue levar uma pergunta até
  você, o próprio servidor pergunta.
- **Pequeno**: um arquivo de código e duas dependências, `@modelcontextprotocol/server` e `zod`.
- **Nada a compilar**: vem do npm, e o `npx` o baixa quando o cliente o inicia.

## Requisitos

- Node.js 20 ou mais novo. Prefira o 22 ou o 24: o Node 20 chegou ao fim de vida em 2026-04-30
  ([calendário de versões](https://github.com/nodejs/Release/blob/main/schedule.json)), e a documentação dele ainda marca como experimental o `fetch`, que
  leva toda chamada ao Taiga.
- Uma instalação do Taiga 6 em que você consiga entrar, acessada por `https://`.
- Um cliente MCP: Claude Code, Claude Desktop, Codex, VS Code, Cursor, ou qualquer outro que inicie um servidor por stdio.

## Instalação

O servidor é o pacote npm [`@campos-codes/taiga-r2da-mcp`](https://www.npmjs.com/package/@campos-codes/taiga-r2da-mcp). Não é preciso clonar nem
compilar nada: o seu cliente MCP o inicia com `npx`, que baixa o pacote na primeira vez, e você informa o
endereço do seu Taiga e o seu token. Três passos.

### 1. Pegue um token

Entre no seu Taiga pelo navegador, abra as ferramentas de desenvolvedor (F12), vá em **Application**, **Local
Storage**, o endereço do seu Taiga, e copie o valor da chave `token`. O token é a sua sessão: guarde-o na
configuração do seu cliente e em nenhum outro lugar.

### 2. Adicione o servidor ao seu cliente

Escolha o seu cliente abaixo. Todo bloco é o mesmo servidor com as mesmas duas variáveis, `TAIGA_URL` e
`TAIGA_TOKEN`; o servidor é somente leitura até você acrescentar as chaves de [Configuração](#configuração).

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --env TAIGA_URL=https://taiga.example.com --env "TAIGA_TOKEN=<YOUR_TOKEN>" --transport stdio --scope local taiga -- npx -y @campos-codes/taiga-r2da-mcp@latest
```

Escopos, como trocar um token vencido e como ligar a escrita: [docs/clients/claude-code.md](clients/claude-code.md)
(em inglês).

</details>

<details>
<summary><b>Claude Desktop</b></summary>

Coloque a [configuração padrão](#configuração-padrão) em `claude_desktop_config.json` e abra o Claude Desktop de
novo. Onde fica o arquivo e como conferir que o servidor subiu: [docs/clients/claude-desktop.md](clients/claude-desktop.md)
(em inglês).

O Claude Desktop também aceita o servidor como extensão, um arquivo `.mcpb` que você gera a partir deste
repositório com `npm run pack:mcpb`. Ela ainda não foi instalada em um Claude Desktop real: veja
[Install as an extension](clients/claude-desktop.md#install-as-an-extension).

</details>

<details>
<summary><b>Codex</b> (CLI, extensão de IDE, aplicativo)</summary>

```bash
codex mcp add taiga --env TAIGA_URL=https://taiga.example.com --env "TAIGA_TOKEN=<YOUR_TOKEN>" -- npx -y @campos-codes/taiga-r2da-mcp@latest
```

Ou, em `~/.codex/config.toml`:

```toml
[mcp_servers.taiga]
command = "npx"
args = ["-y", "@campos-codes/taiga-r2da-mcp@latest"]
env = { TAIGA_URL = "https://taiga.example.com", TAIGA_TOKEN = "<YOUR_TOKEN>" }
```

Modos de aprovação e limites de tempo que importam para este servidor: [docs/clients/codex.md](clients/codex.md)
(em inglês).

</details>

<details>
<summary><b>Cursor</b></summary>

[![Instalar no Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=taiga&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBjYW1wb3MtY29kZXMvdGFpZ2EtcjJkYS1tY3BAbGF0ZXN0Il0sImVudiI6eyJUQUlHQV9VUkwiOiJodHRwczovL3RhaWdhLmV4YW1wbGUuY29tIiwiVEFJR0FfVE9LRU4iOiI8WU9VUl9UT0tFTj4ifX0%3D)

O botão adiciona o servidor com as duas variáveis como marcadores: abra a configuração que o Cursor mostra e
coloque o seu endereço e o seu token no lugar delas. Para fazer à mão, coloque a
[configuração padrão](#configuração-padrão) em `~/.cursor/mcp.json`, o arquivo que a documentação do Cursor
indica "for tools available everywhere", e não no `.cursor/mcp.json` de um projeto, que vai para o repositório. O
Cursor preenche `${env:NAME}` com o ambiente em que foi iniciado, então `"TAIGA_TOKEN": "${env:TAIGA_TOKEN}"`
deixa o token fora do arquivo.

A documentação também diz: "Cursor asks for approval before using MCP tools by default." Fonte:
[Model Context Protocol in Cursor](https://cursor.com/docs/context/mcp), lida em 2026-10-13. Este projeto não
testou o servidor, nem o botão, no Cursor `[não verificado]`.

</details>

<details>
<summary><b>VS Code</b> (GitHub Copilot)</summary>

[![Instalar no VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=taiga&inputs=%5B%7B%22type%22%3A%22promptString%22%2C%22id%22%3A%22taiga-token%22%2C%22description%22%3A%22Taiga%20token%22%2C%22password%22%3Atrue%7D%5D&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40campos-codes%2Ftaiga-r2da-mcp%40latest%22%5D%2C%22env%22%3A%7B%22TAIGA_URL%22%3A%22https%3A%2F%2Ftaiga.example.com%22%2C%22TAIGA_TOKEN%22%3A%22%24%7Binput%3Ataiga-token%7D%22%7D%7D)

O botão abre o VS Code com a configuração abaixo, que pede o token quando o servidor inicia pela primeira vez.
Troque `TAIGA_URL` pelo endereço do seu Taiga. Para fazer à mão, rode o comando **MCP: Open User Configuration**
e acrescente isto: o VS Code guarda os servidores na chave `servers`, e não em `mcpServers`.

```json
{
  "inputs": [
    { "type": "promptString", "id": "taiga-token", "description": "Taiga token", "password": true }
  ],
  "servers": {
    "taiga": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@campos-codes/taiga-r2da-mcp@latest"],
      "env": {
        "TAIGA_URL": "https://taiga.example.com",
        "TAIGA_TOKEN": "${input:taiga-token}"
      }
    }
  }
}
```

A entrada em `inputs` faz o VS Code pedir o token e deixá-lo fora do arquivo: a documentação diz, sobre um valor
assim, que ele "is then securely stored for subsequent use". Use a configuração do seu perfil de usuário, e não o
`.vscode/mcp.json` de um projeto, que vai para o repositório. Fonte:
[MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration), lida em
2026-10-13. Este projeto não testou o servidor, nem o botão, no VS Code `[não verificado]`.

</details>

<details>
<summary><b>Qualquer outro cliente</b></summary>

Um cliente que inicia um servidor MCP por stdio precisa de três coisas: o comando, `npx`; os argumentos dele,
`-y` e `@campos-codes/taiga-r2da-mcp@latest`; e as variáveis de [Configuração](#configuração) no ambiente do
servidor. A maioria dos clientes lê a [configuração padrão](#configuração-padrão) como está.

</details>

<details>
<summary><b>Windows</b></summary>

O que este projeto testou no Windows 11, com Node 24 e npm 11:

- O Claude Code 2.1.296 inicia o servidor com o comando acima, como está, e também pelo nome `taiga-mcp` depois
  de `npm install -g`.
- Um programa que inicia o `npx` sem shell não o encontra ali (`spawn npx ENOENT`), porque no Windows o `npx`
  é um arquivo `.cmd`. Se o seu cliente disser isso, informe `cmd` como comando e `/c`, `npx`, `-y` e
  `@campos-codes/taiga-r2da-mcp@latest` como argumentos: iniciado assim, o servidor respondeu.
- O Claude Desktop e o Codex não foram testados no Windows `[não verificado]`. A página da documentação do MCP
  que [o guia do Claude Desktop](clients/claude-desktop.md) segue traz `"command": "npx"` também para o Windows.

</details>

#### Configuração padrão

A maioria dos clientes lê um objeto `mcpServers` e aceita isto como está:

```json
{
  "mcpServers": {
    "taiga": {
      "command": "npx",
      "args": ["-y", "@campos-codes/taiga-r2da-mcp@latest"],
      "env": {
        "TAIGA_URL": "https://taiga.example.com",
        "TAIGA_TOKEN": "<YOUR_TOKEN>"
      }
    }
  }
}
```

#### Antes de começar

- Nunca rode `npx taiga-mcp`: esse é outro pacote do npm, de outra pessoa. O nome deste pacote é
  `@campos-codes/taiga-r2da-mcp`; `taiga-mcp` é só o comando que ele instala.
- Quando o cliente disser que o servidor não iniciou, rode à mão, num terminal, o comando `npx` da sua
  configuração, com as mesmas variáveis (`TAIGA_URL` e `TAIGA_TOKEN`, e as outras que você definiu). O servidor
  imprime ali o motivo de ter parado. O token fica então no shell daquele terminal: não cole essa linha em chat
  nem em issue.
- Não faça commit do token na configuração do cliente. No `.mcp.json` do Claude Code, escreva
  `"TAIGA_TOKEN": "${TAIGA_TOKEN}"` ([como](clients/claude-code.md#scope)); no VS Code, use uma entrada em
  `inputs` com `"password": true`, como no bloco do VS Code acima.

### 3. Pergunte

"Quais projetos eu tenho no Taiga?" Não é preciso citar o nome de uma tool. Mais pedidos em [Exemplos](#exemplos).

### Outras formas de instalar

- **Instalado uma vez, com npm.** `npm install -g @campos-codes/taiga-r2da-mcp` põe o comando `taiga-mcp` na
  máquina, e o cliente roda esse nome no lugar de `npx -y @campos-codes/taiga-r2da-mcp@latest`: na configuração
  padrão, `"command": "taiga-mcp"` e sem `args`; no Claude Code, termine o comando com `-- taiga-mcp`. Atualize
  com `npm install -g @campos-codes/taiga-r2da-mcp@latest` e remova com `npm uninstall -g @campos-codes/taiga-r2da-mcp`.
  Com `npx` não há nada a atualizar nem a remover: `@latest` é a versão mais nova publicada, e o servidor vai
  embora quando você o tira do cliente.
- **Uma versão, até você escolher outra.** Os comandos desta página terminam em `@latest`, como fazem os READMEs
  de outros servidores MCP. Para decidir você mesmo quando mudar, escreva a versão no lugar,
  `@campos-codes/taiga-r2da-mcp@0.4.0`, onde quer que o nome do pacote apareça.
- **Dois servidores, um para ler e outro para escrever.** Registre o servidor duas vezes no cliente, com dois
  nomes: um como está, que só lê, e outro com `TAIGA_WRITE=1` (e `TAIGA_DELETE=1` também, se quiser). Deixe o
  segundo desligado no cliente e ligue só quando precisar escrever. Um exemplo para o Claude Code está em
  [Turn writing on](clients/claude-code.md#turn-writing-on).
- **A partir do código.** Compile o servidor e informe ao cliente `node` como comando e o caminho absoluto de
  `dist/index.js` como argumento, no lugar de `npx`, `-y` e do nome do pacote:

  ```bash
  git clone https://github.com/CamposCodes/taiga-r2da-mcp.git taiga-mcp
  cd taiga-mcp
  npm ci
  npm run build
  ```

Só o nome do pacote é comprido: o comando que ele instala é `taiga-mcp`, e o servidor se identifica como
`taiga-mcp`.

## Configuração

| Variável | Obrigatória | Para que serve |
| --- | --- | --- |
| `TAIGA_URL` | sim | Endereço do Taiga, com ou sem `/api/v1` no fim. Precisa começar com `https://`: só esta máquina (`localhost`, `127.0.0.1`, `[::1]`) pode ser acessada por `http://`. Um endereço com usuário, senha, consulta (`?`) ou fragmento (`#`) é recusado. Para o taiga.io use `https://api.taiga.io`: `https://tree.taiga.io` também funciona, e a API é chamada em `api.taiga.io` |
| `TAIGA_WEB_URL` | não | Endereço que as pessoas abrem no navegador, quando não é o `TAIGA_URL`: os campos `url` de itens, sprints e páginas da wiki o usam. O token nunca vai para ele. Sem ela, o site é o `TAIGA_URL`, ou `https://tree.taiga.io` no taiga.io |
| `TAIGA_TOKEN` | sim | Token de sessão do Taiga 6, copiado do navegador |
| `TAIGA_WRITE` | não | `1` ou `true` registra as 13 tools de escrita. Qualquer outro valor (`yes`, `on`, `TRUE`, `0`), ou a falta dela, deixa o servidor somente leitura |
| `TAIGA_DELETE` | não | `1` ou `true` registra as 3 tools de exclusão. Precisa de `TAIGA_WRITE` também ligada: sem ela o servidor não inicia |
| `TAIGA_WRITE_PROJECTS` | não | Slugs (ou ids) dos únicos projetos onde escrever e excluir é permitido, separados por vírgula. Uma escrita em outro projeto é recusada antes de qualquer mudança ser enviada |
| `TAIGA_UPLOAD_DIRS` | não | As únicas pastas de onde `taiga_attachments_add` pode enviar arquivos, separadas por `;` no Windows e `:` nos outros sistemas. Links são seguidos antes da conferência |

O servidor lê essas variáveis do próprio ambiente e de nenhum outro lugar. O arquivo
[`.env.example`](../.env.example) lista todas elas.

O diagrama mostra quais tools existem para cada ajuste das duas chaves.

```mermaid
flowchart TD
    start(["O cliente inicia o servidor"])
    read["16 tools de leitura: sempre presentes"]
    w{"TAIGA_WRITE é 1 ou true?"}
    write["13 tools de escrita: criar, editar, mover, anexar, épicos, sprints, wiki"]
    d{"TAIGA_DELETE é 1 ou true?"}
    del["3 tools de exclusão: mostram antes, perguntam, depois excluem"]
    ro(["Somente leitura: todo pedido ao Taiga é um GET"])
    rw(["Lê e escreve, não exclui nada"])
    all(["Lê, escreve e exclui"])
    start --> read
    read --> w
    w -->|"não"| ro
    w -->|"sim"| write
    write --> d
    d -->|"não"| rw
    d -->|"sim"| del
    del --> all
```

O token expira depois de um tempo definido pelo seu Taiga. Quando isso acontece, as tools respondem
`Taiga refused the token: it expired or is wrong.` e você copia um novo. O servidor não renova o token.

## Tools

A lista abaixo é escrita por `npm run docs:tools` a partir do que o servidor responde a `tools/list`, e o
`npm test` falha quando as duas divergem. Os textos são a tradução dos que o servidor entrega ao modelo, que estão
em inglês. Exemplos de chamada, exemplos de resposta e erros de cada tool estão em
[docs/tools.md](tools.md).

<!-- tools:start: escrito por "npm run docs:tools", não edite à mão -->

<details>
<summary><b>Tools de leitura: 16, sempre registradas</b></summary>

- **taiga_me**
  - Título: Usuário atual
  - Descrição: O usuário do Taiga em nome de quem este servidor lê.
  - Parâmetros: nenhum
  - Somente leitura: **true**
- **taiga_projects_list**
  - Título: Listar projetos
  - Descrição: Projetos de que o usuário atual participa.
  - Parâmetros: nenhum
  - Somente leitura: **true**
- **taiga_projects_get**
  - Título: Detalhes do projeto
  - Descrição: Um projeto com os status de histórias de usuário (as colunas do kanban), tarefas, problemas e épicos, seus membros, sprints e os valores aceitos para pontos e para tipo, severidade e prioridade de problema, e o que o usuário atual pode fazer nele (myPermissions): os nomes que as outras tools aceitam.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
  - Somente leitura: **true**
- **taiga_sprints_list**
  - Título: Listar sprints
  - Descrição: Sprints de um projeto com datas, histórias abertas e fechadas e pontos. Da mais nova para a mais antiga.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `closed` (boolean, opcional): true: só sprints fechadas; false: só abertas
  - Somente leitura: **true**
- **taiga_sprints_get**
  - Título: Mostrar uma sprint
  - Descrição: Uma sprint de um projeto: as datas, as contagens de histórias e tarefas, os pontos, a série diária de pontos em aberto e ideais (o burndown) e as histórias com status, bloqueio, pontos e responsável. Os pontos e a série são os que o Taiga calcula.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `sprint` (string): Nome, slug ou id da sprint, ou "current" para a sprint aberta que inclui hoje
  - Somente leitura: **true**
- **taiga_projects_timeline**
  - Título: Mostrar a atividade recente
  - Descrição: O que mudou num projeto, do mais novo para o mais antigo, por qualquer pessoa: quem, quando, qual item e quais campos mudaram (os nomes dos campos, não os valores), e o comentário se houver. A resposta traz o total, para as próximas páginas. Inclui os eventos de itens já excluídos.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `page` (integer, opcional): Número da página, 1 por padrão
    - `size` (integer, opcional): Eventos por página, padrão 20
  - Somente leitura: **true**
- **taiga_userstories_list**
  - Título: Listar histórias de usuário
  - Descrição: Histórias de usuário de um projeto, uma linha de resumo cada (sem descrição). Os filtros se combinam, como para o que está aberto numa sprint ou sem responsável. A resposta traz o total; os itens além de page * size estão nas páginas seguintes.
  - Parâmetros:
    - `project` (string, opcional): Slug ou id do projeto, como taiga_projects_list devolve (ex.: "my-project"). Sem ele, assignee "me" lista em todos os projetos
    - `status` (string, opcional): Nome do status, por exemplo "In progress" (veja taiga_projects_get)
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, "me" para o usuário atual, ou "none" (sem responsável). Uma história é achada por qualquer um dos seus responsáveis
    - `closed` (boolean, opcional): true: só em status fechado; false: só abertos
    - `sprint` (string, opcional): Nome ou id da sprint, "current" para a sprint aberta que inclui hoje, ou "backlog" para nenhuma sprint
    - `tag` (string, opcional): Só os itens que têm esta tag
    - `text` (string, opcional): Palavras a procurar no título e na descrição
    - `page` (integer, opcional): Número da página, 1 por padrão
    - `size` (integer, opcional): Itens por página, 50 por padrão
    - `modifiedSince` (string, opcional): Só os itens modificados a partir deste momento: AAAA-MM-DD ou data e hora ISO 8601
    - `createdSince` (string, opcional): Só os itens criados a partir deste momento: AAAA-MM-DD ou data e hora ISO 8601
    - `dueBefore` (string, opcional): AAAA-MM-DD: só os itens da página cujo dueDate é anterior a esse dia (o próprio dia fica de fora). Aplicado aqui, à página lida
    - `overdue` (boolean, opcional): true: só os itens da página que não estão fechados e têm dueDate anterior a hoje; false: só os que não estão atrasados. Aplicado aqui, à página lida
    - `sort` ("modified" ou "-modified" ou "created" ou "-created" ou "due" ou "-due", opcional): Ordem dos itens: "modified", "created" ou "due", com "-" na frente para os mais novos ou mais tardios primeiro. "due" ordena aqui a página lida, com os itens sem dueDate por último
  - Somente leitura: **true**
- **taiga_tasks_list**
  - Título: Listar tarefas
  - Descrição: Tarefas de um projeto, cada uma com a história de usuário a que pertence. Uma tarefa sem história pertence a uma sprint. Uma linha de resumo cada (sem descrição). A resposta traz o total; os itens além de page * size estão nas páginas seguintes.
  - Parâmetros:
    - `project` (string, opcional): Slug ou id do projeto, como taiga_projects_list devolve (ex.: "my-project"). Sem ele, assignee "me" lista em todos os projetos
    - `status` (string, opcional): Nome do status, por exemplo "In progress" (veja taiga_projects_get)
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, "me" para o usuário atual, ou "none" (sem responsável)
    - `closed` (boolean, opcional): true: só em status fechado; false: só abertos
    - `sprint` (string, opcional): Nome ou id da sprint, "current" para a sprint aberta que inclui hoje, ou "backlog" para nenhuma sprint
    - `tag` (string, opcional): Só os itens que têm esta tag
    - `text` (string, opcional): Palavras a procurar no título e na descrição
    - `page` (integer, opcional): Número da página, 1 por padrão
    - `size` (integer, opcional): Itens por página, 50 por padrão
    - `modifiedSince` (string, opcional): Só os itens modificados a partir deste momento: AAAA-MM-DD ou data e hora ISO 8601
    - `createdSince` (string, opcional): Só os itens criados a partir deste momento: AAAA-MM-DD ou data e hora ISO 8601
    - `dueBefore` (string, opcional): AAAA-MM-DD: só os itens da página cujo dueDate é anterior a esse dia (o próprio dia fica de fora). Aplicado aqui, à página lida
    - `overdue` (boolean, opcional): true: só os itens da página que não estão fechados e têm dueDate anterior a hoje; false: só os que não estão atrasados. Aplicado aqui, à página lida
    - `sort` ("modified" ou "-modified" ou "created" ou "-created" ou "due" ou "-due", opcional): Ordem dos itens: "modified", "created" ou "due", com "-" na frente para os mais novos ou mais tardios primeiro. "due" ordena aqui a página lida, com os itens sem dueDate por último
    - `userStory` (integer, opcional): Só as tarefas desta história de usuário (o número dela)
  - Somente leitura: **true**
- **taiga_issues_list**
  - Título: Listar problemas
  - Descrição: Problemas (bugs, dúvidas, melhorias) de um projeto, uma linha de resumo cada (sem descrição). A resposta traz o total; os itens além de page * size estão nas páginas seguintes.
  - Parâmetros:
    - `project` (string, opcional): Slug ou id do projeto, como taiga_projects_list devolve (ex.: "my-project"). Sem ele, assignee "me" lista em todos os projetos
    - `status` (string, opcional): Nome do status, por exemplo "In progress" (veja taiga_projects_get)
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, "me" para o usuário atual, ou "none" (sem responsável)
    - `closed` (boolean, opcional): true: só em status fechado; false: só abertos
    - `sprint` (string, opcional): Nome ou id da sprint, "current" para a sprint aberta que inclui hoje, ou "backlog" para nenhuma sprint
    - `tag` (string, opcional): Só os itens que têm esta tag
    - `text` (string, opcional): Palavras a procurar no título e na descrição
    - `page` (integer, opcional): Número da página, 1 por padrão
    - `size` (integer, opcional): Itens por página, 50 por padrão
    - `modifiedSince` (string, opcional): Só os itens modificados a partir deste momento: AAAA-MM-DD ou data e hora ISO 8601
    - `createdSince` (string, opcional): Só os itens criados a partir deste momento: AAAA-MM-DD ou data e hora ISO 8601
    - `dueBefore` (string, opcional): AAAA-MM-DD: só os itens da página cujo dueDate é anterior a esse dia (o próprio dia fica de fora). Aplicado aqui, à página lida
    - `overdue` (boolean, opcional): true: só os itens da página que não estão fechados e têm dueDate anterior a hoje; false: só os que não estão atrasados. Aplicado aqui, à página lida
    - `sort` ("modified" ou "-modified" ou "created" ou "-created" ou "due" ou "-due", opcional): Ordem dos itens: "modified", "created" ou "due", com "-" na frente para os mais novos ou mais tardios primeiro. "due" ordena aqui a página lida, com os itens sem dueDate por último
    - `issueType` (string, opcional): Nome do tipo de problema, por exemplo "Bug" (veja taiga_projects_get)
    - `severity` (string, opcional): Nome da gravidade, por exemplo "Normal" (veja taiga_projects_get)
    - `priority` (string, opcional): Nome da prioridade, por exemplo "High" (veja taiga_projects_get)
  - Somente leitura: **true**
- **taiga_epics_list**
  - Título: Listar épicos
  - Descrição: Épicos de um projeto, uma linha de resumo por épico (sem descrição), com quantas histórias cada um agrupa. A resposta traz o total; os itens depois de page * size estão nas páginas seguintes.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `status` (string, opcional): Nome do status do épico, por exemplo "New" (veja taiga_projects_get)
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, "me" para o usuário atual, ou "none" (sem responsável)
    - `closed` (boolean, opcional): true: só em status fechado; false: só abertos
    - `tag` (string, opcional): Só os itens que têm esta tag
    - `text` (string, opcional): Palavras a procurar no título e na descrição
    - `page` (integer, opcional): Número da página, 1 por padrão
    - `size` (integer, opcional): Itens por página, 50 por padrão
  - Somente leitura: **true**
- **taiga_epics_get**
  - Título: Ler um épico
  - Descrição: Um épico pelo número, com a descrição e as histórias do projeto que ele agrupa. Comentários e histórico só vêm quando pedidos em include.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número do épico (#5 é 5), como taiga_epics_list devolve
    - `include` (lista de "comments" ou "history", opcional): Seções extras a carregar
    - `commentsPage` (integer, opcional): Com comments: qual lote de comentários, do mais novo para o mais antigo, padrão 1. Cada lote tem até 20.000 caracteres
  - Somente leitura: **true**
- **taiga_items_get**
  - Título: Ler um item
  - Descrição: Um item pelo número, de qualquer tipo, com a descrição e a lista de anexos (taiga_attachments_get abre um). Uma história de usuário vem com suas tarefas. Comentários e histórico vêm só quando pedidos em include.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número da história de usuário, da tarefa ou do problema (#12 é 12)
    - `include` (lista de "comments" ou "history", opcional): Seções extras a carregar
    - `commentsPage` (integer, opcional): Com comments: qual lote de comentários, do mais novo para o mais antigo, padrão 1. Cada lote tem até 20.000 caracteres
  - Somente leitura: **true**
- **taiga_search**
  - Título: Buscar num projeto
  - Descrição: Encontra histórias de usuário, tarefas, problemas e páginas da wiki de um projeto por palavras do texto, até limit de cada tipo. totals diz quantos de cada tipo o Taiga achou; quando truncated é true, mais palavras estreitam a busca.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `text` (string): Palavras a procurar
    - `limit` (integer, opcional): Máximo de resultados de cada tipo, padrão 20
  - Somente leitura: **true**
- **taiga_wiki_list**
  - Título: Listar páginas da wiki
  - Descrição: Páginas da wiki de um projeto: o slug de cada uma, quando e por quem foi alterada pela última vez, e o tamanho do texto. Leia uma delas com taiga_wiki_get.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
  - Somente leitura: **true**
- **taiga_wiki_get**
  - Título: Ler uma página da wiki
  - Descrição: Uma página da wiki de um projeto, pelo slug, com o texto inteiro (Markdown) e a versão, que taiga_wiki_update exige.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `slug` (string): Slug da página da wiki, como taiga_wiki_list e taiga_search devolvem (ex.: "home")
  - Somente leitura: **true**
- **taiga_attachments_get**
  - Título: Abrir um anexo
  - Descrição: O conteúdo de um arquivo anexado a uma história de usuário, tarefa ou problema. Uma imagem vem como imagem e um arquivo de texto como texto. Qualquer outro tipo (PDF, planilha, ...) é gravado numa pasta temporária desta máquina e a resposta é o caminho, para ser lido com uma tool de arquivos.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número da história de usuário, da tarefa ou do problema (#12 é 12)
    - `attachment` (string): Id ou nome de arquivo do anexo, como listado por taiga_items_get
  - Somente leitura: **false**

</details>

<details>
<summary><b>Tools de escrita: 13, só com TAIGA_WRITE ligada</b></summary>

- **taiga_userstories_create**
  - Título: Criar uma história de usuário
  - Descrição: Cria uma história de usuário. Sem status, ela recebe o padrão do projeto; sem sprint, não fica em nenhuma (num kanban ela aparece na coluna do status). A resposta traz o número da história nova e o endereço dela; as tarefas entram nela com taiga_tasks_create.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `subject` (string): Título da história de usuário
    - `description` (string, opcional): Markdown
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, ou "none" para ninguém
    - `tags` (lista de string, opcional): Tags do item. Numa edição, esta lista substitui a atual
    - `dueDate` (string, opcional): AAAA-MM-DD, ou "none" para sem prazo
    - `status` (string, opcional): Nome do status da história de usuário, por exemplo "New": a coluna do kanban (veja taiga_projects_get)
    - `sprint` (string, opcional): Nome da sprint, ou "backlog" para nenhuma sprint
  - Somente leitura: **false**
- **taiga_userstories_update**
  - Título: Editar ou mover uma história de usuário
  - Descrição: Altera uma história de usuário: só os campos informados. A descrição e as tags são substituídas por inteiro e precisam da versão que taiga_items_get devolveu. Mover no kanban é informar o novo status; mover para outra sprint, ou tirar de todas com "backlog", é informar a sprint. Um comentário pode ir sozinho ou junto com as alterações.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número da história de usuário (#12 é 12)
    - `subject` (string, opcional): Novo título da história de usuário
    - `description` (string, opcional): Markdown
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, ou "none" para ninguém
    - `tags` (lista de string, opcional): Tags do item. Numa edição, esta lista substitui a atual
    - `dueDate` (string, opcional): AAAA-MM-DD, ou "none" para sem prazo
    - `status` (string, opcional): Nome do status da história de usuário, por exemplo "New": a coluna do kanban (veja taiga_projects_get)
    - `sprint` (string, opcional): Nome da sprint, ou "backlog" para nenhuma sprint
    - `blocked` (string, opcional): Por que a história de usuário está bloqueada, o que a bloqueia; "none" desbloqueia
    - `comment` (string, opcional): Comentário a deixar na história de usuário, em Markdown
    - `tagsAdd` (lista de string, opcional): Etiquetas a somar às que o item tem. Não precisa de version. Não junto com tags
    - `tagsRemove` (lista de string, opcional): Etiquetas a tirar, sem diferenciar maiúsculas. Não precisa de version. Não junto com tags
    - `version` (integer, opcional): Versão do item, como taiga_items_get devolveu. Obrigatória com description ou tags, que substituem o que existe
  - Somente leitura: **false**
  - Destrutiva: **true**
- **taiga_tasks_create**
  - Título: Criar uma tarefa
  - Descrição: Cria uma tarefa numa história de usuário ou, sem história, numa sprint: uma das duas é obrigatória. Sem status, ela recebe o padrão do projeto. A resposta traz o número da tarefa nova e o endereço dela.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `subject` (string): Título da tarefa
    - `description` (string, opcional): Markdown
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, ou "none" para ninguém
    - `tags` (lista de string, opcional): Tags do item. Numa edição, esta lista substitui a atual
    - `dueDate` (string, opcional): AAAA-MM-DD, ou "none" para sem prazo
    - `status` (string, opcional): Nome do status da tarefa, por exemplo "In progress": a coluna do quadro (veja taiga_projects_get)
    - `userStory` (integer, opcional): Número da história de usuário a que a tarefa pertence
    - `sprint` (string, opcional): Nome da sprint, para uma tarefa sem história de usuário. Uma tarefa com história fica sempre na sprint da história
  - Somente leitura: **false**
- **taiga_tasks_update**
  - Título: Editar ou mover uma tarefa
  - Descrição: Altera uma tarefa: só os campos informados. A descrição e as tags são substituídas por inteiro e precisam da versão que taiga_items_get devolveu. Mover no quadro é informar o novo status; mover para outra história ou sprint é informar essa história ou sprint. Um comentário pode ir sozinho ou junto com as alterações.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número da tarefa (#12 é 12)
    - `subject` (string, opcional): Novo título da tarefa
    - `description` (string, opcional): Markdown
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, ou "none" para ninguém
    - `tags` (lista de string, opcional): Tags do item. Numa edição, esta lista substitui a atual
    - `dueDate` (string, opcional): AAAA-MM-DD, ou "none" para sem prazo
    - `status` (string, opcional): Nome do status da tarefa, por exemplo "In progress": a coluna do quadro (veja taiga_projects_get)
    - `userStory` (integer, opcional): Número da história de usuário a que a tarefa pertence
    - `sprint` (string, opcional): Nome da sprint, para uma tarefa sem história de usuário. Uma tarefa com história fica sempre na sprint da história
    - `blocked` (string, opcional): Por que a tarefa está bloqueada, o que a bloqueia; "none" desbloqueia
    - `comment` (string, opcional): Comentário a deixar na tarefa, em Markdown
    - `tagsAdd` (lista de string, opcional): Etiquetas a somar às que o item tem. Não precisa de version. Não junto com tags
    - `tagsRemove` (lista de string, opcional): Etiquetas a tirar, sem diferenciar maiúsculas. Não precisa de version. Não junto com tags
    - `version` (integer, opcional): Versão do item, como taiga_items_get devolveu. Obrigatória com description ou tags, que substituem o que existe
  - Somente leitura: **false**
  - Destrutiva: **true**
- **taiga_issues_create**
  - Título: Criar um problema
  - Descrição: Cria um problema (um bug, uma dúvida, uma melhoria). Sem status, tipo, gravidade ou prioridade, ele recebe os padrões do projeto. A resposta traz o número do problema novo e o endereço dele.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `subject` (string): Título do problema
    - `description` (string, opcional): Markdown
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, ou "none" para ninguém
    - `tags` (lista de string, opcional): Tags do item. Numa edição, esta lista substitui a atual
    - `dueDate` (string, opcional): AAAA-MM-DD, ou "none" para sem prazo
    - `status` (string, opcional): Nome do status do problema, por exemplo "New" (veja taiga_projects_get)
    - `sprint` (string, opcional): Nome da sprint, ou "backlog" para nenhuma sprint
    - `issueType` (string, opcional): Nome do tipo de problema, por exemplo "Bug" (veja taiga_projects_get)
    - `severity` (string, opcional): Nome da gravidade, por exemplo "Normal" (veja taiga_projects_get)
    - `priority` (string, opcional): Nome da prioridade, por exemplo "High" (veja taiga_projects_get)
  - Somente leitura: **false**
- **taiga_issues_update**
  - Título: Editar ou mover um problema
  - Descrição: Altera um problema: só os campos informados. A descrição e as tags são substituídas por inteiro e precisam da versão que taiga_items_get devolveu. Mover é informar o novo status, ou a sprint para onde ele vai ("backlog" para nenhuma). Um comentário pode ir sozinho ou junto com as alterações.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número do problema (#12 é 12)
    - `subject` (string, opcional): Novo título do problema
    - `description` (string, opcional): Markdown
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, ou "none" para ninguém
    - `tags` (lista de string, opcional): Tags do item. Numa edição, esta lista substitui a atual
    - `dueDate` (string, opcional): AAAA-MM-DD, ou "none" para sem prazo
    - `status` (string, opcional): Nome do status do problema, por exemplo "New" (veja taiga_projects_get)
    - `sprint` (string, opcional): Nome da sprint, ou "backlog" para nenhuma sprint
    - `issueType` (string, opcional): Nome do tipo de problema, por exemplo "Bug" (veja taiga_projects_get)
    - `severity` (string, opcional): Nome da gravidade, por exemplo "Normal" (veja taiga_projects_get)
    - `priority` (string, opcional): Nome da prioridade, por exemplo "High" (veja taiga_projects_get)
    - `blocked` (string, opcional): Por que o problema está bloqueado, o que o bloqueia; "none" desbloqueia
    - `comment` (string, opcional): Comentário a deixar no problema, em Markdown
    - `tagsAdd` (lista de string, opcional): Etiquetas a somar às que o item tem. Não precisa de version. Não junto com tags
    - `tagsRemove` (lista de string, opcional): Etiquetas a tirar, sem diferenciar maiúsculas. Não precisa de version. Não junto com tags
    - `version` (integer, opcional): Versão do item, como taiga_items_get devolveu. Obrigatória com description ou tags, que substituem o que existe
  - Somente leitura: **false**
  - Destrutiva: **true**
- **taiga_epics_create**
  - Título: Criar um épico
  - Descrição: Cria um épico, que agrupa histórias de usuário, e põe nele as histórias informadas. Sem status, recebe o padrão do projeto. A resposta traz o número do novo épico, o endereço e as histórias.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `subject` (string): Título do épico
    - `description` (string, opcional): Markdown
    - `status` (string, opcional): Nome do status do épico, por exemplo "New" (veja taiga_projects_get)
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, ou "none" para ninguém
    - `tags` (lista de string, opcional): Tags do épico. Numa edição, esta lista substitui a atual
    - `color` (string, opcional): Cor do épico, #RRGGBB (por exemplo "#A5694F")
    - `userStories` (lista de integer, opcional): Números das histórias deste projeto a pôr no épico
  - Somente leitura: **false**
- **taiga_epics_update**
  - Título: Editar um épico
  - Descrição: Altera um épico: só os campos informados. A descrição e as tags são substituídas inteiras e exigem a versão que taiga_epics_get deu. addUserStories e removeUserStories põem histórias no épico ou as tiram dele, sem mexer nas próprias histórias. Um comentário pode ir sozinho ou com as mudanças.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número do épico (#5 é 5), como taiga_epics_list devolve
    - `subject` (string, opcional): Novo título do épico
    - `description` (string, opcional): Markdown
    - `status` (string, opcional): Nome do status do épico, por exemplo "New" (veja taiga_projects_get)
    - `assignee` (string, opcional): Nome de usuário ou nome completo de um membro, ou "none" para ninguém
    - `tags` (lista de string, opcional): Tags do épico. Numa edição, esta lista substitui a atual
    - `color` (string, opcional): Cor do épico, #RRGGBB (por exemplo "#A5694F")
    - `blocked` (string, opcional): Por que o épico está bloqueado, o que o bloqueia; "none" o desbloqueia
    - `comment` (string, opcional): Comentário a deixar no épico, em Markdown
    - `version` (integer, opcional): Versão do épico como taiga_epics_get devolveu. Obrigatória com description ou tags, que substituem o que existe
    - `addUserStories` (lista de integer, opcional): Números das histórias deste projeto a pôr no épico
    - `removeUserStories` (lista de integer, opcional): Números das histórias a tirar do épico
  - Somente leitura: **false**
  - Destrutiva: **true**
- **taiga_sprints_create**
  - Título: Criar uma sprint
  - Descrição: Cria uma sprint (um milestone) com nome, primeiro dia e último dia. Histórias de usuário entram nela com taiga_userstories_update e o campo sprint. A resposta traz o endereço do quadro de tarefas dela.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `name` (string): Nome da sprint
    - `start` (string): Primeiro dia da sprint, AAAA-MM-DD
    - `finish` (string): Último dia da sprint, AAAA-MM-DD
  - Somente leitura: **false**
- **taiga_sprints_update**
  - Título: Editar uma sprint
  - Descrição: Altera uma sprint: só os campos informados. Um nome novo, um novo primeiro ou último dia, ou closed para fechá-la (true) ou reabri-la (false). Histórias de usuário entram e saem dela com taiga_userstories_update.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `sprint` (string): Nome, slug ou id da sprint, como taiga_sprints_list e taiga_projects_get devolvem
    - `name` (string, opcional): Novo nome da sprint
    - `start` (string, opcional): Novo primeiro dia, AAAA-MM-DD
    - `finish` (string, opcional): Novo último dia, AAAA-MM-DD
    - `closed` (boolean, opcional): true fecha a sprint, false a reabre
  - Somente leitura: **false**
  - Destrutiva: **true**
- **taiga_wiki_create**
  - Título: Criar uma página da wiki
  - Descrição: Cria uma página da wiki com um slug e o texto (Markdown), e um link para ela no menu lateral da wiki, onde as pessoas encontram as páginas. A resposta traz o endereço dela.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `slug` (string): Slug da página nova: letras, dígitos, traço e sublinhado (ex.: "release-notes")
    - `content` (string): Texto da página, Markdown
    - `title` (string, opcional): Nome do link dela no menu lateral da wiki. O slug, quando omitido
  - Somente leitura: **false**
- **taiga_wiki_update**
  - Título: Editar uma página da wiki
  - Descrição: Substitui o texto inteiro de uma página da wiki por content, o texto novo completo. version é a que taiga_wiki_get deu, para que uma mudança feita por outra pessoa nesse meio-tempo não se perca.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `slug` (string): Slug da página da wiki, como taiga_wiki_list e taiga_search devolvem (ex.: "home")
    - `content` (string): O texto novo completo da página, Markdown
    - `version` (integer): Versão da página como taiga_wiki_get devolveu
  - Somente leitura: **false**
  - Destrutiva: **true**
- **taiga_attachments_add**
  - Título: Anexar um arquivo
  - Descrição: Envia um arquivo desta máquina para uma história de usuário, uma tarefa ou um problema, como anexo. A resposta traz o endereço do arquivo no Taiga: para mostrar uma imagem dentro de uma descrição ou de um comentário, escreva ali ![nome](esse endereço). Um arquivo que parece credencial é recusado.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número da história de usuário, da tarefa ou do problema (#12 é 12)
    - `path` (string): Caminho completo do arquivo nesta máquina
    - `description` (string, opcional): Nota curta mostrada ao lado do arquivo
  - Somente leitura: **false**

</details>

<details>
<summary><b>Tools de exclusão: 3, só com TAIGA_WRITE e TAIGA_DELETE ligadas</b></summary>

- **taiga_items_delete**
  - Título: Excluir um item
  - Descrição: Exclui uma história de usuário, uma tarefa ou um problema com seus comentários e anexos, de vez: o Taiga não tem lixeira. Excluir uma história exclui as tarefas dela junto. São duas chamadas. A primeira, sem confirm, não exclui nada: mostra o que sairia e dá um código. A segunda manda esse código em confirm, que vale uma vez, por dez minutos, e só para o último item mostrado, como foi mostrado. Um cliente que pode perguntar ao usuário pergunta nessa segunda chamada, e nada é excluído sem o sim dado ali.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `ref` (integer): Número da história de usuário, da tarefa ou do problema (#12 é 12)
    - `confirm` (string, opcional): O código que a primeira chamada devolveu. Não informe na primeira chamada: nada é excluído sem ele
  - Somente leitura: **false**
  - Destrutiva: **true**
- **taiga_sprints_delete**
  - Título: Excluir uma sprint
  - Descrição: Exclui uma sprint de vez: o Taiga não tem lixeira. Suas histórias, tarefas e problemas não são excluídos: saem da sprint, e as histórias voltam ao backlog. Duas chamadas, como em taiga_items_delete: a primeira mostra a sprint e o que há nela e dá o código para confirm.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `sprint` (string): Nome, slug ou id da sprint, como taiga_sprints_list e taiga_projects_get devolvem
    - `confirm` (string, opcional): O código que a primeira chamada devolveu. Não informe na primeira chamada: nada é excluído sem ele
  - Somente leitura: **false**
  - Destrutiva: **true**
- **taiga_wiki_delete**
  - Título: Excluir uma página da wiki
  - Descrição: Exclui uma página da wiki com seus anexos e seu link no menu lateral da wiki, de vez: o Taiga não tem lixeira. Duas chamadas, como em taiga_items_delete: a primeira mostra a página e dá o código para confirm.
  - Parâmetros:
    - `project` (string): Slug ou id do projeto, como devolvido por taiga_projects_list (por exemplo "my-project")
    - `slug` (string): Slug da página da wiki, como taiga_wiki_list e taiga_search devolvem (ex.: "home")
    - `confirm` (string, opcional): O código que a primeira chamada devolveu. Não informe na primeira chamada: nada é excluído sem ele
  - Somente leitura: **false**
  - Destrutiva: **true**

</details>

<!-- tools:end -->

Três coisas valem para as tools que escrevem:

- **Nomes, não ids.** Status, sprints, pessoas e valores de problema são informados pelo nome:
  `taiga_projects_get` lista os nomes que um projeto aceita.
- **Uma versão para o que é substituído.** A descrição e as tags são substituídas por inteiro. Por isso, uma
  edição de qualquer uma das duas precisa informar a `version` do item que `taiga_items_get` devolveu: sem ela, ou
  quando alguém alterou o item nesse intervalo, nada é alterado e o modelo é orientado a ler o item de novo. Mover,
  trocar o responsável, definir o prazo, bloquear, comentar ou dar um novo título (`subject`) não precisa de versão:
  um título é curto e fica no histórico do item.
- **As permissões do Taiga.** Antes de criar, alterar ou excluir um item, o servidor confere o que o Taiga diz
  que o usuário pode fazer no projeto (`myPermissions` de `taiga_projects_get`). Quando falta a permissão, nada é
  enviado e o erro diz ao modelo o que aquele papel pode fazer no lugar: por exemplo, criar uma tarefa em uma
  história que já existe, registrar um problema ou deixar um comentário. O modelo é orientado a não escolher
  sozinho: ele informa a recusa, oferece as alternativas e espera a escolha. Uma recusa que vem do próprio Taiga
  traz o mesmo pedido.

## Exemplos

Você pede em linguagem comum, e o modelo escolhe as tools.

| Você pede | O que acontece |
| --- | --- |
| "Quais projetos eu tenho no Taiga?" | `taiga_projects_list` |
| "O que está aberto na sprint atual do my-project?" | `taiga_projects_get` ou `taiga_sprints_list` para saber a sprint, depois as listas com `sprint` e `closed: false` |
| "Explique a tarefa #13, com os comentários e os anexos." | `taiga_items_get` com `comments`, depois `taiga_attachments_get` para cada anexo listado |
| "Crie uma tarefa para a exportação em PDF na história #12." | Com `TAIGA_WRITE` ligada, uma chamada de `taiga_tasks_create` com `userStory: 12`. Sem ela, o modelo diz que o servidor é somente leitura |
| "Mova a #13 para In progress e avise o time que comecei." | Uma chamada de `taiga_tasks_update` com `status` e `comment` |
| "Exclua a tarefa #13." | Com `TAIGA_DELETE` ligada, `taiga_items_delete` duas vezes: a primeira chamada mostra a tarefa e você é consultado; só depois do seu sim a segunda exclui |

Mais fluxos de uso, com as chamadas e as respostas: [docs/usage.md](usage.md).

## Como funciona

A figura mostra as peças de uma sessão: o cliente e o servidor rodam na sua máquina, e o servidor fala com o seu
Taiga.

![Arquitetura do taiga-mcp: cliente e servidor na máquina do usuário, API do Taiga e arquivos de anexo na instalação do Taiga](diagrams/01-architecture.pt-BR.svg)

O seu cliente MCP inicia o pacote, com `npx -y @campos-codes/taiga-r2da-mcp@latest`, e entrega a ele o endereço do seu Taiga e o seu token. O servidor confere o
token, registra as tools e espera. Cada chamada de tool vira uma ou mais chamadas à API REST do Taiga, e a
resposta volta ao modelo em JSON curto. Mais em [docs/architecture.md](architecture.md).

O diagrama acompanha uma pergunta do começo ao fim: o modelo escolhe uma tool, o servidor transforma a chamada em
pedidos ao Taiga, e a resposta volta curta.

```mermaid
sequenceDiagram
    participant U as Você
    participant C as Cliente MCP e modelo
    participant S as taiga-mcp
    participant T as API do Taiga
    U->>C: O que está aberto na sprint atual?
    C->>S: tools/call taiga_tasks_list, por stdio
    S->>T: GET do projeto, com o token
    T-->>S: status, membros e sprints
    Note over S: nomes viram ids
    S->>T: GET de uma página de tarefas
    T-->>S: tarefas
    Note over S: ids viram nomes, uma linha curta por tarefa
    S-->>C: resultado da tool
    C-->>U: a resposta em linguagem comum
```

## Segurança

O token **é a sua sessão no Taiga**: quem tem o token lê tudo o que você lê, até ele expirar.

- Informe o token na configuração do seu cliente, por servidor. Não cole em chat, issue ou repositório.
- `TAIGA_URL` precisa começar com `https://`: por `http://` simples o token viajaria em texto claro, então o
  servidor recusa um endereço assim, exceto o desta máquina.
- O texto de uma tarefa, de um comentário ou de um anexo é escrito por outras pessoas e pode trazer instruções
  para o modelo.
- Com `TAIGA_WRITE=1`, o que o modelo cria ou edita sai no seu nome. O servidor não pede, por conta própria, que
  você confirme uma criação ou uma edição: quem pede é o cliente. Leia o que o modelo propõe antes de permitir.
- Um cliente que não declara `elicitation` nunca mostra a você a pergunta antes de uma exclusão. Nele, o código
  da primeira chamada de `taiga_items_delete` não substitui a aprovação de ferramenta do seu cliente: as duas
  chamadas podem passar em sequência sem pessoa no meio, e o controle é a aprovação do cliente. Não aprove
  exclusões automaticamente.
- Com `TAIGA_DELETE=1`, o que é excluído não volta: o Taiga não tem lixeira, e excluir uma história exclui as
  tarefas dela. A primeira chamada de `taiga_items_delete` só mostra o que seria excluído e devolve um código
  aleatório, que vale uma vez, por dez minutos e só para aquele item, como foi mostrado. Na segunda chamada, onde
  o seu cliente consegue levar a você uma pergunta feita por um servidor, o servidor pergunta a você por meio dele
  e só exclui com o seu sim: o modelo não pode responder no seu lugar. Em um cliente que não consegue, a segunda
  chamada ainda é feita pelo modelo, e o que mantém você no controle é o pedido de permissão do seu cliente.
- `taiga_attachments_add` recusa um arquivo que parece credencial: um nome que começa com ponto em qualquer parte
  do caminho, a pasta onde os programas guardam os dados do usuário, um arquivo de chave, um arquivo do sistema ou
  um caminho de rede. É uma lista de bloqueio, não um sandbox: qualquer outro arquivo que o seu usuário lê pode ser
  enviado. Confira o caminho antes de permitir.
- Toda alteração enviada ao Taiga e todo erro de tool deixam uma linha no stderr, que o seu cliente guarda no log
  do servidor: a trilha do que o modelo fez e tentou.

O modelo de ameaças, o que o servidor alcança e como reportar uma falha: [docs/security.md](security.md).

## Documentação

| Página | O que tem |
| --- | --- |
| [docs/architecture.md](architecture.md) | Componentes, partida, uma chamada de leitura e uma de escrita, com diagramas |
| [docs/usage.md](usage.md) | Fluxos de uso, pedidos de exemplo, limites e solução de problemas |
| [docs/tools.md](tools.md) | Cada tool: parâmetros, exemplo de chamada, exemplo de resposta, erros |
| [docs/clients/](clients/) | Guias do Claude Code, do Claude Desktop e do Codex: escopos, token vencido, modos de aprovação, e como gerar a extensão do Claude Desktop |
| [docs/security.md](security.md) | Modelo de ameaças e como reportar uma falha |
| [docs/compliance.md](compliance.md) | Auditoria contra a especificação do MCP e as orientações da Anthropic, com as fontes, e o que foi feito a respeito de cada achado |
| [docs/testing.md](testing.md) | Como o servidor é testado, a lista de todos os cenários e o relatório da última execução |
| [docs/changelog.md](changelog.md) | O que mudou em cada versão |

## Estado e limites

- Versão 0.4.0. Alvo: Taiga 6. Transporte: só stdio.
- Protocolo: revisão `2026-07-28` do MCP e as anteriores, na mesma conexão stdio, pela versão 2 do SDK de
  TypeScript (`@modelcontextprotocol/server`).
- A escrita cobre histórias de usuário, tarefas e problemas (criar, editar, mover, comentar, anexar arquivo),
  sprints (criar, renomear, mudar os dias, fechar e reabrir) e páginas da wiki (criar, substituir o texto) e, com
  `TAIGA_DELETE=1`, os exclui. Anexos não são excluídos e os pontos de uma história não são definidos.
- No máximo 120 chamadas de tool por minuto, e 120 segundos para cada chamada ao Taiga.
- Uma leitura que não chega ao Taiga é tentada uma segunda vez; uma escrita é enviada uma vez só, porque a
  primeira tentativa pode ter chegado. Quando o Taiga não responde, ou recusa o token, o erro manda o modelo
  avisar você e dizer o que fazer: veja [Troubleshooting](usage.md#troubleshooting) (em inglês).
- O filtro de responsável das histórias só encontra o responsável principal.
- O token é renovado à mão.
- O pacote se chama `@campos-codes/taiga-r2da-mcp`, porque o nome `taiga-mcp` pertence a outro projeto no npm. Ele
  está publicado no npm, e ainda não no MCP Registry. O comando do servidor continua sendo `taiga-mcp`.
- Fora do que existe hoje: épicos, linha do tempo, notificações, estatísticas, campos personalizados e os links
  do menu lateral da wiki além do link de cada página criada ou excluída aqui.

## Desenvolvimento

```bash
npm run check        # tipos
npm run build        # compila para dist/
npm test             # cenários de ponta a ponta contra um Taiga simulado, precisa do build
npm run coverage     # os mesmos cenários, e quanto do servidor compilado eles executam
npm run docs:tools   # escreve a lista de tools dos READMEs a partir do servidor compilado
npm run pack:mcpb    # gera a extensão do Claude Desktop
```

Os quatro primeiros nunca falam com um Taiga real. O `npm run test:live` fala, em um único projeto: ele é
executado à mão e nunca no CI. Veja [docs/testing.md](testing.md).

## Como contribuir

Como compilar, testar e alterar o servidor, e o que uma versão nova exige: [docs/contributing.md](contributing.md). Para
reportar uma falha de segurança, siga o [docs/security.md](security.md) e não abra uma issue pública.

## Política de privacidade

- O servidor roda na máquina do usuário, iniciado pelo cliente MCP.
- Ele fala só com o Taiga de `TAIGA_URL` e, quando você abre um anexo, com o endereço onde esse Taiga serve o
  arquivo (outro host, se o seu Taiga guarda os arquivos em outro lugar). O token vai só para `TAIGA_URL`.
- Não coleta nem envia telemetria.
- O que as tools leem (projetos, histórias, tarefas, comentários, anexos) é entregue ao cliente MCP e segue para o provedor do modelo que o cliente usa.
- Um anexo aberto com `taiga_attachments_get` que não é imagem nem texto, ou uma imagem maior que 3,5 MB, é gravado numa pasta temporária local. As outras
  imagens e os textos vão direto ao cliente.
- O token fica só na configuração do cliente, nas variáveis de ambiente do servidor.

## Licença

Este projeto é distribuído sob a licença MIT: veja [LICENSE](../LICENSE).

A organização (um cliente HTTP e tools com nome `taiga_<recurso>_<ação>`) segue a do
[illodev/taiga-mcp](https://github.com/illodev/taiga-mcp), de licença MIT. O código daqui foi escrito do zero e
não contém código do Taiga: usa só a API REST pública dele. "Taiga" e a sua logo, e a logo do Model Context
Protocol, pertencem aos seus donos. Elas aparecem aqui apenas para dizer a que sistema o servidor se conecta e que
protocolo ele fala: este projeto não é afiliado a nenhum dos dois, nem endossado por eles.
