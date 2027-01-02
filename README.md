# AI & ML Radar
<p align="center">
  <a href="https://github.com">
    <img src="./assets/ai-radar.svg" alt="AI and ML Radar" width="680" />
  </a>
</p>

A continuously updated radar of Machine Learning paradigms, Generative AI shifts, and emerging AI engineering disciplines.

## Table of Contents
* [Machine Learning Landscape](#machine-learning-landscape)
* [Deep Learning Landscape](#deep-learning-landscape)
* [Generative AI Engineering Landscape](#generative-ai-engineering-landscape)
* [Agentic AI Engineering Landscape](#agentic-ai-engineering-landscape)
* [AI Security Engineering Landscape](#ai-security-engineering-landscape)
* [AI System Design & Infrastructure Landscape](#ai-system-design--infrastructure-landscape)
* [Embodied & Physical AI Landscape](#embodied--physical-ai-landscape)
* [Causal, Neuro-Symbolic & Formal AI](#causal-neuro-symbolic--formal-ai)
* [Data-Centric AI & Core MLOps](#data-centric-ai--core-mlops)
* [AI Governance, Safety & Alignment](#ai-governance-safety--alignment)

---

## Machine Learning Landscape

1. **Supervised Learning** (Training models on labeled input-output pairs for classification and regression)
2. **Unsupervised Learning** (Discovering hidden patterns, clusters, and structures in unlabeled data)
3. **Reinforcement Learning** (Learning optimal actions through trial-and-error interactions and reward signals)
4. **Semi-Supervised Learning** (Combining a small amount of labeled data with a large pool of unlabeled data)
5. **Self-Supervised Learning** (Generating supervisory signals directly from unlabeled data via pretext tasks)
6. **Inverse Reinforcement Learning** (Inferring the underlying reward function by observing expert behavior)
7. **Automated Machine Learning (AutoML)** (Automating feature engineering, model selection, and hyperparameter tuning)
8. **Adversarial Machine Learning** (Studying model vulnerabilities to crafted inputs and building robust defenses)
9. **Ensemble Learning** (Combining multiple models—via bagging, boosting, or stacking—for stronger predictions)
10. **Machine Unlearning** (Selectively removing specific training data influence from an already-trained model)
11. **Meta-Learning** ("Learning to learn" so models adapt rapidly to new tasks with minimal examples)
12. **Continual / Lifelong Learning** (Training models to learn sequentially from new data streams without catastrophic forgetting of previous knowledge)
13. **Federated Learning** (Training models across decentralized edge devices without centralizing raw data)
14. **Tiny Machine Learning (TinyML)** (Running ultra-low-power ML models on microcontrollers and edge hardware)
15. **Quantum Machine Learning** (Leveraging quantum algorithms and hardware to accelerate ML computations)
16. **Agentic Machine Learning** (Autonomous systems that combine ML models with planning, memory, and tool execution)

---

## Deep Learning Landscape

1. **Convolutional Neural Networks (CNNs)** (Spatial feature extraction for computer vision, image segmentation, and object detection)
2. **Recurrent Neural Networks (RNNs, LSTMs & GRUs)** (Sequential modeling for time-series forecasting, speech, and temporal data)
3. **Transformer Architectures** (Self-attention networks powering modern language, vision, and multimodal foundation models)
4. **State-Space Models (SSMs & Mamba)** (Linear-time sequence architectures designed for ultra-long context efficiency)
5. **Mixture of Experts (MoE)** (Sparse routing architectures that activate specialized sub-networks per token to scale capacity efficiently)
6. **Diffusion & Flow-Matching Models** (Iterative denoising and continuous normalizing flows for image, video, and audio generation)
7. **Generative Adversarial Networks (GANs) & VAEs** (Adversarial and variational latent-space architectures for synthesis and anomaly detection)
8. **Autoencoders & Representation Learning** (Compressing high-dimensional inputs into dense latent embeddings for reconstruction and retrieval)
9. **Geometric Deep Learning** (Extending neural networks to non-Euclidean data like graphs, 3D meshes, and manifolds)
10. **Physics-Informed Neural Networks (PINNs)** (Embedding differential equations and physical laws directly into neural network loss functions)
11. **Spiking Neural Networks (SNNs)** (Event-driven, brain-inspired architectures optimized for ultra-low-power neuromorphic hardware)
12. **Deep Reinforcement Learning (DRL)** (Combining deep neural function approximation with RL for high-dimensional control and decision-making)

---

## Generative AI Engineering Landscape

1. **RAG (Retrieval-Augmented Generation) Engineering** (Hybrid search, chunking, embeddings, and reranking)
2. **Fine-Tuning & Post-Training Engineering** (SFT, LoRA/QLoRA, DPO, RLHF, and alignment)
3. **Synthetic Data Engineering** (Generating, filtering, and distilling domain-specific training datasets)
4. **Multimodal AI Engineering** (Vision-language, audio/voice streaming, video, and document OCR pipelines)
5. **Model Compression & Edge GenAI Engineering** (Quantization, pruning, distillation, and Small Language Models)
6. **LLMOps & Foundation Model Engineering** (Model lifecycle, versioning, prompt registries, and token economics)

---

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

---

## AI Security Engineering Landscape

1. **AI Red Teaming & Adversarial Testing** (Automated jailbreaks, prompt injection probing, and model extraction testing)
2. **Agentic & Tool-Use Security** (MCP/API permission boundaries, least-privilege execution, and action approval gates)
3. **Runtime Guardrails & Content Filtering** (Input/output moderation, PII redaction, and real-time hallucination blocking)
4. **AI Supply Chain & Data Poisoning Defense** (Model/weights provenance, SBOMs, and training/RAG data integrity)
5. **AI Threat Modeling & Governance** (Mapping attack paths across frameworks like OWASP LLM Top 10, MITRE ATLAS, and NIST AI RMF)
6. **AI Identity & Authorization Engineering** (Non-human/machine identities, delegated permissions, and audit trails for autonomous agents)
7. **Deepfake & Synthetic Media Forensics** (Watermarking, provenance verification, and voice/video impersonation detection)

---

## AI System Design & Infrastructure Landscape

1. **Semantic Caching & Tiered Model Routing** (Routing queries across small vs. frontier models to balance latency and cost)
2. **Vector & Hybrid Retrieval Architecture** (Indexing, metadata filtering, graph-RAG, and distributed vector storage)
3. **Distributed Inference & Serving Architecture** (KV-cache management, speculative decoding, batching, and GPU autoscaling)
4. **Streaming-First & Real-Time AI Design** (Low-latency token streaming via SSE/WebSockets and bidirectional voice pipelines)
5. **Data-Centric & Feature Pipeline Architecture** (Real-time ingestion, lakehouse integration, and unstructured-to-structured ETL)
6. **AI Reliability, Fallback & Resilience Design** (Circuit breakers, provider failovers, deterministic validation, and chaos testing)

---

## Embodied & Physical AI Landscape

1. **Embodied AI & Robotics Learning** (Vision-Language-Action models, sim-to-real transfer, and robotic manipulation)
2. **Spatial AI & 3D World Modeling** (Neural radiance fields, 3D Gaussian splatting, SLAM, and physical world simulators)
3. **Edge & Neuromorphic AI Engineering** (Spiking neural networks, on-device NPU acceleration, and ultra-low-latency sensor fusion)

---

## Causal, Neuro-Symbolic & Formal AI

1. **Causal AI & Causal Inference** (Discovering cause-and-effect relationships, counterfactual reasoning, and uplift modeling)
2. **Neuro-Symbolic AI** (Combining deep neural networks with formal logic, knowledge graphs, and theorem provers)
3. **Graph Machine Learning (GraphML)** (Graph neural networks, node embeddings, and relational reasoning on complex networks)

---

## Data-Centric AI & Core MLOps

1. **Data-Centric AI & Curation Engineering** (Active learning, weak supervision, programmatic labeling, and dataset deduplication)
2. **Feature Store & ML Platform Engineering** (Online/offline feature serving, model registries, and automated retraining pipelines)
3. **Model Monitoring & Drift Engineering** (Detecting data drift, concept drift, and silent model degradation in production)

---

## AI Governance, Safety & Alignment

1. **Mechanistic Interpretability** (Reverse-engineering neural network weights, circuits, and internal features to understand decisions)
2. **AI Alignment & Value Engineering** (Constitutional AI, reward modeling, scalable oversight, and corrigibility)
3. **AI Compliance, Auditing & Risk Engineering** (Algorithmic bias auditing, regulatory compliance like the EU AI Act, and model cards)

---

