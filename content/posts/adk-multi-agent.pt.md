---
title: "Agente de IA feito com YAML: time de agentes no Google ADK, com custo zero"
date: 2026-12-02
slug: adk-multi-agent
description: "Como montar um time de agentes no Google ADK: um coordenador com sub_agents, o mesmo time com root_agent.yaml e config_path, e só com YAML, tudo em modelo local."
cover: /images/covers/adk-multi-agent.webp
readingTime: "5"
katex: false
mermaid: false
draft: false
tags: ['google-adk', 'ai-agents', 'multi-agent', 'yaml', 'python', 'tutorial', 'video']
categories: ['python']
---

{{< youtube VIDEO_ID_ep05 >}}

Um agente só não precisa fazer tudo. No [episódio anterior](/pt/posts/adk-structured-outputs/) o agente passou a responder em JSON; agora são vários agentes, e um **coordenador** decide quem responde cada mensagem, ainda sem pagar nada por chamada. Este é o quinto vídeo da série **ADK, do iniciante ao avançado**, e o código está no [repositório](https://github.com/Matheus-Thurler/youtube-projects/tree/master/ADK-Iniciante%20ao%20Avancado/05-multi-agent).

## O time em Python

São três agentes especialistas, cada um com a sua tool (`saudar`, `registrar_pedido` e `despedir`), e o `root_agent`, que recebe todos em `sub_agents`:

```python
saudacao_agent = Agent(
    model=MODEL,
    name="saudacao_agent",
    description="Cuida de cumprimentos e saudações.",
    instruction="Use saudar com o nome do usuário e responda com o resultado da tool.",
    tools=[saudar],
)
# pedido_agent e despedida_agent seguem o mesmo padrão

root_agent = Agent(
    model=MODEL,
    name="coordenador",
    description="Coordenador que delega para os especialistas.",
    instruction="Delegue cumprimentos para saudacao_agent, pedidos para pedido_agent e despedidas para despedida_agent. Qualquer outra coisa, responda você mesmo.",
    sub_agents=[saudacao_agent, pedido_agent, despedida_agent],
)
```

A `description` de cada agente é o que o coordenador lê para decidir a quem delegar. Quanto mais específica a `instruction`, mais precisa a resposta, principalmente com modelo local.

O modelo é o Qwen 3.5 4B no LM Studio, com `temperature=0` e `extra_body={"reasoning_effort": "none"}` para tirar os pensamentos da conversa.

## O mesmo time em YAML

O `agent.py` passa a declarar só o `root_agent`, que lê o `root_agent.yaml`:

```yaml
agent_class: LlmAgent
name: coordenador
model_code:
  name: yaml_code_team.models.local_model
description: Coordenador que delega para os especialistas.
instruction: |
  Delegue cumprimentos para saudacao_agent, pedidos para pedido_agent e despedidas para despedida_agent.
sub_agents:
  - config_path: agents/saudacao_agent.yaml
  - config_path: agents/pedido_agent.yaml
  - config_path: agents/despedida_agent.yaml
```

Cada agente tem o seu YAML na pasta `agents/`, e as tools continuam no `tools.py`, referenciadas por nome.

## Só YAML, sem agent.py

Na terceira forma a pasta nem tem `agent.py`: ficam `root_agent.yaml`, `models.py` e `tools.py`. O `adk web` entra na pasta, procura o `root_agent.yaml` e carrega o time. O código fica mais simples e a configuração separada da implementação.

## Rodando

```bash
uv sync
uv run adk web
```

Escolha `team_agent`, `yaml_code_team` ou `yaml_team` (o grafo é o mesmo: o coordenador e três agentes, cada um com a sua tool) e teste:

- "Olá, meu nome é Matheus": o coordenador delega para `saudacao_agent` e volta "Olá, Matheus!".
- "Quero uma pizza e uma Coca-Cola": vai para `pedido_agent`, que usa `registrar_pedido`.
- "Ok, obrigado, tchau": vai para `despedida_agent`.

Na aba de eventos aparece cada `transfer_to_agent`, mostrando para quem a mensagem foi delegada.

## Cuidados

- Modelos locais pequenos podem delegar para o agente errado. Descrições claras ajudam.
- Cada agente pode ter o seu próprio modelo: local para o simples, um modelo maior para o difícil.
- O formato YAML é uma configuração do ADK; confira a [documentação](https://adk.dev/agents/config/) para o que a sua versão aceita.

## Próximos passos

Aqui o modelo decide quem trabalha. No próximo episódio o fluxo muda: agentes em **sequência e em paralelo**. Qual forma você usaria no seu projeto, Python ou YAML? Conta nos comentários do vídeo.

- Playlist: [ADK, do iniciante ao avançado](https://www.youtube.com/playlist?list=PLSajB-Xd-S50)
- Episódio anterior: [Agente de IA que responde como API](/pt/posts/adk-structured-outputs/)
- Código deste episódio: [youtube-projects/ADK-Iniciante ao Avancado/05-multi-agent](https://github.com/Matheus-Thurler/youtube-projects/tree/master/ADK-Iniciante%20ao%20Avancado/05-multi-agent)
