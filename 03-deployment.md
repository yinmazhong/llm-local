# 03 - 模型部署

本文档覆盖三种主流部署方案：**Ollama**（快速上手）、**vLLM**（生产高并发）、**llama.cpp**（纯 CPU）。

---

## 方案一：Ollama 部署

Ollama 是最简单的本地 LLM 部署方案，适合个人开发和小团队使用。

### 1.1 安装 Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

验证安装：

```bash
ollama --version
systemctl status ollama   # 查看服务状态
```

### 1.2 配置 Ollama

编辑 systemd 服务配置：

```bash
sudo systemctl edit ollama
```

添加以下内容（根据需要调整）：

```ini
[Service]
# 监听所有网卡（默认只监听 127.0.0.1）
Environment="OLLAMA_HOST=0.0.0.0:11434"
# 模型存储目录
Environment="OLLAMA_MODELS=/data/models/ollama"
# 最大并发请求数
Environment="OLLAMA_NUM_PARALLEL=4"
# 保持模型在内存中的时间（0 表示永久）
Environment="OLLAMA_KEEP_ALIVE=24h"
# GPU 显存限制（可选）
Environment="OLLAMA_GPU_MEMORY_FRACTION=0.9"
```

重启服务：

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

### 1.3 拉取并运行模型

```bash
# 拉取 Qwen2.5-7B（量化版，约 4.7GB）
ollama pull qwen2.5:7b

# 拉取 Qwen2.5-14B（量化版，约 9GB）
ollama pull qwen2.5:14b

# 拉取 DeepSeek-R1-7B
ollama pull deepseek-r1:7b

# 拉取嵌入模型
ollama pull bge-m3

# 查看已下载模型
ollama list
```

### 1.4 命令行交互测试

```bash
# 交互式对话
ollama run qwen2.5:7b

# 单次推理
ollama run qwen2.5:7b "用 Python 写一个快速排序算法"

# 查看运行中的模型
ollama ps
```

### 1.5 API 测试

Ollama 内置 OpenAI 兼容 API：

```bash
# 测试 chat completions
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:14b",
    "messages": [
      {"role": "user", "content": "你好，介绍一下你自己"}
    ],
    "stream": false
  }'

# 测试 embeddings
curl http://localhost:11434/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{
    "model": "bge-m3",
    "input": "这是一段测试文本"
  }'
```

### 1.6 使用自定义 Modelfile

```bash
# 创建自定义模型配置
cat > /tmp/Modelfile << 'EOF'
FROM qwen2.5:7b

# 系统提示词
SYSTEM """你是一个专业的 AI 助手，请用中文回答问题，保持简洁专业。"""

# 推理参数
PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 8192
PARAMETER repeat_penalty 1.1
EOF

# 创建自定义模型
ollama create my-assistant -f /tmp/Modelfile

# 运行自定义模型
ollama run my-assistant
```

### 1.7 Docker 方式部署 Ollama

```bash
# GPU 版本
docker run -d \
  --name ollama \
  --gpus all \
  -p 11434:11434 \
  -v /data/models/ollama:/root/.ollama \
  --restart unless-stopped \
  ollama/ollama

# CPU 版本
docker run -d \
  --name ollama \
  -p 11434:11434 \
  -v /data/models/ollama:/root/.ollama \
  --restart unless-stopped \
  ollama/ollama
```

---

## 方案二：vLLM 部署

vLLM 使用 PagedAttention 技术，吞吐量比 Ollama 高 3–5 倍，适合生产环境。

> **前提**：需要 NVIDIA GPU，CUDA 12.1+

### 2.1 安装 vLLM

```bash
# 创建虚拟环境
python3 -m venv ~/vllm-env
source ~/vllm-env/bin/activate

# 安装 vLLM（CUDA 12.1）
pip install vllm

# 或指定 CUDA 版本
pip install vllm --extra-index-url https://download.pytorch.org/whl/cu121
```

### 2.2 启动 vLLM 服务

#### 单 GPU 部署

```bash
source ~/vllm-env/bin/activate

python -m vllm.entrypoints.openai.api_server \
  --model /data/models/huggingface/hub/Qwen2.5-7B-Instruct \
  --served-model-name qwen2.5-7b \
  --host 0.0.0.0 \
  --port 8000 \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.9 \
  --dtype auto \
  --trust-remote-code
```

#### 多 GPU 张量并行（大模型）

```bash
python -m vllm.entrypoints.openai.api_server \
  --model /data/models/huggingface/hub/Qwen2.5-72B-Instruct \
  --served-model-name qwen2.5-72b \
  --host 0.0.0.0 \
  --port 8000 \
  --tensor-parallel-size 4 \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.95 \
  --dtype float16 \
  --trust-remote-code
```

#### AWQ 量化模型部署（节省显存）

```bash
# 先下载 AWQ 量化版本
HF_ENDPOINT=https://hf-mirror.com huggingface-cli download \
  Qwen/Qwen2.5-72B-Instruct-AWQ \
  --local-dir /data/models/huggingface/hub/Qwen2.5-72B-Instruct-AWQ

# 启动 AWQ 量化模型
python -m vllm.entrypoints.openai.api_server \
  --model /data/models/huggingface/hub/Qwen2.5-72B-Instruct-AWQ \
  --served-model-name qwen2.5-72b \
  --host 0.0.0.0 \
  --port 8000 \
  --quantization awq \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.95 \
  --trust-remote-code
```

### 2.3 vLLM 关键参数说明

| 参数 | 说明 | 推荐值 |
|------|------|--------|
| `--max-model-len` | 最大上下文长度 | 根据显存调整，8192–32768 |
| `--gpu-memory-utilization` | GPU 显存使用比例 | 0.85–0.95 |
| `--tensor-parallel-size` | 张量并行 GPU 数量 | 等于 GPU 数量 |
| `--max-num-seqs` | 最大并发序列数 | 64–256 |
| `--dtype` | 计算精度 | `auto` / `float16` / `bfloat16` |
| `--quantization` | 量化方式 | `awq` / `gptq` / `fp8` |

### 2.4 使用 systemd 管理 vLLM 服务

```bash
sudo tee /etc/systemd/system/vllm.service << 'EOF'
[Unit]
Description=vLLM OpenAI API Server
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu
Environment="PATH=/home/ubuntu/vllm-env/bin:/usr/local/cuda/bin:/usr/bin:/bin"
Environment="HF_HOME=/data/models/huggingface"
ExecStart=/home/ubuntu/vllm-env/bin/python -m vllm.entrypoints.openai.api_server \
    --model /data/models/huggingface/hub/Qwen2.5-7B-Instruct \
    --served-model-name qwen2.5-7b \
    --host 0.0.0.0 \
    --port 8000 \
    --max-model-len 8192 \
    --gpu-memory-utilization 0.9 \
    --trust-remote-code
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable vllm
sudo systemctl start vllm
```

### 2.5 Docker 方式部署 vLLM

```bash
docker run -d \
  --name vllm \
  --gpus all \
  -p 8000:8000 \
  -v /data/models:/data/models \
  -e HF_HOME=/data/models/huggingface \
  --ipc=host \
  --restart unless-stopped \
  vllm/vllm-openai:latest \
  --model /data/models/huggingface/hub/Qwen2.5-7B-Instruct \
  --served-model-name qwen2.5-7b \
  --host 0.0.0.0 \
  --port 8000 \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.9 \
  --trust-remote-code
```

### 2.6 vLLM API 测试

```bash
# 查看可用模型
curl http://localhost:8000/v1/models

# Chat completions
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5-7b",
    "messages": [{"role": "user", "content": "你好"}],
    "max_tokens": 512,
    "temperature": 0.7
  }'

# 流式输出
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5-7b",
    "messages": [{"role": "user", "content": "写一首关于春天的诗"}],
    "stream": true
  }'
```

---

## 方案三：llama.cpp 部署（CPU / 低显存）

### 3.1 编译安装 llama.cpp

```bash
# 安装依赖
sudo apt install -y cmake build-essential

# 克隆源码
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp

# 编译（CPU 版本）
cmake -B build
cmake --build build --config Release -j$(nproc)

# 编译（CUDA 版本）
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)
```

### 3.2 下载 GGUF 量化模型

```bash
# 从 HuggingFace 下载 GGUF 格式模型
HF_ENDPOINT=https://hf-mirror.com huggingface-cli download \
  Qwen/Qwen2.5-7B-Instruct-GGUF \
  qwen2.5-7b-instruct-q4_k_m.gguf \
  --local-dir /data/models/gguf/

# 常用量化等级说明：
# Q4_K_M  - 推荐，质量与速度平衡
# Q5_K_M  - 更高质量，稍慢
# Q8_0    - 接近原始精度，文件较大
# Q2_K    - 最小文件，质量损失较大
```

### 3.3 启动 llama.cpp HTTP 服务

```bash
cd llama.cpp

# CPU 推理
./build/bin/llama-server \
  --model /data/models/gguf/qwen2.5-7b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --ctx-size 8192 \
  --n-predict 2048 \
  --threads $(nproc) \
  --chat-template qwen

# GPU 推理（-ngl 指定卸载到 GPU 的层数，-1 表示全部）
./build/bin/llama-server \
  --model /data/models/gguf/qwen2.5-7b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --ctx-size 8192 \
  --n-gpu-layers -1 \
  --chat-template qwen
```

### 3.4 API 测试

```bash
# llama.cpp 兼容 OpenAI API
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5-7b",
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

---

## 方案四：LMDeploy 部署（Qwen 优化）

LMDeploy 对 Qwen 系列有专项优化，推理速度比 vLLM 快约 20–30%。

### 4.1 安装 LMDeploy

```bash
pip install lmdeploy
```

### 4.2 启动服务

```bash
# TurboMind 引擎（推荐，速度最快）
lmdeploy serve api_server \
  /data/models/huggingface/hub/Qwen2.5-7B-Instruct \
  --server-name 0.0.0.0 \
  --server-port 8000 \
  --backend turbomind \
  --model-format hf \
  --tp 1 \
  --cache-max-entry-count 0.8
```

---

## 部署后验证

```bash
# 通用验证脚本
python3 << 'EOF'
from openai import OpenAI

# 根据部署方案修改 base_url 和 api_key
client = OpenAI(
    base_url="http://localhost:11434/v1",  # Ollama
    # base_url="http://localhost:8000/v1",  # vLLM / LMDeploy
    api_key="ollama"  # Ollama 不需要真实 key
)

response = client.chat.completions.create(
    model="qwen2.5:7b",  # 根据实际模型名修改
    messages=[{"role": "user", "content": "用一句话介绍量子计算"}],
    max_tokens=200
)

print(response.choices[0].message.content)
print(f"\n--- 统计 ---")
print(f"输入 tokens: {response.usage.prompt_tokens}")
print(f"输出 tokens: {response.usage.completion_tokens}")
EOF
```

---

## 性能基准测试

```bash
# 安装测试工具
pip install openai

# 并发压测脚本
python3 << 'EOF'
import asyncio
import time
from openai import AsyncOpenAI

client = AsyncOpenAI(base_url="http://localhost:8000/v1", api_key="test")

async def single_request(i):
    start = time.time()
    response = await client.chat.completions.create(
        model="qwen2.5-7b",
        messages=[{"role": "user", "content": f"请用50字介绍人工智能 {i}"}],
        max_tokens=100
    )
    elapsed = time.time() - start
    tokens = response.usage.completion_tokens
    return elapsed, tokens

async def benchmark(concurrency=10, total=50):
    print(f"并发数: {concurrency}, 总请求: {total}")
    start = time.time()
    
    tasks = [single_request(i) for i in range(total)]
    results = await asyncio.gather(*tasks)
    
    total_time = time.time() - start
    total_tokens = sum(r[1] for r in results)
    avg_latency = sum(r[0] for r in results) / len(results)
    
    print(f"总耗时: {total_time:.2f}s")
    print(f"平均延迟: {avg_latency:.2f}s")
    print(f"吞吐量: {total_tokens / total_time:.1f} tokens/s")
    print(f"QPS: {total / total_time:.1f} req/s")

asyncio.run(benchmark())
EOF
```

进入 [04-api-service.md](./04-api-service.md) 配置 API 网关和鉴权。
