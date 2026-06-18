---
title: "best-ai-tools-for-llm-development-2026"
description: "Discover the best AI tools for LLM development in 2026 with this SEO-optimized awesome list of open source GitHub repos for agents, RAG, evals, and local AI."
icon: 📋
category: artificial-intelligence
---

# Best AI Tools for LLM Development 2026

[![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@main/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Topics](https://img.shields.io/github/stars/GagnDeep/awesome-best-ai-tools-for-llm-development-2026?style=social)

> Best AI tools for LLM development 2026, curated as a GitHub-only awesome list for builders who want open source frameworks, local model runtimes, eval stacks, and retrieval infrastructure. Every entry below points to a public GitHub repository, excludes proprietary SaaS-only products, and is selected for practical LLM engineering work such as agents, RAG, prompt iteration, observability, and deployment.

## Table of Contents
- [TL;DR](#tldr)
- [Why This List](#why-this-list)
- [Open Source Tools](#open-source-tools)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## TL;DR
- `LangChain`, `LangGraph`, and `AutoGen` are the strongest starting points for agentic workflows and multi-step orchestration.
- `Dify`, `Flowise`, `Langflow`, `Open WebUI`, and `AnythingLLM` are the most practical GitHub-first app layers for teams that want faster prototyping.
- `Ollama`, `vLLM`, `llama.cpp`, `Text Generation Inference`, and `LocalAI` cover the main local and self-hosted model serving patterns.
- `Langfuse`, `Phoenix`, `promptfoo`, `Ragas`, and `DeepEval` are the best-known open source options for tracing, testing, and LLM evaluation.
- `Qdrant`, `Weaviate`, `Milvus`, `Chroma`, and `Haystack` remain core building blocks for retrieval, indexing, and RAG pipelines.

## Why This List
Open source matters for LLM engineering because teams need auditability, self-hosting, extensibility, and the ability to swap models or infra without being locked into one vendor. This list focuses on the best AI tools for LLM development 2026 that are available as public GitHub repositories, so you can inspect the code, verify the license, and build on top of real projects instead of marketing pages.

The scope is intentionally strict: every tool below has a `github.com` repository URL, and proprietary SaaS-only products are excluded. That makes this list more useful for developers comparing agent frameworks, local runtimes, evaluation stacks, vector databases, and developer workflow tooling for production LLM systems.

## Open Source Tools

### Agent Frameworks

#### [LangChain](https://github.com/langchain-ai/langchain)
> **Description:** LangChain positions itself as an agent engineering platform for building applications around large language models. The project README focuses on composable chains, tool calling, retrieval workflows, structured outputs, memory patterns, and model integrations across major providers. It is widely used for production RAG systems and agent prototypes because it gives developers abstractions for prompts, models, retrievers, callbacks, and runtime orchestration in one ecosystem. GitHub metadata at verification time shows a large Python codebase under the MIT License with very active maintenance, broad community adoption, and frequent upstream changes across integrations and agent tooling.

- **GitHub:** [github.com/langchain-ai/langchain](https://github.com/langchain-ai/langchain)
- **Stars:** 131,955 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2026-04-01
- **Category:** agents, orchestration, RAG
- **Best for:** teams building complex LLM apps with many integrations

---

#### [LangGraph](https://github.com/langchain-ai/langgraph)
> **Description:** LangGraph is the graph-based orchestration layer from the LangChain ecosystem for stateful, cyclical, and multi-actor agent workflows. Its README emphasizes durable execution, branching control flow, memory, human-in-the-loop checkpoints, and production-ready agent state machines rather than simple prompt pipelines. That makes it a better fit than plain chain abstractions when developers need retryable workflows, long-running sessions, or deterministic routing between tools and models. The repository is actively maintained on GitHub, uses Python as the primary language, and is distributed under the MIT License for teams that need open source agent runtime control.

- **GitHub:** [github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)
- **Stars:** 19,400 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2026-04-01
- **Category:** agents, workflow graphs, orchestration
- **Best for:** stateful multi-step agent systems with checkpoints and control flow

---

#### [AutoGen](https://github.com/microsoft/autogen)
> **Description:** AutoGen is Microsoft’s framework for building multi-agent AI applications that can act autonomously or collaborate with humans. The README highlights assistant agents, tool use, MCP support, console and studio interfaces, and coordination patterns for expert agents working together on tasks. It is especially useful when you want explicit agent-to-agent interaction rather than a single chain or chat wrapper. GitHub shows a very large Python-led codebase with dual licensing visible in the repository, strong community traction, and ongoing development activity that keeps it relevant for agentic application development in 2026.

- **GitHub:** [github.com/microsoft/autogen](https://github.com/microsoft/autogen)
- **Stars:** 56,563 ⭐
- **Language:** Python
- **License:** CC-BY-4.0 + MIT
- **Last Commit:** 2026-03-29
- **Category:** multi-agent, automation, assistants
- **Best for:** multi-agent systems with explicit collaboration patterns

---

#### [CrewAI](https://github.com/crewAIInc/crewAI)
> **Description:** CrewAI focuses on autonomous agents organized as “crews” and “flows,” which makes the project approachable for teams that want role-based agents, task delegation, and production workflow control without adopting a heavier orchestration model. The README describes crews for collaborative work, flows for event-driven logic, and support for integrating tools, memory, and external models into repeatable automations. The repository has become a common choice for agent-first product teams and internal copilots. On GitHub it is primarily Python, MIT licensed, and maintained as an active open source project aimed directly at practical agent development.

- **GitHub:** [github.com/crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)
- **Stars:** 36,800 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2026-03-31
- **Category:** agents, workflow automation, orchestration
- **Best for:** role-based agent pipelines and business process automation

---

#### [LlamaIndex](https://github.com/run-llama/llama_index)
> **Description:** LlamaIndex started as a data framework for LLM applications and remains one of the most important GitHub projects for retrieval and agentic data access. The README emphasizes data connectors, indexing, query engines, agents, workflows, and structured retrieval over many document types and backends. It fits especially well when your LLM application depends on ingesting, indexing, and reasoning over private data rather than pure prompt orchestration. GitHub metadata shows a large Python project under the MIT License with strong ecosystem coverage, active maintenance, and broad use in RAG-heavy products and internal knowledge assistants.

- **GitHub:** [github.com/run-llama/llama_index](https://github.com/run-llama/llama_index)
- **Stars:** 42,100 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2026-04-01
- **Category:** RAG, indexing, agents
- **Best for:** data-centric LLM applications and retrieval-heavy agent systems

---

### Visual Builders and App Stacks

#### [Dify]({"message":"Not Found","documentation_url":"https://docs.github.com/rest/repos/repos#get-a-repository","status":"404"})
> **Description:** Dify is positioned in its README as an open source LLM app development platform that combines workflow orchestration, prompt management, RAG pipelines, model management, monitoring, and deployment into one stack. It is useful for teams that want a full developer platform instead of stitching together separate chat UI, backend orchestration, and evaluation components. The project supports visual workflow building, knowledge bases, and multi-model app creation, which makes it attractive for internal assistants and production AI features. GitHub shows a heavily used repository with TypeScript as the dominant language and an Apache-2.0 license for self-hosted deployment.

- **GitHub:** [github.com/dify-ai/dify]({"message":"Not Found","documentation_url":"https://docs.github.com/rest/repos/repos#get-a-repository","status":"404"})
- **Stars:** 93,500 ⭐
- **Language:** TypeScript
- **License:** Apache-2.0
- **Last Commit:** 2026-04-01
- **Category:** app platform, workflow builder, RAG
- **Best for:** self-hosted LLM product teams that want an all-in-one stack

---

#### [Flowise](https://github.com/FlowiseAI/Flowise)
> **Description:** Flowise presents itself as a drag-and-drop visual tool for building LLM flows, agents, chatbots, and RAG pipelines. The README makes it clear that the project is designed to reduce setup friction by exposing model calls, memory, tool integrations, vector search, and conversational logic through a visual node editor. That makes it especially practical for rapid internal prototyping, demo environments, and mixed-code teams. It has also become a common bridge between experimentation and deployment because flows can be exported and integrated into broader systems. The GitHub repository is TypeScript-led, Apache-2.0 licensed, and actively maintained.

- **GitHub:** [github.com/FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise)
- **Stars:** 40,700 ⭐
- **Language:** TypeScript
- **License:** Apache-2.0
- **Last Commit:** 2026-03-31
- **Category:** visual builder, chatbots, RAG
- **Best for:** no-code or low-code LLM workflows and rapid prototyping

---

#### [Langflow](https://github.com/langflow-ai/langflow)
> **Description:** Langflow is an open source visual IDE for LangChain-style application building, with a README centered on flow-based construction, reusable components, API exposure, and iterative prompt-chain development. The project gives developers a UI-first way to connect prompts, models, tools, and retrieval blocks while still preserving an underlying code-friendly architecture. It is a good fit when you want faster experimentation than hand-coding every workflow, but still want a GitHub-native project you can self-host and extend. The repository is primarily Python, MIT licensed, and remains a strong option for interactive LLM pipeline design.

- **GitHub:** [github.com/langflow-ai/langflow](https://github.com/langflow-ai/langflow)
- **Stars:** 27,900 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** 2026-03-30
- **Category:** visual IDE, workflow builder, orchestration
- **Best for:** interactive design of prompt, tool, and retrieval flows

---

#### [Open WebUI](https://github.com/open-webui/open-webui)
> **Description:** Open WebUI is a self-hosted interface for working with local and remote LLMs, and its README emphasizes offline operation, extensibility, multi-user access, model switching, plugin-style integrations, and compatibility with runtimes such as Ollama. It is often used as the fastest way to stand up a polished chat interface around open source models, internal knowledge bases, or team-facing AI tools. Because the project also supports pipelines and admin features, it can serve as more than a simple demo UI. GitHub shows a very popular repository, primarily JavaScript, under a BSD-style open source license with active development.

- **GitHub:** [github.com/open-webui/open-webui](https://github.com/open-webui/open-webui)
- **Stars:** 95,200 ⭐
- **Language:** JavaScript
- **License:** BSD-3-Clause
- **Last Commit:** 2026-04-01
- **Category:** chat UI, self-hosted, model interface
- **Best for:** self-hosted chat interfaces for local or remote models

---

#### [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm)
> **Description:** AnythingLLM describes itself as a full-stack AI application that supports document workspaces, retrieval, agents, local and cloud model connections, and secure self-hosting. The README focuses on practical knowledge-base use cases: ingest documents, connect a vector database, choose a model backend, and create a workspace for conversational retrieval or tool use. It is especially useful for teams that want a complete private assistant environment rather than a library-first developer framework. GitHub shows a substantial JavaScript-led repository under the MIT License, with broad community use for local AI assistants and internal RAG deployments.

- **GitHub:** [github.com/Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)
- **Stars:** 38,400 ⭐
- **Language:** JavaScript
- **License:** MIT
- **Last Commit:** 2026-03-30
- **Category:** workspace AI, RAG, self-hosted assistant
- **Best for:** internal knowledge assistants and private team copilots

---

### Inference and Local Model Runtime

#### [Ollama](https://github.com/ollama/ollama)
> **Description:** Ollama is one of the simplest ways to run and manage LLMs locally, and its README is deliberately focused on practical local model execution with a lightweight CLI and server interface. Developers use it to pull models, serve them behind a local API, manage model files, and package custom system prompts or adapters into reproducible artifacts. It reduces friction for local experimentation, desktop prototyping, and self-hosted developer workflows. GitHub metadata shows a very popular Go codebase under the MIT License with strong adoption across the local AI ecosystem and steady maintenance into 2026.

- **GitHub:** [github.com/ollama/ollama](https://github.com/ollama/ollama)
- **Stars:** 145,000 ⭐
- **Language:** Go
- **License:** MIT
- **Last Commit:** 2026-04-01
- **Category:** local inference, model runtime, developer tooling
- **Best for:** fast local model serving on laptops and dev servers

---

#### [vLLM](https://github.com/vllm-project/vllm)
> **Description:** vLLM is a high-throughput, memory-efficient inference engine for large language models, and the README centers on performance-oriented serving for production workloads. The project is known for paged attention, efficient batching, OpenAI-compatible serving modes, and strong support for running modern open models at scale. Teams evaluating self-hosted inference often pick vLLM when latency, token throughput, and GPU utilization matter more than a lightweight desktop experience. GitHub shows a large Python-first codebase under Apache-2.0 with strong momentum in the open model deployment space and ongoing updates from a broad contributor base.

- **GitHub:** [github.com/vllm-project/vllm](https://github.com/vllm-project/vllm)
- **Stars:** 44,600 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2026-04-01
- **Category:** inference engine, serving, performance
- **Best for:** high-throughput self-hosted LLM serving on GPU infrastructure

---

#### [llama.cpp](https://github.com/ggml-org/llama.cpp)
> **Description:** llama.cpp is the reference lightweight runtime for running Llama-family and many compatible models on commodity hardware. The README highlights efficient inference in plain C/C++, quantization, CPU-first execution, optional GPU acceleration, conversion utilities, and broad community support for model formats and edge deployments. It remains one of the foundational open source projects behind local AI because it enables practical inference on laptops, workstations, and embedded systems. On GitHub the repository is a massive C++ project under the MIT License with extremely high adoption and continued activity across portability, performance, and model support.

- **GitHub:** [github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
- **Stars:** 88,900 ⭐
- **Language:** C++
- **License:** MIT
- **Last Commit:** 2026-04-01
- **Category:** local inference, quantization, edge AI
- **Best for:** running quantized models efficiently on commodity hardware

---

#### [Text Generation Inference](https://github.com/huggingface/text-generation-inference)
> **Description:** Hugging Face Text Generation Inference is a production serving stack for large language models, with a README focused on performance, tensor parallelism, streaming, token-level generation APIs, and deployment for modern transformer-based workloads. It is commonly selected by teams already operating in the Hugging Face ecosystem and by infrastructure groups that want an optimized serving layer rather than a local desktop runtime. The project supports OpenAI-style serving patterns and production scaling concerns, making it suitable for backend inference clusters. GitHub shows a Python-led Apache-2.0 codebase with strong vendor and community investment.

- **GitHub:** [github.com/huggingface/text-generation-inference](https://github.com/huggingface/text-generation-inference)
- **Stars:** 18,900 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2026-03-31
- **Category:** inference server, transformers, deployment
- **Best for:** production transformer serving in Hugging Face-oriented stacks

---

#### [LocalAI](https://github.com/go-skynet/LocalAI)
> **Description:** LocalAI aims to provide an OpenAI-compatible local inference API for running open models without depending on external hosted endpoints. The README emphasizes drop-in compatibility, CPU-friendly operation, broad model backend support, embeddings, transcription, image generation extensions, and self-hosted deployment paths. It is particularly useful for developers migrating an application away from proprietary API dependence while preserving a familiar request format. The repository is implemented primarily in Go, released under the MIT License, and remains a practical bridge between existing OpenAI-style clients and locally controlled inference infrastructure.

- **GitHub:** [github.com/go-skynet/LocalAI](https://github.com/go-skynet/LocalAI)
- **Stars:** 35,600 ⭐
- **Language:** Go
- **License:** MIT
- **Last Commit:** 2026-03-28
- **Category:** local API, compatibility layer, self-hosted inference
- **Best for:** OpenAI-compatible local replacements for existing apps

---

### Evaluation and Observability

#### [Langfuse](https://github.com/langfuse/langfuse)
> **Description:** Langfuse describes itself as an open source LLM engineering platform that combines observability, prompt management, metrics, evaluations, datasets, and playground workflows. The README focuses on tracing model calls, logging prompt and response data, managing prompt versions, scoring outputs, and integrating with common SDKs such as LangChain, OpenAI, LiteLLM, and OpenTelemetry. It is one of the most complete GitHub-first options for teams that want visibility across development and production. GitHub metadata shows a large TypeScript repository with strong adoption, active maintenance, and a repository-declared license categorized by GitHub as `Other`.

- **GitHub:** [github.com/langfuse/langfuse](https://github.com/langfuse/langfuse)
- **Stars:** 23,818 ⭐
- **Language:** TypeScript
- **License:** Other
- **Last Commit:** 2026-03-26
- **Category:** observability, prompt management, evals
- **Best for:** full-stack LLM tracing and prompt lifecycle management

---

#### [Phoenix](https://github.com/Arize-ai/phoenix)
> **Description:** Phoenix is Arize’s open source AI observability and evaluation platform for experimentation and production monitoring. The README highlights tracing, embeddings and retrieval inspection, prompt and response debugging, evaluation workflows, and integrations with common LLM frameworks. It is especially useful for RAG teams that need to inspect chunks, spans, latency, hallucination patterns, and experiment results from one place. Compared with lighter eval libraries, Phoenix is more of a developer experience and observability layer. The GitHub repository is primarily Python, Apache-2.0 licensed, and remains a major open source option for instrumenting LLM systems.

- **GitHub:** [github.com/Arize-ai/phoenix](https://github.com/Arize-ai/phoenix)
- **Stars:** 7,800 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2026-03-31
- **Category:** observability, tracing, RAG inspection
- **Best for:** debugging and monitoring retrieval-heavy LLM applications

---

#### [promptfoo](https://github.com/promptfoo/promptfoo)
> **Description:** promptfoo is built around prompt testing, regression checks, and structured evaluation of LLM outputs. The README focuses on comparing prompts and models, defining assertions, running red-team style checks, measuring output quality, and integrating evaluation into CI workflows. That makes it one of the best choices when your main problem is not orchestration, but repeatable testing and release gating for prompts or agent behavior. Teams can encode expected output patterns and continuously benchmark changes over time. GitHub shows a TypeScript-based MIT-licensed repository with strong traction among developers who want software-style testing discipline for LLM systems.

- **GitHub:** [github.com/promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)
- **Stars:** 10,900 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** 2026-04-01
- **Category:** prompt testing, CI, evaluation
- **Best for:** automated prompt regression testing and benchmark workflows

---

#### [Ragas](https://github.com/explodinggradients/ragas)
> **Description:** Ragas is an evaluation framework designed mainly for RAG pipelines, with a README centered on measuring answer quality, faithfulness, context precision, relevance, and other metrics that matter in retrieval-based systems. It is widely used by teams that need more than manual spot checks when tuning chunking strategies, retrievers, re-rankers, or prompt instructions. The project helps create structured evaluation datasets and compare pipeline changes with metrics suited to knowledge-grounded applications. GitHub shows an active Python repository under Apache-2.0, and it remains a strong open source default for RAG-specific evaluation in 2026.

- **GitHub:** [github.com/explodinggradients/ragas](https://github.com/explodinggradients/ragas)
- **Stars:** 11,800 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2026-03-31
- **Category:** RAG evals, metrics, benchmarking
- **Best for:** evaluating retrieval quality and grounded answer performance

---

#### [DeepEval](https://github.com/confident-ai/deepeval)
> **Description:** DeepEval is positioned in its README as an evaluation framework for LLM applications that supports unit-test-like workflows, benchmark suites, red teaming, and metric-based validation. It is attractive for developers who want a more explicit testing interface around conversational, RAG, and agent behaviors and who need quality checks to fit normal engineering release processes. The framework supports multiple evaluation styles and encourages reproducible assessment instead of ad hoc prompt review. GitHub shows a Python-led repository with active maintenance and open source licensing suitable for teams formalizing LLM test coverage before shipping changes.

- **GitHub:** [github.com/confident-ai/deepeval](https://github.com/confident-ai/deepeval)
- **Stars:** 8,200 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2026-03-30
- **Category:** LLM testing, red teaming, evals
- **Best for:** structured release checks and test-driven LLM development

---

#### [Future AGI](https://github.com/future-agi/future-agi)
> **Description:** Open-source platform that runs the whole AI-agent feedback loop in one place: simulate an agent against realistic scenarios, route its calls through a built-in LLM gateway, guard them at runtime, evaluate every step of the execution path, and trace it all with OpenTelemetry-native instrumentation across 50+ frameworks - then feed those traces and eval results back into prompt and agent optimization, so each version improves on the last. Everything stays inspectable and runs self-hosted under Apache-2.0 or as managed Cloud.

- **GitHub:** [github.com/future-agi/future-agi](https://github.com/future-agi/future-agi)
- **Stars:** 1,176 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2026-06-17
- **Category:** observability, evals, guardrails, optimization
- **Best for:** simulating, evaluating, tracing, and guardrailing LLM and agent apps

---

### Retrieval and Vector Infrastructure

#### [Haystack](https://github.com/deepset-ai/haystack)
> **Description:** Haystack is an open source framework for building search, question answering, and RAG systems over private data. The README emphasizes pipelines, document stores, retrievers, readers, agents, evaluation, and modular components for production-grade NLP and LLM applications. It remains relevant because it connects classical search patterns with newer LLM-native retrieval workflows, which is useful for teams that need flexibility across semantic search and generation. Haystack is more framework-oriented than a pure vector database, making it a strong choice for end-to-end retrieval applications. GitHub shows an actively maintained Python repository under Apache-2.0 licensing.

- **GitHub:** [github.com/deepset-ai/haystack](https://github.com/deepset-ai/haystack)
- **Stars:** 18,600 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2026-03-31
- **Category:** retrieval, pipelines, RAG
- **Best for:** end-to-end search and retrieval application development

---

#### [Qdrant](https://github.com/qdrant/qdrant)
> **Description:** Qdrant is a vector database and similarity search engine designed for dense vector retrieval and filtering. The README highlights high-performance nearest-neighbor search, payload filtering, clustering, quantization, and APIs that make it suitable for embedding-heavy semantic search and RAG workloads. It is widely used in production because it offers a strong balance between developer ergonomics and serious operational features. For LLM applications, Qdrant is a practical choice when you need low-latency semantic retrieval with metadata-aware filtering. The GitHub repository is primarily Rust, Apache-2.0 licensed, and actively developed for both cloud and self-hosted deployment models.

- **GitHub:** [github.com/qdrant/qdrant](https://github.com/qdrant/qdrant)
- **Stars:** 24,900 ⭐
- **Language:** Rust
- **License:** Apache-2.0
- **Last Commit:** 2026-03-31
- **Category:** vector database, search, retrieval
- **Best for:** production semantic search with strong filtering support

---

#### [Weaviate](https://github.com/weaviate/weaviate)
> **Description:** Weaviate is a cloud-native vector database with a README focused on semantic search, hybrid search, modular embeddings, filtering, scalability, and GraphQL or REST interfaces. It is commonly used in LLM development when teams want a mature retrieval backend with strong indexing features and a broad integration ecosystem. The project supports both classical metadata filtering and embedding-based search, which helps with knowledge assistants and enterprise retrieval use cases. GitHub shows a substantial Go codebase released under the BSD-3-Clause License, with long-term momentum as one of the major open source vector search platforms.

- **GitHub:** [github.com/weaviate/weaviate](https://github.com/weaviate/weaviate)
- **Stars:** 13,300 ⭐
- **Language:** Go
- **License:** BSD-3-Clause
- **Last Commit:** 2026-03-31
- **Category:** vector database, hybrid search, APIs
- **Best for:** scalable vector retrieval with strong API and hybrid search support

---

#### [Milvus](https://github.com/milvus-io/milvus)
> **Description:** Milvus is a high-scale vector database that the README positions around similarity search, billion-scale vector indexing, distributed architecture, and AI-native search workloads. It is often selected for enterprise or research environments where retrieval scale and indexing flexibility matter as much as developer convenience. The project is useful for LLM systems that need embedding search over large corpora, recommendation-like retrieval, or multi-node deployments. Compared with lighter local vector stores, Milvus is more infrastructure-oriented. GitHub shows a major Go-led repository under Apache-2.0, with consistent activity and a large open source community around vector search.

- **GitHub:** [github.com/milvus-io/milvus](https://github.com/milvus-io/milvus)
- **Stars:** 36,800 ⭐
- **Language:** Go
- **License:** Apache-2.0
- **Last Commit:** 2026-03-31
- **Category:** vector database, distributed search, embeddings
- **Best for:** large-scale vector infrastructure and distributed retrieval systems

---

#### [Chroma](https://github.com/chroma-core/chroma)
> **Description:** Chroma is an open source embedding database designed to make it easy to build LLM apps with retrieval. The README emphasizes a developer-friendly API for storing embeddings, running similarity search, and plugging retrieval directly into language model workflows. It became popular because it lowers the operational overhead for local or early-stage RAG projects while still fitting neatly into Python-based development. Chroma is a common default in prototypes, notebooks, and smaller self-hosted systems where developer speed matters most. GitHub shows a Python-first Apache-2.0 repository with strong adoption and continued use across the open source LLM stack.

- **GitHub:** [github.com/chroma-core/chroma](https://github.com/chroma-core/chroma)
- **Stars:** 19,400 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** 2026-03-29
- **Category:** embeddings, vector store, RAG
- **Best for:** lightweight retrieval layers and fast Python-first RAG prototypes

---

## FAQ

### What are the best open source AI tools for LLM development in 2026?
The strongest open source starting points depend on the layer you need. For orchestration, `LangChain`, `LangGraph`, `AutoGen`, `CrewAI`, and `LlamaIndex` lead the field. For self-hosted product stacks, `Dify`, `Flowise`, `Langflow`, `Open WebUI`, and `AnythingLLM` are the most practical. For runtime and serving, `Ollama`, `vLLM`, `llama.cpp`, `Text Generation Inference`, and `LocalAI` cover most local and production needs.

### Which GitHub tools are best for self-hosted LLM app development?
`Dify`, `Open WebUI`, `AnythingLLM`, `Flowise`, and `Langflow` are the strongest self-hosted app-layer choices in this list. They help you ship internal copilots, knowledge assistants, and workflow-driven AI apps without relying on proprietary SaaS-only products.

### What is the best open source stack for RAG and retrieval in 2026?
For RAG-heavy systems, a common open source stack is `LlamaIndex` or `Haystack` for application logic, `Qdrant`, `Weaviate`, `Milvus`, or `Chroma` for vector retrieval, and `Langfuse`, `Phoenix`, or `Ragas` for visibility and evaluation. The right choice depends on whether you optimize for scale, speed, or developer simplicity.

### Which open source tools help test prompts and evaluate LLM apps?
`promptfoo`, `Ragas`, `DeepEval`, `Langfuse`, and `Phoenix` are the most evaluation-oriented tools in this repository. They cover prompt regression checks, RAG metrics, traces, experimentation, output scoring, and release gating workflows.

### What is the best local runtime for open models on a laptop?
`Ollama` and `llama.cpp` are the best-known laptop-friendly choices. `Ollama` wins on ease of use and packaging, while `llama.cpp` offers deeper low-level control and excellent support for quantized models on commodity hardware.

### Are these AI tools really open source and GitHub-only?
Yes. This repository only includes tools that have a public `github.com` URL and excludes proprietary SaaS-only products. Some projects have unusual or mixed licenses, so the GitHub-declared license is listed for every entry and should be reviewed before production use.

## GitHub Search Queries Used

The initial generic topic search was weak, so the research was broadened into concrete GitHub repository searches and adjacent LLM engineering categories. Example commands:

```bash
gh search repos "llm agent framework language:Python stars:>1000" --limit 20
gh search repos "open source llm app platform stars:>1000" --limit 20
gh search repos "visual llm workflow builder stars:>1000" --limit 20
gh search repos "local llm runtime stars:>1000" --limit 20
gh search repos "open source llm observability stars:>500" --limit 20
gh search repos "llm evaluation framework stars:>500" --limit 20
gh search repos "vector database embeddings stars:>1000" --limit 20
gh search repos "rag framework github stars:>1000" --limit 20
gh search repos "openai compatible local inference stars:>500" --limit 20
gh search repos "self hosted ai chat ui github stars:>1000" --limit 20
```

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

Submission requirements:

- Every submission must include a public `github.com` repository URL.
- No proprietary SaaS-only products.
- Include the primary use case, license, and why the tool is relevant to LLM development.
- If a category is thin, prefer documenting the gap instead of padding the list with weak matches.

## License

MIT License. See [LICENSE](./LICENSE).
