# AI & ML Radar #

## Machine Learning Landscape

1. **Supervised Learning** (Training models on labeled input-output pairs for classification and regression)
2. **Unsupervised Learning** (Discovering hidden patterns, clusters, and structures in unlabeled data)
3. **Reinforcement Learning** (Learning optimal actions through trial-and-error interactions and reward signals)
4. **Semi-Supervised Learning** (Combining a small amount of labeled data with a large pool of unlabeled data)
2. **Self-Supervised Learning** (Generating supervisory signals directly from unlabeled data via pretext tasks)
3. **Inverse Reinforcement Learning** (Inferring the underlying reward function by observing expert behavior)
4. **Automated Machine Learning (AutoML)** (Automating feature engineering, model selection, and hyperparameter tuning)
5. **Adversarial Machine Learning** (Studying model vulnerabilities to crafted inputs and building robust defenses)
6. **Ensemble Learning** (Combining multiple models—via bagging, boosting, or stacking—for stronger predictions)
7. **Machine Unlearning** (Selectively removing specific training data influence from an already-trained model)
8. **Meta-Learning** ("Learning to learn" so models adapt rapidly to new tasks with minimal examples)
9. **Federated Learning** (Training models across decentralized edge devices without centralizing raw data)
10. **Tiny Machine Learning (TinyML)** (Running ultra-low-power ML models on microcontrollers and edge hardware)
11. **Quantum Machine Learning** (Leveraging quantum algorithms and hardware to accelerate ML computations)
12. **Agentic Machine Learning** (Autonomous systems that combine ML models with planning, memory, and tool execution)

## Generative AI Engineering Landscape

1. **RAG (Retrieval-Augmented Generation) Engineering** (Hybrid search, chunking, embeddings, and reranking)
2. **Fine-Tuning & Post-Training Engineering** (SFT, LoRA/QLoRA, DPO, RLHF, and alignment)
3. **Synthetic Data Engineering** (Generating, filtering, and distilling domain-specific training datasets)
4. **Multimodal AI Engineering** (Vision-language, audio/voice streaming, video, and document OCR pipelines)
5. **Model Compression & Edge GenAI Engineering** (Quantization, pruning, distillation, and Small Language Models)
6. **LLMOps & Foundation Model Engineering** (Model lifecycle, versioning, prompt registries, and token economics)

## Agentic AI Engineering Landscape

1. **Prompt Engineering** (Crafting system instructions, few-shot templates, and structured output contracts)
2. **Context Engineering** (Curating, compressing, and routing tools, docs, and state into the context window per turn)
3. **Memory Engineering** (Designing short-term buffers, long-term vector/graph stores, and cross-session state)
4. **Skills Engineering** (Packaging repeatable workflows, procedures, and tool bundles into modular, on-demand units)
5. **Loop Engineering** (Structuring plan–act–observe execution cycles, stop conditions, and human-in-the-loop gates)
6. **Eval Engineering** (Building task benchmarks, trajectory graders, rubrics, and automated regression suites)
7. **Harness Engineering** (Building the execution runtime around the model—retries, sandboxing, checkpoints, and state control)
8. **Graph / Orchestration Engineering** (Wiring multi-agent topologies, parallel branches, routing, and sub-agent delegation)
9. **Guardrail / Security Engineering** (Enforcing least-privilege permissions, tool sandboxing, moderation, and audit logs)
10. **Inference Engineering** (Optimizing model serving, routing, batching, caching, latency, and token costs)
11. **Observability Engineering (Agent/LLM Ops)** (Tracing multi-step tool calls, token burn, failure modes, and live telemetry)
12. **Spec-Driven / Platform (SDLC) Harness Engineering** (Establishing repo conventions, MCP registries, and governance for agentic coding)

## AI Security Engineering Landscape

1. **AI Red Teaming & Adversarial Testing** (Automated jailbreaks, prompt injection probing, and model extraction testing)
2. **Agentic & Tool-Use Security** (MCP/API permission boundaries, least-privilege execution, and action approval gates)
3. **Runtime Guardrails & Content Filtering** (Input/output moderation, PII redaction, and real-time hallucination blocking)
4. **AI Supply Chain & Data Poisoning Defense** (Model/weights provenance, SBOMs, and training/RAG data integrity)
5. **AI Threat Modeling & Governance** (Mapping attack paths across frameworks like OWASP LLM Top 10, MITRE ATLAS, and NIST AI RMF)
6. **AI Identity & Authorization Engineering** (Non-human/machine identities, delegated permissions, and audit trails for autonomous agents)
7. **Deepfake & Synthetic Media Forensics** (Watermarking, provenance verification, and voice/video impersonation detection)

## AI System Design & Infrastructure Landscape

1. **Semantic Caching & Tiered Model Routing** (Routing queries across small vs. frontier models to balance latency and cost)
2. **Vector & Hybrid Retrieval Architecture** (Indexing, metadata filtering, graph-RAG, and distributed vector storage)
3. **Distributed Inference & Serving Architecture** (KV-cache management, speculative decoding, batching, and GPU autoscaling)
4. **Streaming-First & Real-Time AI Design** (Low-latency token streaming via SSE/WebSockets and bidirectional voice pipelines)
5. **Data-Centric & Feature Pipeline Architecture** (Real-time ingestion, lakehouse integration, and unstructured-to-structured ETL)
6. **AI Reliability, Fallback & Resilience Design** (Circuit breakers, provider failovers, deterministic validation, and chaos testing)

