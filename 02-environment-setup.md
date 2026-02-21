# 02 - 环境准备与安装

## 1. 系统要求

- **OS**: Ubuntu 20.04 LTS / 22.04 LTS（推荐 22.04）
- **内核**: 5.15+
- **Python**: 3.10 / 3.11（推荐 3.11）
- **NVIDIA 驱动**: ≥ 535（GPU 部署必须）
- **CUDA**: 12.1+（GPU 部署必须）

---

## 2. 系统基础配置

### 2.1 更新系统

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git vim htop build-essential
```

### 2.2 配置时区与语言

```bash
sudo timedatectl set-timezone Asia/Shanghai
sudo locale-gen zh_CN.UTF-8
sudo update-locale LANG=zh_CN.UTF-8
```

### 2.3 配置 swap（CPU 推理时建议扩大）

```bash
# 创建 32GB swap（根据内存调整）
sudo fallocate -l 32G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 永久生效
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 调整 swappiness（减少 swap 使用频率）
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

---

## 3. NVIDIA GPU 环境配置

> 如果是纯 CPU 部署，跳过本节。

### 3.1 检查 GPU 信息

```bash
lspci | grep -i nvidia
```

### 3.2 安装 NVIDIA 驱动

```bash
# 查看推荐驱动版本
ubuntu-drivers devices

# 自动安装推荐驱动
sudo ubuntu-drivers autoinstall

# 或手动指定版本（推荐 535 或 550）
sudo apt install -y nvidia-driver-550

# 重启
sudo reboot
```

重启后验证：

```bash
nvidia-smi
```

预期输出示例：
```
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 550.54.15    Driver Version: 550.54.15    CUDA Version: 12.4               |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
|   0  NVIDIA GeForce RTX 4090        Off |   00000000:01:00.0 Off |                  Off |
+-----------------------------------------------------------------------------------------+
```

### 3.3 安装 CUDA Toolkit

```bash
# 下载 CUDA 12.4 安装包（根据实际需要调整版本）
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install -y cuda-toolkit-12-4

# 配置环境变量
echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

验证：

```bash
nvcc --version
# nvcc: NVIDIA (R) Cuda compiler driver ... release 12.4
```

### 3.4 安装 cuDNN（可选，部分框架需要）

```bash
sudo apt install -y libcudnn8 libcudnn8-dev
```

---

## 4. Python 环境配置

### 4.1 安装 Python 3.11

```bash
sudo apt install -y python3.11 python3.11-venv python3.11-dev python3-pip
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.11 1
```

### 4.2 安装 uv（推荐，比 pip 快 10–100x）

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

### 4.3 创建项目虚拟环境

```bash
mkdir -p ~/llm-workspace && cd ~/llm-workspace
uv venv --python 3.11
source .venv/bin/activate
```

---

## 5. Docker 环境配置（推荐）

生产环境推荐使用 Docker 部署，便于隔离和管理。

### 5.1 安装 Docker

```bash
# 安装依赖
sudo apt install -y ca-certificates gnupg lsb-release

# 添加 Docker GPG key（使用阿里云镜像，国内可直接访问）
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 添加阿里云 Docker 仓库
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 安装 Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 将当前用户加入 docker 组（免 sudo）
sudo usermod -aG docker $USER
newgrp docker
```

验证：

```bash
docker --version
docker compose version
```

### 5.2 安装 NVIDIA Container Toolkit（GPU Docker 支持）

```bash
# 添加 NVIDIA Container Toolkit 仓库
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update
sudo apt install -y nvidia-container-toolkit

# 配置 Docker 使用 NVIDIA runtime
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

验证：

```bash
docker run --rm --gpus all nvidia/cuda:12.4.0-base-ubuntu22.04 nvidia-smi
```

---

## 6. 模型存储目录规划

```bash
# 创建统一的模型存储目录
sudo mkdir -p /data/models/{ollama,vllm,huggingface}
sudo chown -R $USER:$USER /data/models

# 目录结构
/data/models/
├── ollama/          # Ollama 模型存储
├── vllm/            # vLLM 模型存储
└── huggingface/     # HuggingFace 模型缓存
```

配置 HuggingFace 缓存路径：

```bash
echo 'export HF_HOME=/data/models/huggingface' >> ~/.bashrc
echo 'export HUGGINGFACE_HUB_CACHE=/data/models/huggingface/hub' >> ~/.bashrc
source ~/.bashrc
```

---

## 7. 网络配置（国内加速）

### 7.1 配置 HuggingFace 镜像

```bash
# 使用 hf-mirror.com 镜像
echo 'export HF_ENDPOINT=https://hf-mirror.com' >> ~/.bashrc
source ~/.bashrc
```

### 7.2 安装 huggingface_hub 下载工具

```bash
pip install -U huggingface_hub

# 下载模型示例（使用镜像）
HF_ENDPOINT=https://hf-mirror.com huggingface-cli download \
  Qwen/Qwen2.5-7B-Instruct \
  --local-dir /data/models/huggingface/hub/Qwen2.5-7B-Instruct
```

### 7.3 ModelScope 下载（备选，国内速度更快）

```bash
pip install modelscope

# 使用 ModelScope 下载
python3 -c "
from modelscope import snapshot_download
snapshot_download('qwen/Qwen2.5-7B-Instruct', cache_dir='/data/models/huggingface/hub')
"
```

---

## 8. 环境验证清单

```bash
# 系统信息
uname -r                    # 内核版本
lsb_release -a              # Ubuntu 版本

# GPU（有 GPU 时）
nvidia-smi                  # 驱动和 GPU 状态
nvcc --version              # CUDA 版本

# Python
python3 --version           # Python 版本
pip --version               # pip 版本

# Docker
docker --version
docker compose version
docker run --rm --gpus all nvidia/cuda:12.4.0-base-ubuntu22.04 nvidia-smi  # GPU Docker

# 磁盘空间
df -h /data                 # 模型存储空间
```

所有检查通过后，进入 [03-deployment.md](./03-deployment.md) 开始部署模型。
