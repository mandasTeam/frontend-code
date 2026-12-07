# frontend-code

Agente de engenharia front-end para implementar, corrigir, refatorar e verificar código aprovado em TypeScript, React, Next.js App Router e Vite. Também implementa motion sites e sites cinematográficos a partir do storyboard, da UI e da mídia aprovados.

O agente responde pela qualidade do código, incluindo acessibilidade, desempenho, fallbacks e ciclo de vida das animações. O agente de Design responde pela direção criativa, UI/UX, conteúdo e coreografia. [Agente de Design](https://github.com/mandasTeam/frontend-autoral)

## Instalação

Clone este repositório e disponibilize `agents/` e `skills/` lado a lado ao assistente. Use a ficha como instrução do agente e envie uma atribuição com a especificação aprovada, os critérios de aceite e os arquivos que ele pode editar. O orquestrador recebe o objeto JSON descrito na ficha. [Ficha do agente](agents/frontend-code.md)

## Motion sites e sites cinematográficos

O agente escolhe o mecanismo técnico pela stack, pelos navegadores-alvo e pelo efeito aprovado. Ele verifica movimento reduzido, navegação, falhas de mídia e limpeza de efeitos na troca de cena ou rota, conforme os critérios da tarefa. [Implementação de motion](skills/motion-implementation/SKILL.md)

## Verificação

```sh
python -m unittest discover -s tests -v
```

Os [casos de avaliação](evals/frontend-code/casos.json) cobrem o contrato e a divisão de responsabilidades. Os [pilotos](evals/frontend-code/pilots/README.md) documentam as atribuições de React/Vite e Next.js App Router.

## Licença

[MIT](LICENSE)
