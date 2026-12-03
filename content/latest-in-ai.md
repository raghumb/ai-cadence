# Latest in AI

Discover the innovations and developments shaping the future of AI — thoughtfully explored and carefully curated.

## 01 December 2026
### ✨ Amazon Ergo – Open-Weight Frontier Model for Agentic Coding
*![Category](https://img.shields.io/badge/AI_Models-0D9488)* 

Amazon has entered the frontier open-weight model race with **Ergo**, an agentic reasoning model developed by Amazon Frontier Model Research (FMR). Unlike general-purpose conversational models, Ergo is purpose-built for software engineering, enterprise agents, and complex, long-running workflows.

What makes Ergo particularly interesting is its combination of scale and inference efficiency. It uses a **Mixture-of-Experts (MoE)** architecture with 1.1 trillion total parameters, activating just 55 billion per token. It supports a 1-million-token context window and up to 128K output tokens.

A few highlights:

- **Agentic coding:** Strong performance on DeepSWE, FrontierSWE v2, Terminal-Bench 4.0 and other coding benchmarks.
- **Inference speed:** Over 400 output tokens/sec on Amazon Bedrock using Trainium3.
- **Cost efficiency:** $1 per million input tokens and $3 per million output tokens.
- **Open weights:** Download, self-host, fine-tune and customize, including commercial applications under Amazon's open-weights license.
- **Agent ecosystem:** Available through Amazon Bedrock and Kiro, with support for workflows involving Codex, Claude Code and OpenCode.

An especially interesting development is its Turbo mode, which combines Trainium3 with specialized SRAM-based Trainium3SR hardware to reach a claimed 2,200 output tokens/sec in limited preview.

**Why it matters:**

Amazon is making a strategic move beyond providing infrastructure for third-party foundation models. With Ergo, it is combining its own frontier model, custom AI silicon, and cloud inference infrastructure into an integrated platform for agentic workloads.

The bigger takeaway: the competition is increasingly shifting from building models that generate impressive responses to building models that can reliably execute complex, multi-step work at speed and economically.

**Explore:**
- [Official announcement – Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo)
- [Amazon Ergo on Amazon Bedrock](https://aws.amazon.com/products/ergo/)
- [Model card and technical specifications](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)

---

## 30 November 2026
### ✨ Mistral Multimodal Embed (Clipstral) — One Embedding Space for Images, Videos and Text
*![Category](https://img.shields.io/badge/AI_Models-0D9488)* 

Mistral introduces **Multimodal Embed (Clipstral)**, an open-weight 1.24B-parameter embedding model that brings images, videos and multilingual text into a shared 1,024-dimensional embedding space. This enables something particularly useful: searching videos and images using natural-language queries, finding visually similar content using an image, and even performing zero-shot classification without training a dedicated classifier.

What makes Clipstral interesting is how it handles real-world media. Its vision encoder supports native image resolutions and aspect ratios, its video encoder captures relationships across frames, and its multilingual text encoder supports arbitrary-length text without a fixed context limit. Mistral reports strong image and video retrieval performance against considerably larger open-weight models.

**Why it matters:** Multimodal RAG no longer needs to be limited to text extracted from images or video transcripts. Clipstral enables direct cross-modal retrieval, opening up possibilities for visual knowledge bases, enterprise video search, industrial inspection, media discovery and dataset curation. Its Apache 2.0 licence and ability to run on-premises or in a private VPC also make it interesting for enterprise adoption.

**Explore:**
- [Official announcement](https://mistral.ai/news/mistral-multimodal-embed/)
- [GitHub – Implementation and demos](https://github.com/mistral/mistral-multimodal-embed)
- [Hugging Face – Model weights](https://huggingface.co/mistralai/mistral-multimodal-embed-1B)
- [Technical documentation](https://docs.mistral.ai/models/mistral-multimodal-embed)

---

## 27 November 2026
### ✨ The Agent Lake – LangChain's Vision for Continuous Agent Improvement
*![Category](https://img.shields.io/badge/AI_Infrastructure-0D9488)*

LangChain introduces the concept of an **Agent Lake**, a platform architecture that treats agent execution traces and outcomes as valuable enterprise data. As agents move into production, their interactions generate enormous volumes of execution trajectories, tool calls, model decisions and user feedback. Rather than treating these traces merely as debugging logs, the Agent Lake makes them a foundation for continuously improving agents.

Built around LangSmith and its purpose-built SmithDB trace database, the architecture combines trace storage with intelligent compute. This includes online evaluators and natural-language search to identify problematic executions, Insights to discover usage patterns, LangSmith Engine to diagnose recurring failures and propose code fixes, and SmithTune to fine-tune models using successful agent trajectories.

The bigger idea is a shift from agent observability to agent improvement: production experiences become a feedback loop for identifying weaknesses, fixing agent behaviour and improving models over time.

**References:**
- [The Agent Lake – LangChain](https://www.langchain.com/blog/the-agent-lake)
- [LangSmith Documentation](https://docs.langchain.com/langsmith/home)

---

## 26 November 2026
### ✨ Humanity's First Exam (HFE) – Testing the Reliability of AI Models
*![Category](https://img.shields.io/badge/AI_Research-0D9488)*

Google DeepMind has introduced **Humanity's First Exam (HFE)**, a benchmark designed to measure whether AI models can consistently answer simple, everyday questions correctly — not just solve them once.

Unlike traditional benchmarks that focus on complex mathematics, coding or scientific reasoning, HFE targets foundational capabilities that humans generally find straightforward. It contains 544 text and image prompts across 20 capabilities, organised into 136 families of related questions. Each family contains four variations of a question, testing whether a model can maintain accuracy when wording, inputs or visual details change.

What makes HFE particularly interesting is its emphasis on consistency. Models are evaluated using repeated independent attempts, measuring both the probability of getting an answer right at least once (pass@k) and the probability of getting every attempt right (pass^k). This exposes a reliability gap that conventional accuracy scores can hide.

The benchmark also uses human reviewers to screen the original questions, ensuring they are genuinely straightforward for people. Google DeepMind has released a public subset of 112 questions on Kaggle, retaining the remaining questions as a private evaluation set.

HFE is a useful reminder that AI progress should not be measured solely by how difficult a problem a model can solve, but also by how reliably it handles the ordinary tasks we trust it with.

**References:**
- [Humanity's First Exam – Kaggle Benchmark and Leaderboard](https://www.kaggle.com/benchmarks/deepmind/hfe)
- [Google DeepMind – Official Announcement](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/)
- [Technical Paper – Humanity's First Exam](https://storage.googleapis.com/deepmind-media/papers/hfe_tech_paper.pdf)
- [Kaggle – Public Dataset](https://www.kaggle.com/datasets/deepmind/hfe-public)

---

## 25 November 2026
### ✨ Skills over MCP — Bringing Agent Skills to MCP Servers
*![Category](https://img.shields.io/badge/AI_Infrastructure-0D9488)*

The Model Context Protocol (MCP) is evolving beyond connecting agents to tools and data. The new **Skills over MCP** extension introduces a standardized way for MCP servers to distribute agent skills alongside their tools. Instead of manually installing and maintaining separate `SKILL.md` files across different agent environments, compatible clients can discover and load skills directly from MCP servers when needed.

Based on SEP-2640, the extension uses MCP resources and introduces `skills/list` and `skills/get` for skill discovery and retrieval. This enables organizations to centrally distribute reusable workflows, domain expertise, and operational playbooks while keeping them synchronized with the tools they describe.

This is particularly interesting for enterprise AI adoption: an organization can distribute not just *what an agent can do* through tools, but also *how it should do it* through centrally maintained skills. Anthropic announced public beta support in Claude and Claude Code on November 24, 2026, while Microsoft has also introduced support in VS Code 1.147+.

**References:**
- [Anthropic – Skills over MCP, Tasks and more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)
- [MCP – Skills Extension (SEP-2640)](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2640-skills-extension.md)
- [Microsoft – Skills over MCP in VS Code](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/skills-over-mcp-are-now-available-in-vs-code/4574580)
- [MCP Skills Extension – Specification](https://skills.extensions.modelcontextprotocol.io/)

---
## 24 November 2026
### ✨ Tool Retrieval in Gemini API — Dynamic Tool Discovery for Scalable Agents
*![Category](https://img.shields.io/badge/AI_Infrastructure-0D9488)*

As AI agents grow to use dozens or even hundreds of tools, including every tool's complete parameter schema in every request creates significant context overhead. Google has introduced **Tool Retrieval** in the Gemini API to address this problem. Instead of loading all tool definitions upfront, agents can discover tools and retrieve their full parameter schemas only when required.

Developers can enable this through a `tool_search` tool and the `defer_loading: true` attribute on functions they want to load on demand. Gemini initially sees the names and descriptions of deferred tools. When it identifies a relevant tool, the API retrieves its full schema and proceeds with function calling within the same request. This reduces unnecessary schema tokens and helps maintain tool-selection accuracy as tool libraries grow.

An interesting aspect is that Tool Retrieval also supports remote MCP servers, allowing agents to connect to large MCP tool collections without loading every exposed tool definition upfront. Google also supports client-side retrieval, enabling applications to search their own tool registries, embedding indexes, or permission-filtered tool catalogs.

This is an important development for agent architecture: **moving from static tool registration towards dynamic, context-aware tool discovery.** It could make large enterprise agent ecosystems considerably more scalable.

**References:**
- [Google — Introducing Tool Retrieval in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)
- [Gemini API — Tool Retrieval Documentation](https://ai.google.dev/gemini-api/docs/tool-retrieval)

---
## 23 November 2026
### ✨ ARISE — Self-Evolving Memory for Enterprise Agents
*![Category](https://img.shields.io/badge/AI_Research-0D9488)*

Traditional AI agents largely depend on predefined instructions, tools, and static memory. When an agent makes a mistake, developers often need to revisit prompts, modify workflows, or introduce additional logic. **ARISE (Agent Refinement through Iterative Self-Evaluation)** proposes a different approach: allowing agents to learn from their own execution failures by evolving their memory, without retraining the underlying model or changing its tools and workflow logic.

The architecture introduces two complementary memory layers. **Micro memory** stores task-specific corrections derived from individual failures and retrieves relevant corrections for similar future tasks. **Macro memory** consolidates these individual lessons into a small set of generalized rules that are injected into subsequent agent executions. An LLM, either the deployed model itself or a stronger teacher model, analyzes failed execution traces and generates scoped corrections.

What makes ARISE particularly interesting is its validation mechanism. New memory rules are not automatically accepted. Candidate updates are evaluated against held-out validation tasks, and only improvements that clear the accuracy threshold are retained. This prevents unrestricted memory accumulation and provides a controlled mechanism for continuous agent improvement.

The research evaluates ARISE across 14 enterprise workflow domains using five different models. The teacher-guided implementation reports a **10.9 percentage-point accuracy improvement on SOP-Bench** and **5.8 percentage points on τ²-Bench** over the baseline. Even the self-guided version, where the deployment model learns from its own failures, achieves a 10.0-point improvement on SOP-Bench.

ARISE is an interesting step towards production-oriented self-evolving agents. Rather than making agents increasingly complex through additional tools or fine-tuning, it demonstrates how accumulated operational experience can become reusable, validated procedural knowledge. Its emphasis on bounded memory and validation gates is especially relevant to enterprise deployments, although accuracy validation alone does not establish memory safety or policy compliance.

**References:**
- [ARISE — Original Research Paper (arXiv)](https://arxiv.org/abs/2611.23588)
- [ARISE — PDF](https://arxiv.org/pdf/2611.23588)

---

## 20 November 2026
### ✨ Google Agent Substrate — Infrastructure for Running Millions of AI Agents
*![Category](https://img.shields.io/badge/AI_Infrastructure-0D9488)*

Google is taking agent infrastructure a step beyond traditional container orchestration with **Agent Substrate**, an open-source runtime purpose-built for running millions of stateful AI agents securely and efficiently.

Traditional Kubernetes Pods consume resources even when agents are idle, waiting for LLM responses, tool calls, or human intervention. Agent Substrate introduces an actor-based architecture that separates an agent's state from its underlying compute resources. When an agent becomes idle, its memory and filesystem state can be snapshotted, freeing compute resources. When needed again, the agent can resume in under 500 milliseconds.

Built on Kubernetes, it combines reusable worker pools, isolated execution environments, identity-aware gateways, and support for gVisor and microVMs. The project reached version 1.0 and became generally available on GKE in November 2026. Google has also donated Agent Substrate and gVisor to the CNCF Sandbox, encouraging vendor-neutral community development.

**Why it matters:** As enterprises move from individual AI assistants to fleets of autonomous agents, infrastructure must evolve beyond simply hosting containers. Agent Substrate introduces an important architectural building block for secure, stateful, high-density agent execution.

**References:**
- [Google Open Source – Introducing Agent Substrate and CNCF donation](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)
- [Google Cloud – Open infrastructure for autonomous agents](https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf)
- [GitHub – Agent Substrate](https://github.com/agent-substrate/substrate)
- [Documentation](https://ate.dev/)

---

## 19 November 2026
### ✨ Jeveration – Bringing System One Thinking to Image Generation
*![Category](https://img.shields.io/badge/AI_Research-0D9488)*

Researchers from the National University of Singapore introduce Jeveration, an interesting approach that challenges the conventional multi-step image-generation paradigm. It builds on the decision paradigm demonstrated by Jev. Instead of relying on iterative denoising, Jeveration repurposes a frozen vision-language model to generate coherent images in a single forward pass. It coordinates parallel predictions using a shared random state, allowing the model to produce diverse yet globally consistent images. Interestingly, the same architecture supports text-to-image generation, image-to-image transformation and dense prediction. The researchers report generating 512×512 images in just 78 ms, claiming up to 122× faster generation than existing unified models while maintaining competitive image quality. This research points towards a potentially important shift in generative AI: moving from iterative generation towards fast, parallel prediction.

**References:**
- [Hugging Face Papers – Jeveration](https://huggingface.co/papers/2611.24738)
- [Research paper – arXiv](https://arxiv.org/abs/2611.24738)
- [Project page and demos](https://carol-lyh.github.io/Jeveration/)
- [GitHub – Code and model weights](https://github.com/Carol-lyh/Jeveration)

---

## 18 November 2026

### ✨ Harness² – Recursive Agent Harnessing
*![Category](https://img.shields.io/badge/AI_Frameworks_&_Platforms-0D9488)*

Google Research has introduced **Harness²**, an open-source framework that explores how AI agents can improve their own execution harnesses through recursive refinement, without changing or retraining the underlying model. Instead of focusing solely on better models, Harness² focuses on improving the components surrounding an agent – system prompts, guardrails, memory, tools, skills, scripts, subagents and orchestration.

Its approach follows a **Propose–Probe–Compose** cycle: propose modifications to the agent harness, execute the same task using the modified configurations, compare their behaviour against the original execution, and compose the improvements supported by the observed evidence. It introduces two levels of recursion: task-level refinement, which improves the harness for the current task, and harnessing-level refinement, which retains adopted improvements and evidence-backed lessons to guide future tasks.

The project supports both parallel and sequential refinement and can work with OpenCode and Codex executors. Its benchmark results suggest that improving the agent's execution environment can produce meaningful performance gains without changing model weights. An interesting direction for the evolution of self-improving agent systems.

**Explore:**
- [GitHub Repository](https://github.com/google-research/harness2)
- [Research Paper – Harness²: Recursive Agent Harnessing for an Open World](https://arxiv.org/abs/2610.14224)
- [Project Overview](https://harness2.app/)

---

## 17 November 2026

### ✨ PageIndex: Rethinking RAG Without Vector Databases
*![Category](https://img.shields.io/badge/AI_Frameworks_&_Platforms-0D9488)*

What if you could build a RAG system without vector databases, embeddings or traditional document chunking? [PageIndex](https://github.com/VectifyAI/PageIndex) takes a different approach to information retrieval by creating a hierarchical tree index of documents and using LLM reasoning to navigate that structure and identify relevant information. Inspired by how humans navigate lengthy reports by looking at their table of contents and locating relevant sections, PageIndex enables context-aware retrieval with traceable references to the original document. This approach is particularly interesting for complex, lengthy documents such as financial reports, legal filings, regulatory documents and technical manuals, where semantic similarity alone may not be sufficient to identify the right information.

**References:**
- [GitHub – VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)
- [PageIndex – Official Website](https://pageindex.ai/)
- [PageIndex – Documentation](https://docs.pageindex.ai/)

---

## 16 November 2026

### ✨ REA — Reverse Engineer Anything

*![Category](https://img.shields.io/badge/AI_Tools-0D9488)*

What if you could ask an AI agent to understand how a feature works inside an application, even when you don't have access to its source code? [REA](https://github.com/morluto/rea) makes this possible by giving agents a set of reverse-engineering capabilities through MCP. It can investigate websites, JavaScript and Electron applications, Android apps, .NET assemblies and native binaries, tracing application behaviour down to code, instructions and runtime evidence. Rather than relying solely on an agent's assumptions, REA provides findings and supporting evidence that the agent can use to explain existing behaviour or help build a similar implementation. An interesting direction for agent-assisted software investigation and reverse engineering.

↗ **References:** [GitHub Repository](https://github.com/morluto/rea) · [Official Website](https://rea.tools)

### ✨ Google Open-Sources the Elephant-Goldfish Model for AI-Assisted Software Development

*![Category](https://img.shields.io/badge/AI_Assisted_Software_Development-0D9488)*

Google has open-sourced its **Elephant-Goldfish Model (EGM)**, a methodology designed to make AI-assisted coding more reliable by separating software design from implementation and introducing independent AI reviews. The approach uses an "Elephant" — a long-running, context-rich AI session where developers discuss requirements, architecture, trade-offs and document implementation plans — and "Goldfish" reviewers, which operate in fresh, stateless contexts to challenge those plans, identify missing requirements, uncover edge cases and verify implementation readiness. The idea is to reduce context bias and catch design flaws before they turn into code. Originally developed for internal use at Google, the open-source plugin is available under the Apache 2.0 license and supports coding environments including Antigravity, Claude Code and Codex.

**References:** 
- [Google Open Source Blog – Introducing the Elephant-Goldfish Model](https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html)
- [GitHub – google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
- [Original concept – Elephants, Goldfish and the New Golden Age of Software Engineering](https://research.google/pubs/elephants-goldfish-and-the-new-golden-age-of-software-engineering/)

---

## 15 November 2026

### ✨ Google Gemini 4: A Multi-Model Approach to AI-Assisted Software Development

*![Category](https://img.shields.io/badge/AI_Models-0D9488)*

Google is expanding its Gemini 4 model family with three models targeting different levels of intelligence, speed and efficiency: **Carbon, Argon and Hydrogen**. Rather than relying on a single model for every task, Google is positioning them for complementary roles in agentic workflows. Carbon is designed for complex, long-horizon tasks involving deep reasoning, architectural decisions, multi-step coding and debugging. Argon targets demanding software engineering and knowledge-work tasks, while Hydrogen focuses on fast execution for everyday coding, testing and agentic workflows. 

What's particularly interesting is Google's introduction of **Orchestrator in Antigravity**, which dynamically switches between models within the same session. Carbon can handle complex reasoning and coordination, while Hydrogen can take on implementation and verification tasks. This multi-model approach aims to balance coding quality, execution speed and token costs rather than using the most powerful model for every step.

**References:**
- [Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)
- [Gemini 4 Carbon is now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)
- [Google DeepMind – Gemini Models](https://deepmind.google/models/gemini/)

### ✨ Graphify: Turning Codebases into Knowledge Graphs for AI Coding Assistants

*![Category](https://img.shields.io/badge/AI_Assisted_Software_Development-0D9488)*

Ever run into situations where your AI coding agent refers to methods that don't exist, misses important dependencies, or simply doesn't seem to have the right context about your codebase?

Graphify is an open-source tool that transforms an existing codebase into a queryable knowledge graph, helping AI coding assistants understand software structure and relationships beyond what traditional file search can provide. Using Tree-sitter-based AST parsing, it extracts relationships such as function calls, imports, inheritance and dependencies, connecting them into a graph that AI agents can traverse. Developers can invoke it through a `/graphify` skill in coding assistants such as Claude Code, Cursor, Codex and Gemini CLI. The generated graph can be explored visually or queried to understand how components connect, trace dependencies and assess the potential impact of changes. An interesting aspect is that Graphify distinguishes relationships explicitly extracted from source code from those inferred during graph construction, providing greater transparency into the context supplied to AI agents.

**References:**
- [GitHub – Graphify](https://github.com/Graphify-Labs/graphify)
- [Graphify Documentation](https://docs.graphify.com/)

---

## 14 November 2026
### ✨ Microsoft Agent Framework 1.0 – Microsoft's unified platform for building enterprise AI agents
*![Category](https://img.shields.io/badge/AI_Frameworks_&_Platforms-0D9488)*

Microsoft has brought Semantic Kernel and AutoGen together under the Microsoft Agent Framework, reaching GA for Python and .NET on April 3, 2026. The framework combines agent development and multi-agent orchestration with enterprise-oriented capabilities such as middleware, persistent memory, human-in-the-loop approvals and OpenTelemetry-based observability.

An important addition is its graph-based workflow engine, which enables developers to build deterministic agent workflows with branching, parallel execution, checkpointing and recovery. It also introduces declarative YAML configurations for defining agents and workflows, alongside MCP and A2A interoperability. More recent developments extend the framework towards coding-agent orchestration through GitHub Copilot SDK and Claude Code SDK integrations, reusable agent skills and a local debugging experience through DevUI.

This is an important development for teams looking to move beyond experimental multi-agent prototypes towards production-grade, observable and governable agent applications.

**References:**
- [Microsoft Agent Framework 1.0 announcement](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/)
- [Official documentation](https://learn.microsoft.com/en-us/agent-framework/overview)
- [Observability and OpenTelemetry](https://learn.microsoft.com/en-us/agent-framework/agents/observability)
- [GitHub repository](https://github.com/microsoft/agent-framework-go)
