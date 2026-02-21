# 01 - 模型选型

## 1. 选型维度

私有化部署 LLM 需要从以下维度综合评估：

| 维度 | 关键问题 |
|------|----------|
| **性能** | 推理质量、上下文长度、多语言支持 |
| **资源** | GPU 显存、内存、磁盘占用 |
| **许可证** | 是否允许商业使用 |
| **生态** | 工具链成熟度、社区活跃度 |
| **量化支持** | 是否支持 GGUF / AWQ / GPTQ 量化 |



echo "=== CPU ===" && lscpu | grep -E "Model name|CPU\(s\)|Thread|Core|Socket" && echo "=== 内存 ===" && free -h && echo "=== 磁盘 ===" && df -h / /data 2>/dev/null || df -h / && echo "=== GPU ===" && nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv,noheader 2>/dev/null || echo "未检测到 NVIDIA GPU"
=== CPU ===
CPU(s):                                  8
On-line CPU(s) list:                     0-7
Model name:                              Intel(R) Core(TM) i7-4702MQ CPU @ 2.20GHz
Thread(s) per core:                      2
Core(s) per socket:                      4
Socket(s):                               1
CPU(s) scaling MHz:                      90%
NUMA node0 CPU(s):                       0-7
=== 内存 ===
               total        used        free      shared  buff/cache   available
Mem:            15Gi       2.5Gi       9.0Gi       466Mi       4.8Gi        13Gi
Swap:          2.0Gi          0B       2.0Gi
=== 磁盘 ===
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2       916G   14G  856G   2% /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2       916G   14G  856G   2% /
=== GPU ===
未检测到 NVIDIA GPU

---

## 2. 主流开源模型对比

### 2.1 通用对话模型

| 模型 | 参数量 | 上下文长度 | 中文能力 | 商业许可 | 显存需求(FP16) |
|------|--------|-----------|----------|----------|----------------|
| **Qwen2.5-7B** | 7B | 128K | ★★★★★ | 允许商用 | ~16 GB |
| **Qwen2.5-14B** | 14B | 128K | ★★★★★ | 允许商用 | ~30 GB |
| **Qwen2.5-72B** | 72B | 128K | ★★★★★ | 允许商用 | ~144 GB |
| **Llama-3.1-8B** | 8B | 128K | ★★★☆☆ | 允许商用 | ~16 GB |
| **Llama-3.1-70B** | 70B | 128K | ★★★☆☆ | 允许商用 | ~140 GB |
| **Gemma-2-9B** | 9B | 8K | ★★★☆☆ | 允许商用 | ~18 GB |
| **Mistral-7B-v0.3** | 7B | 32K | ★★☆☆☆ | 允许商用 | ~16 GB |

### 2.2 推理增强模型

| 模型 | 参数量 | 特点 | 商业许可 | 显存需求(FP16) |
|------|--------|------|----------|----------------|
| **DeepSeek-R1-7B** | 7B | 强推理、数学、代码 | 允许商用 | ~16 GB |
| **DeepSeek-R1-14B** | 14B | 强推理 | 允许商用 | ~30 GB |
| **DeepSeek-R1-70B** | 70B | 接近 o1 水平 | 允许商用 | ~140 GB |
| **QwQ-32B** | 32B | 强推理 | 允许商用 | ~64 GB |

### 2.3 代码专用模型

| 模型 | 参数量 | 特点 | 商业许可 |
|------|--------|------|----------|
| **Qwen2.5-Coder-7B** | 7B | 代码生成、补全 | 允许商用 |
| **Qwen2.5-Coder-32B** | 32B | 最强开源代码模型之一 | 允许商用 |
| **DeepSeek-Coder-V2** | 16B | 代码+推理 | 允许商用 |

### 2.4 嵌入模型（RAG 场景）

| 模型 | 维度 | 中文支持 | 说明 |
|------|------|----------|------|
| **bge-m3** | 1024 | ★★★★★ | 多语言，推荐首选 |
| **bge-large-zh-v1.5** | 1024 | ★★★★★ | 中文专用 |
| **text-embedding-3** | 1536 | ★★★★☆ | OpenAI 同款开源替代 |

---

## 3. 推理框架选型

### 3.1 框架对比

| 框架 | 适用场景 | 优点 | 缺点 |
|------|----------|------|------|
| **Ollama** | 个人/小团队，快速上手 | 安装简单，自动量化，内置 API | 并发性能有限 |
| **vLLM** | 生产环境，高并发 | PagedAttention，吞吐量高，OpenAI 兼容 | 配置复杂，仅支持 GPU |
| **llama.cpp** | CPU 推理 / 低显存 | 支持纯 CPU，量化极致 | 速度慢于 GPU 方案 |
| **LMDeploy** | 国产优化，Qwen 系列 | 对 Qwen 优化好，支持 TurboMind | 生态相对小 |
| **TGI (Text Generation Inference)** | HuggingFace 生态 | 官方支持，稳定 | 配置较繁琐 |

### 3.2 选型建议

```
个人测试/快速验证    → Ollama
生产高并发 (GPU)    → vLLM
无 GPU / 低资源     → llama.cpp (Ollama 底层也用 llama.cpp)
Qwen 系列生产部署   → LMDeploy 或 vLLM
```

---

## 4. 硬件需求评估

### 4.1 GPU 显存需求（不同精度）

| 模型参数量 | FP16 | INT8 (量化) | INT4 (量化) |
|-----------|------|-------------|-------------|
| 7B | ~14 GB | ~7 GB | ~4 GB |
| 13B / 14B | ~26 GB | ~13 GB | ~7 GB |
| 32B | ~64 GB | ~32 GB | ~16 GB |
| 70B | ~140 GB | ~70 GB | ~35 GB |

> **计算公式**：显存(GB) ≈ 参数量(B) × 精度字节数 × 1.2（推理开销）
> - FP16: 2 bytes/参数
> - INT8: 1 byte/参数  
> - INT4: 0.5 bytes/参数

### 4.2 推荐硬件配置

#### 入门级（个人/开发）
- **GPU**: NVIDIA RTX 3090 (24GB) × 1
- **CPU**: 16 核以上
- **内存**: 64 GB
- **磁盘**: SSD 500 GB+
- **可运行**: Qwen2.5-14B INT4 / 7B FP16

#### 中等级（小团队生产）
- **GPU**: NVIDIA RTX 4090 (24GB) × 2 或 A10 (24GB) × 2
- **CPU**: 32 核以上
- **内存**: 128 GB
- **磁盘**: NVMe SSD 2 TB+
- **可运行**: Qwen2.5-32B INT4 / 14B FP16

#### 企业级（高并发生产）
- **GPU**: NVIDIA A100 (80GB) × 2–8 或 H100 × 2–4
- **CPU**: 64 核以上
- **内存**: 256 GB+
- **磁盘**: NVMe SSD 4 TB+
- **可运行**: Qwen2.5-72B FP16 / DeepSeek-R1-70B

### 4.3 纯 CPU 部署参考

| 模型 | 量化 | 内存需求 | 推理速度（参考） |
|------|------|----------|-----------------|
| Qwen2.5-7B | Q4_K_M | ~6 GB | ~10–20 tok/s |
| Qwen2.5-14B | Q4_K_M | ~10 GB | ~5–10 tok/s |
| Qwen2.5-32B | Q4_K_M | ~22 GB | ~2–5 tok/s |

---

## 5. 推荐选型方案

### 方案 A：快速上手（Ollama + Qwen2.5）
- **适用**：个人开发、POC 验证
- **模型**：`qwen2.5:7b` 或 `qwen2.5:14b`
- **框架**：Ollama
- **详见**：[03-deployment.md](./03-deployment.md#ollama-部署)

### 方案 B：生产级部署（vLLM + Qwen2.5）
- **适用**：团队生产环境，需要高并发
- **模型**：`Qwen2.5-14B-Instruct` 或 `Qwen2.5-72B-Instruct-AWQ`
- **框架**：vLLM
- **详见**：[03-deployment.md](./03-deployment.md#vllm-部署)

### 方案 C：RAG 知识库（嵌入 + 对话）
- **对话模型**：Qwen2.5-7B / 14B
- **嵌入模型**：bge-m3
- **向量数据库**：Milvus / Chroma / Qdrant
- **框架**：Ollama + LangChain / LlamaIndex
