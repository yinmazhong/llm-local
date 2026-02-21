# 05 - 监控与运维

本文档介绍如何使用 Prometheus + Grafana 对 LLM 推理服务进行全面监控，包括指标采集、可视化、告警配置和日常运维。

---

## 1. 监控架构

```
┌─────────────────────────────────────────────────────────┐
│                    监控数据流                            │
│                                                         │
│  LLM 服务 (vLLM/Ollama)                                 │
│       │ /metrics (Prometheus 格式)                      │
│       ▼                                                 │
│  Prometheus ──────────────────► Grafana (可视化)        │
│       │                              │                  │
│       ▼                              ▼                  │
│  AlertManager ──────────────► 告警通知 (钉钉/邮件)      │
│                                                         │
│  Node Exporter (系统指标: CPU/内存/磁盘/网络)            │
│  DCGM Exporter (GPU 指标: 显存/温度/利用率)              │
└─────────────────────────────────────────────────────────┘
```

---

## 2. 安装 Prometheus

### 2.1 创建目录结构

```bash
sudo mkdir -p /data/monitoring/{prometheus,grafana,alertmanager}
sudo chown -R $USER:$USER /data/monitoring
```

### 2.2 Docker Compose 部署监控栈

创建 `/data/monitoring/docker-compose.yml`：

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - /data/monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - /data/monitoring/prometheus/rules:/etc/prometheus/rules
      - /data/monitoring/prometheus/data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=30d'
      - '--web.enable-lifecycle'
      - '--web.enable-admin-api'
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=your-grafana-password
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_SERVER_ROOT_URL=http://your-server-ip:3001
    volumes:
      - /data/monitoring/grafana:/var/lib/grafana
    depends_on:
      - prometheus
    restart: unless-stopped

  alertmanager:
    image: prom/alertmanager:latest
    container_name: alertmanager
    ports:
      - "9093:9093"
    volumes:
      - /data/monitoring/alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml
      - /data/monitoring/alertmanager/data:/alertmanager
    command:
      - '--config.file=/etc/alertmanager/alertmanager.yml'
      - '--storage.path=/alertmanager'
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped

  dcgm-exporter:
    image: nvcr.io/nvidia/k8s/dcgm-exporter:3.3.5-3.4.0-ubuntu22.04
    container_name: dcgm-exporter
    ports:
      - "9400:9400"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped

networks:
  default:
    name: monitoring-network
```

### 2.3 Prometheus 配置

创建 `/data/monitoring/prometheus/prometheus.yml`：

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    monitor: 'llm-server'

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

rule_files:
  - "rules/*.yml"

scrape_configs:
  # Prometheus 自身
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # 系统指标
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
        replacement: 'llm-server'

  # GPU 指标
  - job_name: 'dcgm-exporter'
    static_configs:
      - targets: ['dcgm-exporter:9400']

  # vLLM 指标（vLLM 内置 /metrics 端点）
  - job_name: 'vllm'
    static_configs:
      - targets: ['host.docker.internal:8000']
    metrics_path: '/metrics'

  # Ollama 指标（需要额外 exporter）
  - job_name: 'ollama'
    static_configs:
      - targets: ['host.docker.internal:11434']
    metrics_path: '/api/metrics'

  # LiteLLM Proxy 指标
  - job_name: 'litellm'
    static_configs:
      - targets: ['host.docker.internal:4000']
    metrics_path: '/metrics'
```

### 2.4 告警规则

创建 `/data/monitoring/prometheus/rules/llm-alerts.yml`：

```yaml
groups:
  - name: llm_service_alerts
    interval: 30s
    rules:
      # 服务宕机告警
      - alert: LLMServiceDown
        expr: up{job=~"vllm|ollama"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "LLM 服务宕机"
          description: "{{ $labels.job }} 服务已宕机超过 1 分钟"

      # 高延迟告警（P99 > 30s）
      - alert: LLMHighLatency
        expr: histogram_quantile(0.99, rate(vllm:e2e_request_latency_seconds_bucket[5m])) > 30
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "LLM 推理延迟过高"
          description: "P99 延迟为 {{ $value | humanizeDuration }}，超过 30 秒阈值"

      # 请求失败率告警（> 5%）
      - alert: LLMHighErrorRate
        expr: |
          rate(vllm:request_success_total{finished_reason="error"}[5m]) /
          rate(vllm:request_success_total[5m]) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "LLM 请求错误率过高"
          description: "错误率为 {{ $value | humanizePercentage }}"

      # GPU 显存使用率告警（> 95%）
      - alert: GPUMemoryHigh
        expr: DCGM_FI_DEV_FB_USED / (DCGM_FI_DEV_FB_USED + DCGM_FI_DEV_FB_FREE) > 0.95
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "GPU 显存使用率过高"
          description: "GPU {{ $labels.gpu }} 显存使用率为 {{ $value | humanizePercentage }}"

      # GPU 温度告警（> 85°C）
      - alert: GPUTemperatureHigh
        expr: DCGM_FI_DEV_GPU_TEMP > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "GPU 温度过高"
          description: "GPU {{ $labels.gpu }} 温度为 {{ $value }}°C"

  - name: system_alerts
    rules:
      # CPU 使用率告警（> 90%）
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 90
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "CPU 使用率过高"
          description: "CPU 使用率为 {{ $value | humanize }}%"

      # 内存使用率告警（> 90%）
      - alert: HighMemoryUsage
        expr: |
          (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) /
          node_memory_MemTotal_bytes > 0.90
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "内存使用率过高"
          description: "内存使用率为 {{ $value | humanizePercentage }}"

      # 磁盘使用率告警（> 85%）
      - alert: DiskSpaceLow
        expr: |
          (node_filesystem_size_bytes{mountpoint="/data"} - node_filesystem_free_bytes{mountpoint="/data"}) /
          node_filesystem_size_bytes{mountpoint="/data"} > 0.85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "磁盘空间不足"
          description: "/data 磁盘使用率为 {{ $value | humanizePercentage }}"
```

---

## 3. AlertManager 告警通知配置

### 3.1 钉钉告警

创建 `/data/monitoring/alertmanager/alertmanager.yml`：

```yaml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'severity']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'dingtalk'
  routes:
    - match:
        severity: critical
      receiver: 'dingtalk-critical'
      repeat_interval: 1h

receivers:
  - name: 'dingtalk'
    webhook_configs:
      - url: 'http://dingtalk-webhook:8060/dingtalk/webhook1/send'
        send_resolved: true

  - name: 'dingtalk-critical'
    webhook_configs:
      - url: 'http://dingtalk-webhook:8060/dingtalk/webhook1/send'
        send_resolved: true

inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'instance']
```

### 3.2 部署钉钉 Webhook 转发器

```bash
# 在 docker-compose.yml 中添加
  dingtalk-webhook:
    image: timonwong/prometheus-webhook-dingtalk:latest
    container_name: dingtalk-webhook
    ports:
      - "8060:8060"
    volumes:
      - /data/monitoring/dingtalk/config.yml:/etc/prometheus-webhook-dingtalk/config.yml
    restart: unless-stopped
```

创建 `/data/monitoring/dingtalk/config.yml`：

```yaml
targets:
  webhook1:
    url: https://oapi.dingtalk.com/robot/send?access_token=YOUR_DINGTALK_TOKEN
    secret: YOUR_DINGTALK_SECRET
    message:
      title: '{{ template "ding.link.title" . }}'
      text: '{{ template "ding.link.content" . }}'
```

### 3.3 邮件告警（备选）

```yaml
# 在 alertmanager.yml 的 global 中添加
global:
  smtp_smarthost: 'smtp.example.com:587'
  smtp_from: 'alert@example.com'
  smtp_auth_username: 'alert@example.com'
  smtp_auth_password: 'your-email-password'
  smtp_require_tls: true

receivers:
  - name: 'email'
    email_configs:
      - to: 'ops-team@example.com'
        subject: '[LLM告警] {{ .GroupLabels.alertname }}'
        body: |
          {{ range .Alerts }}
          告警: {{ .Annotations.summary }}
          详情: {{ .Annotations.description }}
          时间: {{ .StartsAt.Format "2006-01-02 15:04:05" }}
          {{ end }}
```

---

## 4. Grafana 仪表板配置

### 4.1 启动后初始化

1. 访问 `http://your-server-ip:3001`，使用 `admin / your-grafana-password` 登录
2. 进入 **Configuration → Data Sources → Add data source**
3. 选择 **Prometheus**，URL 填写 `http://prometheus:9090`，保存

### 4.2 导入推荐仪表板

在 Grafana 中导入以下仪表板（Dashboard → Import → 输入 ID）：

| 仪表板 | ID | 说明 |
|--------|-----|------|
| Node Exporter Full | 1860 | 系统全面监控 |
| NVIDIA DCGM Exporter | 12239 | GPU 监控 |
| vLLM Dashboard | 自定义 | 见下方 |

### 4.3 vLLM 自定义仪表板

在 Grafana 中创建新仪表板，添加以下面板：

**Panel 1: 请求吞吐量**
```promql
rate(vllm:request_success_total[1m]) * 60
```

**Panel 2: Token 生成速率**
```promql
rate(vllm:generation_tokens_total[1m])
```

**Panel 3: P50/P95/P99 延迟**
```promql
histogram_quantile(0.50, rate(vllm:e2e_request_latency_seconds_bucket[5m]))
histogram_quantile(0.95, rate(vllm:e2e_request_latency_seconds_bucket[5m]))
histogram_quantile(0.99, rate(vllm:e2e_request_latency_seconds_bucket[5m]))
```

**Panel 4: GPU 显存使用**
```promql
DCGM_FI_DEV_FB_USED / 1024
```

**Panel 5: 等待队列长度**
```promql
vllm:num_requests_waiting
```

**Panel 6: KV Cache 使用率**
```promql
vllm:gpu_cache_usage_perc
```

---

## 5. 日志管理

### 5.1 配置 journald 日志持久化

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald

# 查看 vLLM 服务日志
journalctl -u vllm -f --since "1 hour ago"

# 查看 Ollama 服务日志
journalctl -u ollama -f -n 100
```

### 5.2 Docker 容器日志配置

在 `/etc/docker/daemon.json` 中配置日志驱动：

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "5",
    "compress": "true"
  }
}
```

```bash
sudo systemctl restart docker
```

查看容器日志：

```bash
# 实时查看
docker logs -f vllm --tail 100

# 查看最近 1 小时
docker logs --since 1h vllm

# 搜索错误日志
docker logs vllm 2>&1 | grep -i error
```

### 5.3 集中日志（Loki + Grafana，可选）

```yaml
# 在 docker-compose.yml 中添加 Loki
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - /data/monitoring/loki:/loki
    command: -config.file=/etc/loki/local-config.yaml
    restart: unless-stopped

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /data/monitoring/promtail/config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml
    restart: unless-stopped
```

---

## 6. 日常运维操作

### 6.1 服务管理

```bash
# Ollama 服务管理
sudo systemctl status ollama
sudo systemctl restart ollama
sudo systemctl stop ollama

# vLLM 服务管理
sudo systemctl status vllm
sudo systemctl restart vllm

# Docker 服务管理
docker compose -f /data/llm-stack/docker-compose.yml ps
docker compose -f /data/llm-stack/docker-compose.yml restart ollama
docker compose -f /data/monitoring/docker-compose.yml restart prometheus
```

### 6.2 模型管理

```bash
# Ollama 模型管理
ollama list                          # 列出所有模型
ollama pull qwen2.5:14b              # 拉取新模型
ollama rm qwen2.5:7b                 # 删除模型
ollama show qwen2.5:7b               # 查看模型信息
du -sh /data/models/ollama/          # 查看模型占用空间

# HuggingFace 模型管理
du -sh /data/models/huggingface/hub/*  # 查看各模型大小
```

### 6.3 GPU 状态监控

```bash
# 实时 GPU 监控
watch -n 1 nvidia-smi

# GPU 详细信息
nvidia-smi --query-gpu=name,memory.used,memory.total,utilization.gpu,temperature.gpu \
  --format=csv,noheader,nounits

# GPU 进程信息
nvidia-smi pmon -s u -d 1

# 持续记录 GPU 状态到文件
nvidia-smi dmon -s pucvmet -d 5 -f /tmp/gpu_stats.log &
```

### 6.4 性能诊断

```bash
# 查看系统资源
htop
iotop -a                             # 磁盘 IO
nethogs                              # 网络流量

# 查看 vLLM 指标
curl -s http://localhost:8000/metrics | grep vllm

# 查看 Ollama 状态
curl http://localhost:11434/api/tags
curl http://localhost:11434/api/ps   # 运行中的模型

# 测试推理延迟
time curl -s http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5-7b","messages":[{"role":"user","content":"hi"}],"max_tokens":10}'
```

### 6.5 定期维护脚本

创建 `/data/scripts/llm-maintenance.sh`：

```bash
#!/bin/bash
set -e

LOG_FILE="/var/log/llm-maintenance.log"
DATE=$(date '+%Y-%m-%d %H:%M:%S')

echo "[$DATE] 开始维护检查" >> $LOG_FILE

# 1. 检查磁盘空间
DISK_USAGE=$(df /data | awk 'NR==2 {print $5}' | sed 's/%//')
if [ "$DISK_USAGE" -gt 85 ]; then
    echo "[$DATE] 警告: /data 磁盘使用率 ${DISK_USAGE}%" >> $LOG_FILE
fi

# 2. 检查服务状态
for service in ollama vllm; do
    if systemctl is-active --quiet $service; then
        echo "[$DATE] $service: 运行正常" >> $LOG_FILE
    else
        echo "[$DATE] 错误: $service 服务未运行，尝试重启" >> $LOG_FILE
        systemctl restart $service
    fi
done

# 3. 清理 Docker 日志（保留最近 7 天）
find /var/lib/docker/containers -name "*.log" -mtime +7 -exec truncate -s 0 {} \;

# 4. 检查 GPU 状态
if command -v nvidia-smi &> /dev/null; then
    GPU_TEMP=$(nvidia-smi --query-gpu=temperature.gpu --format=csv,noheader,nounits | head -1)
    echo "[$DATE] GPU 温度: ${GPU_TEMP}°C" >> $LOG_FILE
fi

echo "[$DATE] 维护检查完成" >> $LOG_FILE
```

```bash
chmod +x /data/scripts/llm-maintenance.sh

# 配置定时任务（每天凌晨 3 点执行）
(crontab -l 2>/dev/null; echo "0 3 * * * /data/scripts/llm-maintenance.sh") | crontab -
```

---

## 7. 常见问题排查

### 7.1 GPU 显存不足 (CUDA OOM)

```bash
# 查看显存占用
nvidia-smi

# 释放显存（停止所有模型）
ollama stop $(ollama ps | awk 'NR>1 {print $1}')

# vLLM 减少显存使用
# 降低 --max-model-len 或 --gpu-memory-utilization
```

### 7.2 推理速度慢

```bash
# 检查是否在使用 GPU
nvidia-smi  # 查看 GPU 利用率是否 > 0

# Ollama 检查
ollama ps   # 查看模型是否加载到 GPU

# vLLM 检查 KV Cache 命中率
curl -s http://localhost:8000/metrics | grep cache_hit
```

### 7.3 服务启动失败

```bash
# 查看详细错误日志
journalctl -u vllm -n 50 --no-pager
docker logs vllm --tail 50

# 常见原因：
# 1. 模型路径不存在
ls -la /data/models/huggingface/hub/Qwen2.5-7B-Instruct/

# 2. CUDA 版本不匹配
python3 -c "import torch; print(torch.cuda.is_available(), torch.version.cuda)"

# 3. 端口被占用
ss -tlnp | grep 8000
```

### 7.4 API 请求超时

```bash
# 检查 Nginx 超时配置
grep -r "timeout" /etc/nginx/

# 增加超时时间（在 nginx 配置中）
proxy_read_timeout 600s;
proxy_send_timeout 600s;
```

---

## 8. 启动监控栈

```bash
# 启动所有监控服务
cd /data/monitoring
docker compose up -d

# 验证服务状态
docker compose ps

# 访问地址
echo "Prometheus: http://$(hostname -I | awk '{print $1}'):9090"
echo "Grafana:    http://$(hostname -I | awk '{print $1}'):3001"
echo "AlertMgr:  http://$(hostname -I | awk '{print $1}'):9093"
```

监控栈启动后，回到 [README.md](./README.md) 查看完整部署总览。
