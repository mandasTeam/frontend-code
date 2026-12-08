# frontend-code

Agente de engenharia front-end para implementar, corrigir, refatorar e verificar código aprovado em TypeScript, React, Next.js App Router e Vite. Também implementa motion sites e sites cinematográficos a partir do storyboard, da UI e da mídia aprovados.

O agente responde pela qualidade do código, incluindo acessibilidade, desempenho, fallbacks e ciclo de vida das animações. O agente de Design responde pela direção criativa, UI/UX, conteúdo e coreografia. [Agente de Design](https://github.com/mandasTeam/frontend-autoral)

## Instalação num projeto

Requer Python 3.11+ e um clone deste repositório fora do projeto. A [ficha](agents/frontend-code.md)
é a fonte única; os arquivos de Claude Code e Codex são gerados a partir dela.

```bash
git clone https://github.com/mandasTeam/frontend-code ../agentes/frontend-code
cd <raiz-do-projeto>
python ../agentes/frontend-code/tools/instalar.py . --plataforma claude   # ou codex, ou ambas
```

| Plataforma | Agente | Skills |
| --- | --- | --- |
| Claude Code | `.claude/agents/frontend-code.md` | `.claude/skills/<módulo>/` |
| Codex | `.codex/agents/frontend-code.toml` | `.agents/skills/<módulo>/` |

Os módulos são `typescript-frontend`, `frontend-architecture`, `react-implementation`,
`nextjs-app-router`, `vite-react-spa`, `motion-implementation` e `quality-verification`.

- As skills ficam ao lado do agente, nas pastas que cada ferramenta lê; os links da ficha gerada
  apontam para lá a partir da raiz do projeto.
- Instalação de usuário, para todos os projetos: `python tools/instalar.py ~ --plataforma ambas`.
- No Codex, `.codex/agents/` só carrega em projeto confiável (`trust_level = "trusted"`).
- O repositório [frontend-autoral](https://github.com/mandasTeam/frontend-autoral) traz outra cópia
  da ficha `frontend-code`, mais antiga (sem `motion-implementation`). Instale este agente só daqui;
  se outro repositório já pôs um `frontend-code` no projeto, o instalador para sem sobrescrever.

**Atualizar:** `git -C ../agentes/frontend-code pull` e o mesmo comando. Ele sobrescreve o que
instalou, apaga o que saiu do pacote e para diante de arquivo de outra origem (`--forcar` sobrescreve).
A lista fica em `.claude/.mandasteam/frontend-code.json` e `.codex/.mandasteam/frontend-code.json`.

## Rodar só este agente

**Claude Code:**

```text
Use o subagente frontend-code para corrigir o filtro de categoria em src/catalog-filter.ts: ao escolher "Bebidas", a lista deve mostrar só itens dessa categoria. Pode editar só src/catalog-filter.ts e rode npm run typecheck e npm test.
```

Também com `@"frontend-code (agent)"` ou `claude --agent frontend-code`.

**Codex:**

```text
Crie um subagente do tipo frontend-code e peça a ele: corrigir o filtro de categoria em src/catalog-filter.ts ... (o mesmo pedido)
```

> Num projeto com o fluxo do time ligado (`--fluxo-do-time`), a guarda só deixa criar subagente pelo
> caminho product-owner → devops → executores. Para rodar este agente sozinho ali, use
> `claude --agent frontend-code` (a sessão inteira vira o agente) ou um projeto sem a guarda; o pedido
> "crie um subagente do tipo frontend-code" só passa quando vem de quem pode chamá-lo.

### Chamada de um orquestrador

Entrada e saída são as da [ficha](agents/frontend-code.md#entrada). Diga que a chamada é de
orquestrador para receber só o JSON.

```bash
cat > atribuicao.json <<'JSON'
{
  "task_id": "CARD-12",
  "objective": "Filtro de categoria mostra só os itens da categoria escolhida",
  "approved_spec": {
    "source": "issue #12",
    "requirements": [{"id": "R1", "text": "Filtrar por categoria", "acceptance": ["Com 'Bebidas' escolhida, só itens de Bebidas aparecem"]}],
    "product_decisions": [], "design_contract": []
  },
  "project": {"root": ".", "framework": null, "version": null},
  "ownership": {"owned_paths": ["src/catalog-filter.ts"], "shared_paths": [], "excluded_paths": ["src/**/*.test.ts"]},
  "interfaces": [], "dependencies": [], "constraints": [], "open_questions": [],
  "verification": [{"script": "typecheck", "requirement_ids": ["R1"]}, {"script": "test", "requirement_ids": ["R1"]}]
}
JSON

claude -p --agent frontend-code --output-format json \
  "Chamada de orquestrador: responda só com o objeto JSON da seção Saída da sua ficha. Entrada: $(cat atribuicao.json)" \
  | jq -r .result > handoff.json

codex exec --output-last-message handoff.json \
  "Crie um subagente do tipo frontend-code e repasse a entrada abaixo. Devolva só o JSON que ele responder. Entrada: $(cat atribuicao.json)"
```

A saída (`status`, `resultado` com `task_id`, `requirements`, `files`, `checks`, `blockers`,
`next_action`, mais `evidencias`, `pendencias` e `destino`) é o handoff que o orquestrador compara
com `ownership` e repassa ao QA.

## Motion sites e sites cinematográficos

O agente escolhe o mecanismo técnico pela stack, pelos navegadores-alvo e pelo efeito aprovado. Ele verifica movimento reduzido, navegação, falhas de mídia e limpeza de efeitos na troca de cena ou rota, conforme os critérios da tarefa. [Implementação de motion](skills/motion-implementation/SKILL.md)

## Verificação

```sh
python -m unittest discover -s tests -v
```

Os [casos de avaliação](evals/frontend-code/casos.json) cobrem o contrato e a divisão de responsabilidades. Os [pilotos](evals/frontend-code/pilots/README.md) documentam as atribuições de React/Vite e Next.js App Router.

## Fluxo do time, cada agente no seu contexto

O fluxo começa no **product-owner**, que fecha o escopo (o MVP) e manda o pacote ao **devops**. O
devops é o único que atribui tarefas aos executores (**frontend-autoral**, **frontend-code**,
**qa**) e devolve ao PO o relatório, que o PO aceita ou devolve. Cada agente roda no próprio
contexto: quem verifica não escreveu o código e quem aceita não fez a entrega.

```text
pessoa ─▶ product-owner ──pacote──▶ devops ──tarefa──▶ frontend-autoral
              ▲                       │    ──tarefa──▶ frontend-code
              └──────relatório────────┘    ──handoff─▶ qa (verifica o que o frontend-code fez)
```

### Instalar o time num projeto

```bash
for repo in product-owner devops-agent frontend-autoral frontend-code qa-agent; do
  git clone https://github.com/mandasTeam/$repo ../agentes/$repo
done
for repo in product-owner frontend-autoral frontend-code qa-agent; do
  python ../agentes/$repo/tools/instalar.py . --plataforma ambas
done
python ../agentes/devops-agent/tools/instalar.py . --plataforma ambas --fluxo-do-time
```

### Como o caminho é garantido

`--fluxo-do-time` instala uma guarda (`guarda_delegacao.py`, do devops-agent) como hook
`PreToolUse` na criação de subagentes. Ela lê quem chama e quem seria criado e nega, antes de o
subagente existir, qualquer par fora de `fluxo.json`. Em erro, ela nega (falha fechada).

| Quem chama | Pode criar |
| --- | --- |
| sessão principal sem agente | só `product-owner` |
| `product-owner` | só `devops` |
| `devops` | só `frontend-autoral`, `frontend-code`, `qa` |
| qualquer outro | ninguém |

- **Claude Code:** o instalador põe em `.claude/settings.json` o hook na ferramenta `Agent`,
  `"agent": "product-owner"` (toda sessão do projeto começa como o PO) e
  `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=2` (PO → devops → executor; o executor não cria ninguém).
  Conferido no Claude Code 2.1.339: product-owner → qa, devops → product-owner e qa → devops foram
  negados pela guarda; product-owner → devops e devops → qa passaram.
- **Codex:** o instalador põe o hook na ferramenta `spawn_agent` em `.codex/hooks.json` e
  `[agents] max_depth = 3` em `.codex/config.toml` (sessão principal → PO → devops → executor). O
  Codex só roda hook de projeto depois que você o aprova: aprove o `guarda_delegacao.py` na
  primeira abertura. Formato conferido no código-fonte do Codex, **não executado** (o CLI do Codex
  não pôde ser instalado na sessão de validação).
- As skills instaladas só entram pelo agente dono delas: no Claude Code o `SKILL.md` instalado
  ganha `disable-model-invocation: true`, e no Codex a skill ganha `agents/openai.yaml` com
  `allow_implicit_invocation: false`. A sessão principal não carrega a skill do QA e "vira" o QA.

A guarda controla quem delega para quem; ela não impede uma sessão de editar arquivos por conta
própria. Por isso a sessão principal é o próprio PO, cuja ficha manda código, CI e deploy ao devops.

### Usar

**Claude Code:** abra o projeto (`claude`) e fale com o PO, que já é a sessão:

```text
Quero que o cardápio filtre os itens por categoria. Monte o MVP, mande ao devops e faça o aceite.
```

**Codex:** abra o projeto (`codex`) e peça à sessão para criar o PO:

```text
Crie um subagente do tipo product-owner e passe a ele: quero que o cardápio filtre os itens por categoria. Monte o MVP, mande ao devops e faça o aceite.
```

### Contratos entre os agentes

- PO → devops: o "Pacote de escopo" da ficha do PO, no campo `pacote` da entrada do devops.
- devops → frontend-code: a atribuição da ficha do frontend-code (`task_id` = T#, `approved_spec`
  com os critérios literais do pacote, `ownership`).
- devops → qa: a entrada da ficha do qa; o devops converte o handoff do frontend-code (acrescenta
  `"agent": "frontend-code"`, mapeia `ok` → `completed` e `parcial` → `partial`).
- devops → PO: o "Relatório" da ficha do PO em `resultado.mensagem`, com `destino: "product-owner"`.
- Toda chamada entre agentes leva o aviso "Chamada de orquestrador: responda só com o objeto JSON
  da seção Saída da sua ficha".

## Licença

[MIT](LICENSE)
