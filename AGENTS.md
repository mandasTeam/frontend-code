# Manutenção de frontend-code

Mantenha a ficha em `agents/frontend-code.md` e os módulos em `skills/`. O contrato é portátil. Siga os caminhos relativos da ficha e execute o teste de instalação ao mudar os módulos.

A ficha é a fonte única. `.claude/agents/frontend-code.md` e `.codex/agents/frontend-code.toml` saem
dela e não se editam à mão:

```bash
python tools/gerar_adaptadores.py              # regenera os arquivos de Claude Code e Codex
python tools/gerar_adaptadores.py --verificar  # a CI roda este: falha se divergirem da ficha
python -m unittest discover -s tests -v        # instalação portátil e instalação num projeto
```

Ao mudar instruções, rode os casos afetados de `evals/frontend-code/casos.json` em sessões limpas com a versão anterior e a proposta. Guarde os resultados brutos fora do repositório e pontue com `pontuar_evals.py`. Use `auditar_agente.py` para a ficha e `auditar_skill.py` para os módulos. [Agent Author](https://github.com/mandasTeam/agent-author)

## Referências de motion

- Rolagem, movimento reduzido e ciclo de vida. [UI Skills](https://www.ui-skills.com/skills/motion), [UiChemy](https://uichemy.com/design-skills/frontend-ux-motion-skills/), [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills)
- Storyboard e mídia aprovada como entradas da implementação. [OpenDesign](https://open-design.ai/pt-br/skills/), [MCP Market](https://mcpmarket.com/tools/skills/cinematic-frontend-design)
- Catálogos consultados para localizar referências de verificação. [CodeCrush](https://codecrush.com.br/skills), [Snyk](https://snyk.io/pt-BR/articles/top-claude-skills-ui-ux-engineers/)
- Critérios técnicos de acessibilidade e desempenho. [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines), [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion), [WCAG](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html), [web.dev](https://web.dev/articles/animations-guide)
