# 04 - API 服务与集成

本文档介绍如何在推理服务之上配置 Nginx 反向代理、鉴权、限流，以及与常见应用框架集成。

---

## 1. Nginx 反向代理配置

### 1.1 安装 Nginx

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

### 1.2 配置反向代理（HTTP）

```bash
sudo tee /etc/nginx/sites-available/llm-api << 'EOF'
upstream ollama_backend {
    server 127.0.0.1:11434;
    keepalive 32;
}

upstream vllm_backend {
    server 127.0.0.1:8000;
    keepalive 32;
}

server {
    listen 80;
    server_name your-server-ip;  # 替换为实际 IP 或域名

    # 请求体大小限制
    client_max_body_size 100M;

    # 超时配置（LLM 推理可能较慢）
    proxy_read_timeout 300s;
    proxy_connect_timeout 10s;
    proxy_send_timeout 300s;

    # Ollama API
    location /ollama/ {
        proxy_pass http://ollama_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # 流式输出支持
        proxy_buffering off;
        proxy_cache off;
        chunked_transfer_encoding on;
    }

    # vLLM / OpenAI 兼容 API
    location /v1/ {
        proxy_pass http://vllm_backend/v1/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # 流式输出支持
        proxy_buffering off;
        proxy_cache off;
        chunked_transfer_encoding on;
    }

    # 健康检查
    location /health {
        return 200 'OK';
        add_header Content-Type text/plain;
    }
}
EOF

sudo ln -sf /etc/nginx/sites-available/llm-api /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

### 1.3 配置 HTTPS（Let's Encrypt，有域名时）

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

### 1.4 配置 HTTPS（自签名证书，内网使用）

```bash
# 生成自签名证书
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/llm.key \
  -out /etc/nginx/ssl/llm.crt \
  -subj "/CN=llm-server/O=Private LLM/C=CN"

# 在 nginx 配置中添加 SSL
sudo tee /etc/nginx/sites-available/llm-api-ssl << 'EOF'
server {
    listen 443 ssl;
    server_name your-server-ip;

    ssl_certificate /etc/nginx/ssl/llm.crt;
    ssl_certificate_key /etc/nginx/ssl/llm.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    client_max_body_size 100M;
    proxy_read_timeout 300s;
    proxy_connect_timeout 10s;
    proxy_send_timeout 300s;

    location /v1/ {
        proxy_pass http://127.0.0.1:8000/v1/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_buffering off;
        proxy_cache off;
    }
}

server {
    listen 80;
    server_name your-server-ip;
    return 301 https://$host$request_uri;
}
EOF
```

---

## 2. API 鉴权

### 2.1 Nginx 简单 Token 鉴权

```bash
sudo tee /etc/nginx/conf.d/auth.conf << 'EOF'
# 在 server 块中的 location 内添加：
# auth_request /auth;

# 鉴权子请求（简单 Bearer Token 验证）
location = /auth {
    internal;
    if ($http_authorization = "") {
        return 401;
    }
    # 验证 Bearer Token（替换为实际 token）
    if ($http_authorization != "Bearer your-secret-token-here") {
        return 403;
    }
    return 200;
}
EOF
```

在 `location /v1/` 块中添加：

```nginx
location /v1/ {
    # 鉴权
    set $auth_token $http_authorization;
    if ($auth_token = "") {
        return 401 '{"error": "Missing Authorization header"}';
    }
    if ($auth_token != "Bearer your-secret-token-here") {
        return 403 '{"error": "Invalid API key"}';
    }

    proxy_pass http://vllm_backend/v1/;
    proxy_buffering off;
}
```

### 2.2 使用 LiteLLM Proxy 做统一鉴权网关（推荐）

LiteLLM Proxy 提供完整的 OpenAI 兼容 API 网关，支持多模型路由、鉴权、限流、日志。

```bash
pip install litellm[proxy]
```

创建配置文件 `/data/litellm/config.yaml`：

```yaml
model_list:
  - model_name: qwen2.5-7b
    litellm_params:
      model: openai/qwen2.5-7b
      api_base: http://localhost:8000/v1
      api_key: "none"

  - model_name: qwen2.5-14b
    litellm_params:
      model: openai/qwen2.5-14b
      api_base: http://localhost:8000/v1
      api_key: "none"

  - model_name: qwen2.5-7b-ollama
    litellm_params:
      model: ollama/qwen2.5:7b
      api_base: http://localhost:11434

general_settings:
  master_key: "sk-your-master-key-here"  # 管理员 key
  database_url: "sqlite:///./litellm.db"  # 用户/key 管理数据库

litellm_settings:
  drop_params: true
  set_verbose: false
```

启动 LiteLLM Proxy：

```bash
litellm --config /data/litellm/config.yaml --host 0.0.0.0 --port 4000
```

管理 API Key：

```bash
# 创建新的 API Key
curl -X POST http://localhost:4000/key/generate \
  -H "Authorization: Bearer sk-your-master-key-here" \
  -H "Content-Type: application/json" \
  -d '{
    "models": ["qwen2.5-7b", "qwen2.5-14b"],
    "max_budget": 100,
    "duration": "30d",
    "metadata": {"user": "team-a"}
  }'

# 查看所有 key
curl http://localhost:4000/key/list \
  -H "Authorization: Bearer sk-your-master-key-here"
```

### 2.3 LiteLLM Proxy Docker 部署

```bash
docker run -d \
  --name litellm-proxy \
  -p 4000:4000 \
  -v /data/litellm/config.yaml:/app/config.yaml \
  -v /data/litellm:/data/litellm \
  --network host \
  --restart unless-stopped \
  ghcr.io/berriai/litellm:main-latest \
  --config /app/config.yaml \
  --host 0.0.0.0 \
  --port 4000
```

---

## 3. 限流配置

### 3.1 Nginx 限流

```nginx
# 在 nginx.conf 的 http 块中添加
http {
    # 定义限流区域：每个 IP 每分钟最多 60 个请求
    limit_req_zone $binary_remote_addr zone=llm_api:10m rate=60r/m;

    # 并发连接限制
    limit_conn_zone $binary_remote_addr zone=llm_conn:10m;
}

# 在 server 块中应用
server {
    location /v1/ {
        limit_req zone=llm_api burst=20 nodelay;
        limit_conn llm_conn 5;
        limit_req_status 429;

        proxy_pass http://vllm_backend/v1/;
    }
}
```

---

## 4. Open WebUI 部署（可视化聊天界面）

Open WebUI 提供类 ChatGPT 的 Web 界面，支持 Ollama 和 OpenAI 兼容 API。

```bash
docker run -d \
  --name open-webui \
  -p 3000:8080 \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -e OPENAI_API_BASE_URL=http://host.docker.internal:8000/v1 \
  -e OPENAI_API_KEY=your-api-key \
  -v /data/open-webui:/app/backend/data \
  --add-host=host.docker.internal:host-gateway \
  --restart unless-stopped \
  ghcr.io/open-webui/open-webui:main
```

访问 `http://your-server-ip:3000` 即可使用 Web 界面。

---

## 5. Python SDK 集成示例

### 5.1 OpenAI SDK（推荐）

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",  # 或 http://localhost:11434/v1
    api_key="your-api-key"               # Ollama 可填任意值
)

# 普通对话
response = client.chat.completions.create(
    model="qwen2.5-7b",
    messages=[
        {"role": "system", "content": "你是一个专业的 AI 助手"},
        {"role": "user", "content": "解释一下 RAG 技术"}
    ],
    temperature=0.7,
    max_tokens=1024
)
print(response.choices[0].message.content)

# 流式输出
stream = client.chat.completions.create(
    model="qwen2.5-7b",
    messages=[{"role": "user", "content": "写一首关于 AI 的诗"}],
    stream=True
)
for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)

# 嵌入向量
embedding = client.embeddings.create(
    model="bge-m3",
    input="这是一段需要向量化的文本"
)
vector = embedding.data[0].embedding
print(f"向量维度: {len(vector)}")
```

### 5.2 LangChain 集成

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_core.messages import HumanMessage, SystemMessage

# 对话模型
llm = ChatOpenAI(
    model="qwen2.5-7b",
    base_url="http://localhost:8000/v1",
    api_key="your-api-key",
    temperature=0.7
)

messages = [
    SystemMessage(content="你是一个专业的代码审查专家"),
    HumanMessage(content="请审查这段 Python 代码：\ndef add(a, b):\n    return a + b")
]
response = llm.invoke(messages)
print(response.content)

# 嵌入模型
embeddings = OpenAIEmbeddings(
    model="bge-m3",
    base_url="http://localhost:11434/v1",
    api_key="ollama"
)
vector = embeddings.embed_query("测试文本")
print(f"向量维度: {len(vector)}")
```

### 5.3 简单 RAG 示例

```python
from openai import OpenAI
from typing import List
import json

client = OpenAI(base_url="http://localhost:8000/v1", api_key="test")

def get_embedding(text: str) -> List[float]:
    response = client.embeddings.create(model="bge-m3", input=text)
    return response.data[0].embedding

def cosine_similarity(a: List[float], b: List[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = sum(x ** 2 for x in a) ** 0.5
    norm_b = sum(x ** 2 for x in b) ** 0.5
    return dot / (norm_a * norm_b)

# 知识库（实际使用时替换为向量数据库）
knowledge_base = [
    "Qwen2.5 是阿里云开发的大语言模型系列，支持 128K 上下文",
    "vLLM 使用 PagedAttention 技术提升推理吞吐量",
    "RAG（检索增强生成）通过检索相关文档来增强 LLM 的回答质量",
]

def rag_query(question: str, top_k: int = 2) -> str:
    # 1. 检索相关文档
    q_emb = get_embedding(question)
    scored = [(cosine_similarity(q_emb, get_embedding(doc)), doc) 
              for doc in knowledge_base]
    scored.sort(reverse=True)
    context = "\n".join(doc for _, doc in scored[:top_k])

    # 2. 生成回答
    response = client.chat.completions.create(
        model="qwen2.5-7b",
        messages=[
            {"role": "system", "content": f"根据以下背景知识回答问题：\n{context}"},
            {"role": "user", "content": question}
        ],
        max_tokens=512
    )
    return response.choices[0].message.content

print(rag_query("vLLM 有什么优势？"))
```

---

## 6. Docker Compose 完整部署

创建 `/data/llm-stack/docker-compose.yml`：

```yaml
version: '3.8'

services:
  ollama:
    image: ollama/ollama
    container_name: ollama
    ports:
      - "11434:11434"
    volumes:
      - /data/models/ollama:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    volumes:
      - /data/open-webui:/app/backend/data
    depends_on:
      - ollama
    restart: unless-stopped

  litellm-proxy:
    image: ghcr.io/berriai/litellm:main-latest
    container_name: litellm-proxy
    ports:
      - "4000:4000"
    volumes:
      - /data/litellm/config.yaml:/app/config.yaml
    command: --config /app/config.yaml --host 0.0.0.0 --port 4000
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    container_name: nginx-gateway
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /etc/nginx/sites-available:/etc/nginx/conf.d
      - /etc/nginx/ssl:/etc/nginx/ssl
    depends_on:
      - ollama
      - litellm-proxy
    restart: unless-stopped

networks:
  default:
    name: llm-network
```

启动：

```bash
cd /data/llm-stack
docker compose up -d
docker compose ps
docker compose logs -f ollama
```

---

进入 [05-monitoring.md](./05-monitoring.md) 配置监控和告警。
