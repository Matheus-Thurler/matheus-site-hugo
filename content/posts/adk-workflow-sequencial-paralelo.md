---
title: "Who decides the order of the agents? Workflow in Google ADK, at zero cost"
date: 2026-12-09
slug: adk-workflow-sequencial-paralelo
description: "Agents in sequence and in parallel in Google ADK with Workflow, edges and JoinNode, running on a local model."
cover: /images/covers/adk-workflow-sequencial-paralelo.webp
readingTime: "4"
katex: false
mermaid: false
draft: false
tags: ['google-adk', 'ai-agents', 'workflow', 'python', 'tutorial', 'video']
categories: ['python']
---

{{< youtube VIDEO_ID_ep06 >}}

In the [previous episode](/posts/adk-multi-agent/) the model decided which agent answered. That is great for routing, but it is probabilistic. When a process must always be the same, the order belongs in the code. This is the sixth video of the series **ADK, from beginner to advanced** (in Portuguese), and the code is in the [repository](https://github.com/Matheus-Thurler/youtube-projects/tree/master/ADK-Iniciante%20ao%20Avancado/06-sequential-parallel).

## A Workflow is a graph

**Nodes** are agents, tools or functions. **Edges**, in the `edges` list, say who runs after whom, starting at `"START"`. The output of a node becomes the input of the next one: no `output_key` and no variable in the prompt.

## Sequential: one line of edges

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

## Parallel: START on several lines and a JoinNode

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

Each line starting at `"START"` is a parallel branch. `JoinNode` waits for all of them and hands the next node a dictionary with each node name and its output. The order of events between branches is not guaranteed.

## Running it

```bash
uv sync
uv run adk web
```

Pick `sequential_workflow` and order a pizza, or `parallel_workflow` and type "pesquise".

## Limits

- According to the docs we checked, a `Workflow` cannot yet be a sub-agent of an `LlmAgent`: it is the root agent. Check the [documentation](https://adk.dev/graphs/) for your version.
- A small local model may ignore the requested format. That is the model, not the workflow.
- This is only the basics of the graph. Conditional routes and loops come in episode 12, dynamic workflows in 13.

## Next

Next episode: sessions and state. Which process would you turn into a workflow?

- Playlist: [ADK, from beginner to advanced](https://www.youtube.com/playlist?list=PLSajB-Xd-S50)
- Previous episode: [An AI agent built with YAML](/posts/adk-multi-agent/)
- Code for this episode: [youtube-projects/ADK-Iniciante ao Avancado/06-sequential-parallel](https://github.com/Matheus-Thurler/youtube-projects/tree/master/ADK-Iniciante%20ao%20Avancado/06-sequential-parallel)
