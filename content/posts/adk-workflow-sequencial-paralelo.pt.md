---
title: "Quem decide a ordem dos agentes? Workflow no Google ADK, com custo zero"
date: 2026-12-09
slug: adk-workflow-sequencial-paralelo
description: "Agentes em sequência e em paralelo no Google ADK com Workflow, edges e JoinNode, rodando num modelo local."
cover: /images/covers/adk-workflow-sequencial-paralelo.webp
readingTime: "4"
katex: false
mermaid: false
draft: false
tags: ['google-adk', 'ai-agents', 'workflow', 'python', 'tutorial', 'video']
categories: ['python']
---

{{< youtube VIDEO_ID_ep06 >}}

No [episódio anterior](/pt/posts/adk-multi-agent/) o modelo decidia qual agente respondia. Isso é ótimo para roteamento, mas é probabilístico. Quando o processo tem que ser sempre igual, a ordem vai para o código. Este é o sexto vídeo da série **ADK, do iniciante ao avançado**, e o código está no [repositório](https://github.com/Matheus-Thurler/youtube-projects/tree/master/ADK-Iniciante%20ao%20Avancado/06-sequential-parallel).

## O Workflow é um grafo

Os **nós** são agentes, tools ou funções. As **arestas**, na lista `edges`, dizem quem roda depois de quem, a partir do `"START"`. A saída de um nó vira a entrada do próximo: sem `output_key` e sem variável no prompt.

## Sequencial: uma linha de edges

```python
pedido_agent = Agent(
    model=MODEL, name="pedido_agent",
    instruction="Extract the order from the user message. Reply ONLY like: '<quantity> x <product>'.",
)
confirmacao_agent = Agent(
    model=MODEL, name="confirmacao_agent",
    # a saída do nó anterior chega como entrada deste nó: sem output_key nem {pedido}
    instruction="Confirm to the user, in Portuguese, the order you received.",
)

# uma linha de edges = nós em ordem; cada saída vira a entrada do próximo
root_agent = Workflow(
    name="pedido_workflow",
    edges=[("START", pedido_agent, confirmacao_agent)],
)
```

## Paralelo: START em várias linhas e um JoinNode

```python
energy = Agent(
    model=MODEL, name="energy_researcher",
    instruction="Resuma em 2 linhas as novidades em energia renovável.",
)
ev = Agent(
    model=MODEL, name="ev_researcher",
    instruction="Resuma em 2 linhas as novidades em veículos elétricos.",
)
synthesizer = Agent(
    model=MODEL, name="synthesizer",
    # recebe o dict do JoinNode: {"energy_researcher": "...", "ev_researcher": "..."}
    instruction="Você recebe os resultados de dois pesquisadores, chaveados pelo nome. Responda só com um parágrafo que combine os dois.",
)

join = JoinNode(name="join")  # espera todos os ramos e entrega {nome_do_nó: saída}

# 'START' em mais de uma linha = ramos em paralelo; o JoinNode é a barreira
root_agent = Workflow(
    name="research_workflow",
    edges=[
        ("START", energy, join),
        ("START", ev, join),
        (join, synthesizer),
    ],
)
```

Cada linha que começa em `"START"` é um ramo paralelo. O `JoinNode` espera todos terminarem e entrega ao próximo nó um dicionário com o nome de cada nó e a sua saída. A ordem dos eventos entre os ramos não é garantida.

## Rodando

```bash
uv sync
uv run adk web
```

Escolha `sequential_workflow` e peça uma pizza, ou `parallel_workflow` e escreva "pesquise".

## Limites

- Pela documentação consultada, um `Workflow` ainda não pode ser sub-agente de um `LlmAgent`: ele é o agente raiz. Confira a [documentação](https://adk.dev/graphs/) da sua versão.
- Modelo local pequeno pode fugir do formato pedido. É comportamento do modelo, não do workflow.
- Aqui é só o básico do grafo. Rotas condicionais e loops ficam para o episódio 12, e workflows dinâmicos para o 13.

## Próximos passos

No próximo episódio: sessions e state. Qual processo do seu dia a dia você colocaria num workflow? Conta nos comentários do vídeo.

- Playlist: [ADK, do iniciante ao avançado](https://www.youtube.com/playlist?list=PLSajB-Xd-S50)
- Episódio anterior: [Agente de IA feito com YAML](/pt/posts/adk-multi-agent/)
- Código deste episódio: [youtube-projects/ADK-Iniciante ao Avancado/06-sequential-parallel](https://github.com/Matheus-Thurler/youtube-projects/tree/master/ADK-Iniciante%20ao%20Avancado/06-sequential-parallel)
