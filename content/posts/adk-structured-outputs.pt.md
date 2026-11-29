---
title: "Agente de IA que responde como API, com custo zero (Google ADK + Pydantic)"
date: 2026-11-30
slug: adk-structured-outputs
description: "Como fazer um agente do Google ADK responder em JSON: uma classe Pydantic em output_schema, o resultado salvo no state com output_key e tudo rodando em modelo local."
cover: /images/covers/adk-structured-outputs.webp
readingTime: "4"
katex: false
mermaid: false
draft: false
tags: ['google-adk', 'ai-agents', 'python', 'pydantic', 'structured-outputs', 'tutorial', 'video']
categories: ['python']
---

{{< youtube VIDEO_ID_ep04 >}}

Um modelo de linguagem responde cada hora de um jeito. Para uma pessoa tudo bem, para o seu programa não. No [episódio anterior](/pt/posts/adk-other-llm-agent/) o agente passou a rodar com modelo local; agora ele responde num **formato fixo**, como uma API, ainda sem pagar nada por chamada. Este é o quarto vídeo da série **ADK, do iniciante ao avançado**, e o código está no [repositório](https://github.com/Matheus-Thurler/youtube-projects/tree/master/ADK-Iniciante%20ao%20Avancado/04-structured-outputs).

## O agente

```python
import os

from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm
from pydantic import BaseModel, Field


class CapitalOutput(BaseModel):
    capital: str = Field(description="The capital of the country.")


root_agent = LlmAgent(
    model=LiteLlm(model=os.getenv("LLM_MODEL", "lm_studio/google/gemma-4-e4b")),
    name="capital_agent",
    description="Returns the capital of a country as JSON.",
    instruction='You are a Capital Information Agent. Given a country, respond ONLY with a JSON object containing the capital. Format: {"capital": "capital_name"}',
    output_schema=CapitalOutput,
    output_key="found_capital",  # resultado fica em state["found_capital"]
)
```

O que muda em relação aos episódios anteriores são a classe `CapitalOutput` e dois parâmetros do `LlmAgent`.

## output_schema: o formato da resposta

`CapitalOutput` herda de `BaseModel`, do [Pydantic](https://docs.pydantic.dev/). Ela descreve a resposta: um campo `capital`, do tipo texto, com uma descrição. Passando a classe em `output_schema`, o agente deve responder nesse formato, e a resposta é validada contra a classe.

A `instruction` também pede o JSON e mostra o formato. Isso ajuda principalmente com modelos locais pequenos.

## output_key: onde o resultado fica

`output_key="found_capital"` grava a resposta no state da sessão, em `state["found_capital"]`. Outro passo da aplicação, ou outro agente, pode ler esse valor sem interpretar texto.

## Rodando

1. No LM Studio, carregue o modelo e ligue o servidor local (o `.env` é o mesmo do episódio 3).
2. No projeto:

```bash
uv sync
uv run adk web
```

Escolha o `capital_agent` e pergunte "qual a capital do Brasil?". A resposta chega como JSON:

```json
{"capital": "Brasília"}
```

Na aba de state do adk web aparece `found_capital` com o mesmo valor.

## Cuidados

- O formato certo não garante a resposta certa: o schema valida a estrutura, não o fato.
- Modelos pequenos podem devolver JSON inválido. Trate o erro de validação na sua aplicação.
- Combinar `output_schema` com ferramentas depende do modelo e da versão do ADK. Confira a [documentação do LlmAgent](https://adk.dev/agents/llm-agents/) antes.

## Próximos passos

Com a resposta estruturada no state, o próximo passo é ter mais de um agente conversando: **multi-agent**. Onde você usaria um agente que responde em JSON? Conta nos comentários do vídeo.

- Playlist: [ADK, do iniciante ao avançado](https://www.youtube.com/playlist?list=PLSajB-Xd-S50)
- Episódio anterior: [Google ADK com modelo local](/pt/posts/adk-other-llm-agent/)
- Código deste episódio: [youtube-projects/ADK-Iniciante ao Avancado/04-structured-outputs](https://github.com/Matheus-Thurler/youtube-projects/tree/master/ADK-Iniciante%20ao%20Avancado/04-structured-outputs)
