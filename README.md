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

O ganho do time vem da independência: quem verifica não escreveu o código e quem aceita não fez a
entrega. Por isso cada papel roda como um agente separado, com o próprio contexto, e só o
orquestrador vê o conjunto. Instale cada agente a partir do próprio repositório no mesmo projeto:

```bash
for repo in devops-agent frontend-autoral frontend-code qa-agent; do
  git clone https://github.com/mandasTeam/$repo ../agentes/$repo
done
python ../agentes/devops-agent/tools/instalar.py . --plataforma ambas
python ../agentes/frontend-autoral/tools/instalar.py . --plataforma ambas --agente frontend-autoral
python ../agentes/frontend-code/tools/instalar.py . --plataforma ambas
python ../agentes/qa-agent/tools/instalar.py . --plataforma ambas
```

O `frontend-code` existe em dois repositórios com fichas diferentes; o comando acima instala o do
repositório próprio e só o `frontend-autoral` do outro. Se os dois tentarem pôr o mesmo arquivo, o
instalador para sem sobrescrever. O `product-owner` ainda não tem instalador: copie a ficha e as
skills `po-*` à mão nas mesmas pastas (`.claude/agents/`, `.claude/skills/`, `.codex/agents/`,
`.agents/skills/`) até o repositório dele ganhar os adaptadores.

O orquestrador é a sessão principal do Claude Code ou do Codex (ou um script com `claude -p` /
`codex exec`). Ele não faz o trabalho dos agentes: monta a entrada de cada um, chama, valida o JSON
de saída e decide o próximo passo pelo `status` e pelo `destino`.

| Etapa | Agente | Recebe | Devolve | Próximo passo |
| --- | --- | --- | --- | --- |
| 1 | `product-owner` | pedido do solicitante | especificação com requisitos e critérios de aceite | aprovada → 2 |
| 2 | `devops` | especificação, repositório, referência | ambiente, branch, CI e gates prontos; pendências | `ok` → 3 |
| 3a | `frontend-autoral` | tarefa visual, conteúdo real | `DESIGN.md`, interface, screenshots, portão | `destino: frontend-code` → 3b |
| 3b | `frontend-code` | `approved_spec`, `ownership`, `design_contract` | diff por arquivo, `checks`, `requirements` | `ok`/`parcial` → 4 |
| 4 | `qa` | `approved_spec`, `project`, `ownership.test_paths`, handoffs da etapa 3 | veredito por critério e gate | `reprovado` → volta a 3b com `rodada + 1`; `aprovado` → 5 |
| 5 | `product-owner` | especificação + relatório do QA | aceite ou recusa por critério | fim, ou nova rodada |

As linhas do `product-owner` não foram conferidas com a ficha dele nesta revisão (o repositório não
estava acessível); confira o contrato em [product-owner](https://github.com/mandasTeam/product-owner).

Regras do orquestrador:

- Uma chamada nova por etapa, sem reaproveitar a conversa de outro agente. No Claude Code, cada
  subagente já roda em contexto próprio; com `claude -p`/`codex exec`, cada comando é um processo.
- Diga sempre que a chamada é de orquestrador e peça só o JSON da seção Saída: sem isso, as fichas
  respondem em prosa, porque o mesmo agente atende pessoas em chat.
- Passe adiante só os campos do contrato. O QA não recebe a conversa do frontend-code, só o handoff.
- O QA não lembra de rodadas anteriores: o orquestrador manda `rodada`, `max_rodadas` e `historico`.
- `escalar` e `destino: humano` param o fluxo até uma pessoa decidir.

Lacunas conhecidas entre os contratos (abertas para decisão, não resolvidas aqui): as fichas do QA e
do frontend-code tratam o DevOps como orquestrador, mas a ficha do DevOps não descreve distribuir
tarefas; o QA espera o handoff do frontend-code com `agent` e estados `completed/partial`, e a ficha
atual do frontend-code devolve o envelope com `status: ok | parcial` e sem `agent`. Até a decisão, o
orquestrador acrescenta `"agent": "frontend-code"` ao handoff que repassa ao QA e trata `ok` como
`completed` e `parcial` como `partial`.

## Licença

[MIT](LICENSE)
