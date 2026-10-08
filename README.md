# Inference Landscape

A map of open-source AI infrastructure, from an agent's request to the GPU that answers it. Projects that do the same job share a group, so alternatives sit side by side. Managed services that compete with open-source projects are included and marked.

**22 layers · 200 projects · 64 trending · 8 months tracked (48 timeline events)**. 61 projects have been checked against a primary source; the rest come from general knowledge and are still to verify.

## Data

| File | Contents |
|---|---|
| [`data/layers.json`](data/layers.json) | 22 layers, ordered, each with the question it answers |
| [`data/projects.json`](data/projects.json) | 200 projects with layer, group (`slot`), steward, license, status, summary, source URL |
| [`data/timeline.json`](data/timeline.json) | Monthly launches, releases and milestones, newest first |

## Landscape by layer

### Models (24)

_Which new models are companies shipping, and what do they need to run?_

- **Open-weight frontier model:** [Beam](https://reflection.ai/blog/introducing-beam) 🔥, [DeepSeek V4 (Pro and Flash)](https://www.thundercompute.com/blog/best-open-source-llms), [DeepSeek V4.1 Flash](https://siliconangle.com/2026/09/10/deepseek-releases-v4-1-flash-says-it-outperforms-flagship-v4-pro/) 🔥, [GLM-5.2](https://www.thundercompute.com/blog/best-open-source-llms), [Kimi K3](https://www.thundercompute.com/blog/best-open-source-llms) 🔥, [MiMo-V2.6 (Pro, Flash)](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-RL) 🔥, [Mistral Large 4](https://mistral.ai/news/mistral-large-4/) 🔥, [Qwen3.8](https://the-decoder.com/alibabas-qwen-team-releases-qwen-3-8-models-with-open-weights-under-the-apache-2-0-license/) 🔥
- **Closed frontier model:** [Claude Haiku 5.5](https://www.anthropic.com/claude-haiku-5-5) 🔥, [Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5) 🔥, [Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5) 🔥, [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) 🔥, [GPT-6 (Luna and Sol)](https://openai.com/index/introducing-gpt-6-sol-and-luna/) 🔥, [GPT-6.1 Sol](https://openai.com/index/introducing-gpt-6-1-sol/) 🔥, [Grok 4.7](https://x.ai/news/grok-4-7)
- **Compact / edge model:** [Bonsai 2 27B](https://prismml.com/news/bonsai-2-27b) 🔥, [Mistral Small 4](https://www.thundercompute.com/blog/best-open-source-llms), [Nemotron 3.5 Lightning](https://blogs.nvidia.com/blog/nemotron-lightning-switchyard-rtx-dgx/) 🔥
- **Decision model:** [Clef and Clef-flash](https://blog.cloudflare.com/clef-decision-models/) 🔥, [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) 🔥, [Strands Decider 2B](https://github.com/strands-labs/strands-decider) 🔥
- **Omni-modal model:** [Qwen3.8-Omni-Flash](https://qwen.ai/blog?id=qwen3.8-omni-flash)
- **Tabular foundation model:** [Kumo Tabular](https://huggingface.co/nvidia/Kumo-Tabular) 🔥
- **World action model:** [FLUX 3 Action](https://huggingface.co/blog/black-forest-labs/flux-3-action) 🔥

### Agents & protocols (15)

_How do agents call tools and talk to each other?_

- **Agent framework:** [AutoGen](https://github.com/microsoft/autogen), [CrewAI](https://github.com/crewAIInc/crewAI), [Dify](https://github.com/langgenius/dify), [LangGraph](https://github.com/langchain-ai/langgraph) 🔥, [Strands Harness](https://github.com/strands-agents/harness-sdk) 🔥
- **Agent sandbox:** [Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) 🔥, [DigitalOcean Managed Agents](https://www.digitalocean.com/blog/managed-agents-public-preview) 🔥, [Docker Cloud Sandboxes](https://www.docker.com/products/docker-sandboxes) 🔥, [E2B](https://github.com/e2b-dev/E2B), [OpenShell](https://github.com/NVIDIA/OpenShell) 🔥
- **Agent protocol:** [Agent2Agent (A2A)](https://github.com/a2aproject/A2A), [Model Context Protocol](https://github.com/modelcontextprotocol/modelcontextprotocol) 🔥, [Personal Agent Protocol](https://sierra.ai/blog/introducing-personal-agent-protocol) 🔥
- **Agent orchestrator:** [AX](https://github.com/google/ax) 🔥
- **Other:** [kagent](https://github.com/kagent-dev/kagent) 🔥

### Agent memory (4)

_What does the agent remember from earlier sessions?_

- **Agent memory:** [Graphiti](https://github.com/getzep/graphiti), [Letta](https://github.com/letta-ai/letta), [mem0](https://github.com/mem0ai/mem0) 🔥, [Supermemory](https://github.com/supermemoryai/supermemory)

### Input & tokens (7)

_How is the prompt tokenized, trimmed and constrained?_

- **Tokenizer:** [Hugging Face Tokenizers](https://github.com/huggingface/tokenizers), [SentencePiece](https://github.com/google/sentencepiece), [tiktoken](https://github.com/openai/tiktoken), [TokenMonster](https://github.com/alasdairforsythe/tokenmonster)
- **Structured output:** [Outlines](https://github.com/dottxt-ai/outlines), [XGrammar](https://github.com/mlc-ai/xgrammar) 🔥
- **Prompt compression:** [LLMLingua](https://github.com/microsoft/LLMLingua)

### Gateways & routers (11)

_Which model or provider gets this request?_

- **LLM gateway:** [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/), [Envoy AI Gateway](https://github.com/envoyproxy/ai-gateway), [Helicone](https://www.helicone.ai/), [Kong AI Gateway](https://konghq.com/products/kong-ai-gateway), [LiteLLM](https://github.com/BerriAI/litellm) 🔥, [NeMo Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) 🔥, [Portkey](https://portkey.ai/)
- **Model router:** [OpenRouter](https://openrouter.ai/), [RouteLLM](https://github.com/lm-sys/RouteLLM), [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) 🔥
- **Other:** [Gateway API Inference Extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension) 🔥

### Guardrails & security (5)

_Is this prompt or answer safe to pass on?_

- **Guardrail:** [Guardrails AI](https://github.com/guardrails-ai/guardrails), [Llama Guard](https://github.com/meta-llama/PurpleLlama), [LLM Guard](https://github.com/protectai/llm-guard), [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
- **Red-teaming:** [garak](https://github.com/NVIDIA/garak)

### Response cache (3)

_Can a stored answer skip the model entirely?_

- **Semantic cache:** [GPTCache](https://github.com/zilliztech/GPTCache), [Redis LangCache](https://redis.io/langcache/)
- **Other:** [LangChain cache](https://docs.langchain.com/oss/javascript/integrations/llm_caching)

### Retrieval & vector search (9)

_Which documents should the model see for this question?_

- **Vector database:** [Chroma](https://github.com/chroma-core/chroma), [LanceDB](https://github.com/lancedb/lancedb), [Milvus](https://github.com/milvus-io/milvus), [pgvector](https://github.com/pgvector/pgvector), [Qdrant](https://github.com/qdrant/qdrant), [Vespa](https://github.com/vespa-engine/vespa), [Weaviate](https://github.com/weaviate/weaviate)
- **RAG framework:** [Haystack](https://github.com/deepset-ai/haystack), [LlamaIndex](https://github.com/run-llama/llama_index)

### Document ingestion (4)

_How do PDFs, scans and slides become text a model can use?_

- **Document parser:** [Docling](https://github.com/docling-project/docling) 🔥, [MinerU](https://github.com/opendatalab/MinerU), [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR), [Unstructured](https://github.com/Unstructured-IO/unstructured)

### Inference orchestration (7)

_Which replica serves it, and how is the model split across GPUs?_

- **Distributed serving:** [AIBrix](https://github.com/vllm-project/aibrix), [llm-d](https://github.com/llm-d/llm-d) 🔥, [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) 🔥, [vLLM Production Stack](https://github.com/vllm-project/production-stack)
- **Model serving platform:** [KAITO](https://github.com/kaito-project/kaito), [KServe](https://github.com/kserve/kserve), [Ray Serve](https://github.com/ray-project/ray)

### Inference engines (11)

_What actually runs the model on the GPU?_

- **Inference engine:** [Aphrodite Engine](https://github.com/dphnAI/sonar), [DeepSpeed-FastGen](https://github.com/deepspeedai/DeepSpeed), [Hugging Face TGI](https://github.com/huggingface/text-generation-inference), [LMDeploy](https://github.com/InternLM/lmdeploy), [NVIDIA Triton](https://github.com/triton-inference-server/server), [SGLang](https://github.com/sgl-project/sglang) 🔥, [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM), [vLLM](https://github.com/vllm-project/vllm) 🔥
- **Speculative decoding:** [EAGLE](https://vllm.ai/blog/2026-05-26-eagle-3-1) 🔥, [LFM2.5-VL-3B-DSpark](https://huggingface.co/LiquidAI/LFM2.5-VL-3B-DSpark), [Medusa](https://github.com/FasterDecoding/Medusa)

### KV cache & data movement (12)

_Where does the attention state live, and how does it move?_

- **KV offload tier:** [HiCache](https://docs.sglang.io/docs/advanced_features/hicache) 🔥, [NVIDIA CMX (Inference Context Memory Storage)](https://nvidianews.nvidia.com/news/nvidia-bluefield-4-powers-new-class-of-ai-native-storage-infrastructure-for-the-next-frontier-of-ai) 🔥, [OceanStor M900](https://www.blocksandfiles.com/flash/2026/09/18/huaweis-oceanstor-kv-cache-storage-for-hyper-scale-ai-data-centers/5297405) 🔥, [vLLM KV offloading](https://docs.vllm.ai/en/latest/features/kv_offloading_usage/)
- **Engine KV primitive:** [PagedAttention](https://docs.vllm.ai/en/latest/design/paged_attention/), [RadixAttention](https://docs.sglang.io/), [TensorRT-LLM KV cache](https://nvidia.github.io/TensorRT-LLM/advanced/kv-cache-reuse.html)
- **KV cache manager:** [Dynamo KVBM](https://github.com/ai-dynamo/dynamo), [llm-d KV cache](https://github.com/llm-d/llm-d-kv-cache) 🔥
- **KV cache store:** [LMCache](https://github.com/LMCache/LMCache) 🔥, [Mooncake](https://github.com/kvcache-ai/Mooncake)
- **KV transfer:** [NIXL](https://github.com/ai-dynamo/nixl) 🔥

### Local runtimes & optimization (14)

_How does a model run on CPUs, laptops and browsers, and how is it shrunk?_

- **Local runtime:** [IPEX-LLM](https://github.com/intel/ipex-llm), [llama.cpp](https://github.com/ggml-org/llama.cpp), [MLX](https://github.com/ml-explore/mlx) 🔥, [Ollama](https://github.com/ollama/ollama) 🔥, [ONNX Runtime GenAI](https://github.com/microsoft/onnxruntime-genai), [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai), [vllm-metal](https://github.com/vllm-project/vllm-metal) 🔥, [WebLLM](https://github.com/mlc-ai/web-llm)
- **Quantization & optimization:** [AWQ](https://github.com/mit-han-lab/llm-awq), [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes), [GPTQModel](https://github.com/ModelCloud/GPTQModel), [Hugging Face Optimum](https://github.com/huggingface/optimum), [TensorRT Model Optimizer](https://github.com/NVIDIA/Model-Optimizer)
- **Other:** [GGUF](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)

### Managed endpoints (7)

_Who runs the model for you instead?_

- **Managed endpoint:** [AWS Bedrock](https://aws.amazon.com/bedrock/), [Google Gemini Enterprise Agent Platform](https://cloud.google.com/products/gemini-enterprise-agent-platform), [Hugging Face Inference Endpoints](https://endpoints.huggingface.co/), [Microsoft Foundry](https://azure.microsoft.com/products/ai-foundry), [NVIDIA NIM](https://www.nvidia.com/en-us/ai/), [OCI Generative AI](https://www.oracle.com/artificial-intelligence/generative-ai/generative-ai-service/), [Prime Inference](https://www.primeintellect.ai/blog/prime-inference) 🔥

### Cluster scheduling (11)

_Who gets the GPUs, and are related pods placed together?_

- **Batch scheduler:** [KAI Scheduler](https://github.com/NVIDIA/KAI-Scheduler), [Kueue](https://github.com/kubernetes-sigs/kueue), [Volcano](https://github.com/volcano-sh/volcano)
- **Other:** [Grove](https://github.com/ai-dynamo/grove) 🔥, [Kubernetes](https://github.com/kubernetes/kubernetes), [LeaderWorkerSet](https://github.com/kubernetes-sigs/lws)
- **Autoscaling:** [KEDA](https://github.com/kedacore/keda), [Knative](https://github.com/knative/serving)
- **Multi-cluster:** [Karmada](https://github.com/karmada-io/karmada) 🔥, [Open Cluster Management](https://github.com/open-cluster-management-io/ocm)
- **GPU sharing:** [HAMi](https://github.com/Project-HAMi/HAMi) 🔥

### Fine-tuning & post-training (7)

_How is a base model adapted to your data and tasks?_

- **Fine-tuning:** [Axolotl](https://github.com/axolotl-ai-cloud/axolotl), [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory), [torchtune](https://github.com/pytorch/torchtune), [TRL](https://github.com/huggingface/trl), [Unsloth](https://github.com/unslothai/unsloth) 🔥
- **RL post-training:** [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF), [verl](https://github.com/volcengine/verl) 🔥

### MLOps & training (5)

_How are models trained, tracked and shipped?_

- **Other:** [Kubeflow](https://github.com/kubeflow/kubeflow), [KubeRay](https://github.com/ray-project/kuberay)
- **Pipeline orchestration:** [Argo Workflows](https://github.com/argoproj/argo-workflows), [Flyte](https://github.com/flyteorg/flyte)
- **Experiment tracking:** [MLflow](https://github.com/mlflow/mlflow)

### Evaluation (6)

_Is the model or app good enough to ship?_

- **App eval:** [DeepEval](https://github.com/confident-ai/deepeval), [promptfoo](https://github.com/promptfoo/promptfoo), [RAGAS](https://github.com/explodinggradients/ragas)
- **Model benchmark:** [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai), [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness), [OpenAI Evals](https://github.com/openai/evals)

### Model packaging & distribution (5)

_How are model weights versioned, shipped and pulled onto nodes?_

- **Other:** [Dragonfly](https://github.com/dragonflyoss/dragonfly), [Hugging Face Hub](https://huggingface.co/models), [Sandbox Kit Spec](https://github.com/docker/sandbox-kit-spec) 🔥
- **OCI model packaging:** [KitOps](https://github.com/kitops-ml/kitops), [ModelPack](https://github.com/modelpack/model-spec) 🔥

### Observability & benchmarks (11)

_How fast and how costly is it, really?_

- **LLM observability:** [Arize Phoenix](https://github.com/Arize-ai/phoenix), [Langfuse](https://github.com/langfuse/langfuse) 🔥, [OpenLIT](https://github.com/openlit/openlit), [Weights & Biases Weave](https://wandb.ai/site/weave)
- **Benchmarking:** [AIPerf](https://github.com/ai-dynamo/aiperf) 🔥, [GuideLLM](https://github.com/vllm-project/guidellm), [Inference Perf](https://github.com/kubernetes-sigs/inference-perf)
- **Other:** [Grafana](https://grafana.com/), [OpenTelemetry](https://github.com/open-telemetry), [Prometheus](https://github.com/prometheus/prometheus)
- **Cost:** [OpenCost](https://github.com/opencost/opencost)

### Data & storage (13)

_Where do datasets, checkpoints and weights live, and how fast do they reach the GPU?_

- **AI data platform:** [DDN (EXAScaler, Infinia)](https://www.ddn.com/), [Dell AI Data Platform](https://www.blocksandfiles.com/ai-ml/2026/10/06/dell-upgrades-ai-data-platform-to-serve-better-data-faster-to-gpu-ai-compute/5301384), [VAST Data](https://www.vastdata.com/) 🔥, [WEKA](https://www.weka.io/) 🔥
- **Object storage:** [AIStore](https://aistore.nvidia.com/) 🔥, [Ceph](https://github.com/ceph/ceph), [Garage](https://garagehq.deuxfleurs.fr/) 🔥, [MinIO](https://github.com/minio/minio)
- **Data caching:** [Alluxio](https://github.com/Alluxio/alluxio), [Fluid](https://github.com/fluid-cloudnative/fluid), [JuiceFS](https://github.com/juicedata/juicefs)
- **Model loading:** [Run:ai Model Streamer](https://github.com/run-ai/runai-model-streamer)
- **Parallel file system:** [Lustre](https://www.lustre.org/)

### Accelerators & drivers (9)

_What silicon and runtime sit under everything?_

- **Other:** [NodeWright](https://github.com/NVIDIA/nodewright), [NVIDIA GPU Operator](https://github.com/NVIDIA/gpu-operator), [NVIDIA Network Operator](https://github.com/Mellanox/network-operator), [UCX](https://github.com/openucx/ucx)
- **Accelerator runtime:** [CUDA](https://developer.nvidia.com/cuda-toolkit), [OpenXLA](https://github.com/openxla/xla), [ROCm](https://github.com/ROCm/ROCm)
- **Collective comms:** [NCCL](https://github.com/NVIDIA/nccl), [RCCL](https://github.com/ROCm/rccl)

🔥 = trending now.
