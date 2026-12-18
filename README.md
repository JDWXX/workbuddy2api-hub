# WorkBuddy2API-Hub

WorkBuddy2API-Hub 是一个可本地或服务器部署的多出口 AI API 网关，提供 OpenAI 兼容接口，支持通过网页面板管理账号池、代理、额度和 API Key。

> [!TIP]
> **推荐服务器**：推荐使用阿里云服务器部署本项目，购买入口：
> [https://www.aliyun.com/minisite/goods?userCode=31csnowy](https://www.aliyun.com/minisite/goods?userCode=31csnowy)

## 项目特点

- **OpenAI 兼容接口**：支持 `/v1/models`、`/v1/chat/completions` 等常用接口。
- **多账号池管理**：在网页面板中通过 OAuth 登录添加账号，支持多账号轮转与状态查看。
- **本地数据存储**：账号、用量和配置只保存在运行机器的本地目录中。
- **账号默认空白**：项目不内置任何账号或凭证，首次启动时账号池为空，需要自行在面板中添加。
- **可视化管理面板**：查看网关状态、账号积分、模型列表和调用情况。
- **后台常驻运行**：支持 Linux systemd、Windows 计划任务等方式长期运行。
- **源码与发布包分离**：仓库只提交源码和文档，本地账号与敏感配置不会进入 Git。

## 重要说明

- **默认账号为空**：项目安装或运行后不会自带任何账号，请在面板中自行登录添加。
- **不要提交本地数据**：运行后生成的 `accounts/`、`usage/`、本地 `secrets.local.json` 已加入 `.gitignore`，请勿提交或分享给他人。
- **谨慎公网暴露**：管理面板包含账号管理能力，建议仅在本机或内网访问；如需公网访问，请放在反向代理和访问控制之后。
- **仅供学习交流**：请遵守相关服务条款，使用风险由使用者自行承担。

## 目录结构

```text
workbuddy2api-hub/
├── wb_proxy.py              # 网关主程序
├── wb_accounts.py           # 账号池与登录/签到逻辑
├── dashboard.html           # 管理面板页面
├── web/                     # 面板静态资源
├── docs/                    # 项目文档
├── ops/                     # 运维与更新脚本
├── catalog/                 # 产品配置数据
├── pricing/                 # 价格配置数据
├── tools/                   # 辅助工具
├── start-wb-proxy*.sh/.bat  # 各平台启动脚本
└── README.md                # 项目说明
```

运行后会生成以下本地目录（不会提交到仓库）：

```text
accounts/                    # 本地账号凭证（敏感，请勿分享）
usage/                       # 用量数据
secrets.local.json           # 可选本地敏感配置
```

## 环境要求

- Python 3.9 及以上版本（推荐 Python 3.12）
- Linux 或 Windows
- 可访问上游服务及 GitHub 的网络环境

## 快速开始

### Linux

```bash
git clone https://github.com/JDWXX/workbuddy2api-hub.git
cd workbuddy2api-hub
python3 -X utf8 wb_proxy.py --port 1995 --lan
```

### Windows

```bat
start-wb-proxy-lan.bat
```

或者手动运行：

```bat
python -X utf8 wb_proxy.py --port 1995 --lan
```

启动后打开管理面板：

```text
http://127.0.0.1:1995/?tab=accounts
```

首次打开时账号列表为空是正常现象，点击「添加账号」完成登录即可；账号信息只会保存在本机 `accounts/` 目录。

## 服务器部署教程（推荐阿里云）

### 第一步：准备服务器

- 推荐配置：1 核 2G 及以上。
- 推荐系统：Alibaba Cloud Linux、Ubuntu 或 Debian。
- 推荐购买入口：[https://www.aliyun.com/minisite/goods?userCode=31csnowy](https://www.aliyun.com/minisite/goods?userCode=31csnowy)
- 在云服务器安全组中放行网关端口（下面示例使用 `1995`）。

### 第二步：拉取代码

```bash
git clone https://github.com/JDWXX/workbuddy2api-hub.git /opt/workbuddy2api-hub
```

如果服务器无法访问 GitHub，也可以在本地下载 Release 压缩包后上传：

```bash
# 本地执行
scp workbuddy2api-hub-v2.7.9-source.zip root@你的服务器IP:/opt/

# 服务器执行
mkdir -p /opt/workbuddy2api-hub
unzip /opt/workbuddy2api-hub-v2.7.9-source.zip -d /opt/workbuddy2api-hub
```

### 第三步：安装运行环境

```bash
# Alibaba Cloud Linux / CentOS
sudo yum install -y python3 tar unzip

# Ubuntu / Debian
# sudo apt-get update && sudo apt-get install -y python3 tar unzip

python3 --version
```

### 第四步：试运行并添加账号

```bash
cd /opt/workbuddy2api-hub
python3 -X utf8 wb_proxy.py --port 1995 --lan
```

浏览器访问：

```text
http://你的服务器IP:1995/?tab=accounts
```

此时账号列表默认为空，点击「添加账号」登录导入即可。确认可用后按 `Ctrl+C` 停止，继续配置后台运行。

### 第五步：配置 systemd 后台常驻

```bash
sudo useradd -r -s /sbin/nologin wbproxy 2>/dev/null || true
sudo chown -R wbproxy:wbproxy /opt/workbuddy2api-hub

sudo tee /etc/systemd/system/workbuddy2api-hub.service >/dev/null <<'EOF'
[Unit]
Description=WorkBuddy2API-Hub Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=wbproxy
Group=wbproxy
WorkingDirectory=/opt/workbuddy2api-hub
ExecStart=/usr/bin/python3 -X utf8 /opt/workbuddy2api-hub/wb_proxy.py --port 1995 --lan
Restart=always
RestartSec=3
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now workbuddy2api-hub
sudo systemctl status workbuddy2api-hub --no-pager
```

### 第六步：验证服务

```bash
curl -s http://127.0.0.1:1995/health
curl -s http://127.0.0.1:1995/v1/models
```

### 第七步：安全与维护

- 确认云服务器安全组或防火墙已按需放行 `1995/TCP`。
- 建议通过反向代理、访问密码或内网访问管理面板，避免直接暴露到公网。
- 更新代码后执行 `sudo systemctl restart workbuddy2api-hub`。
- 备份时只需备份 `accounts/` 和 `usage/`，且不要将这些目录上传到公开仓库。

## 管理面板与账号

1. 打开 `http://你的服务器IP:1995/?tab=accounts`。
2. 面板首次启动时账号为空，点击「添加账号」并通过 OAuth 登录导入。
3. 在面板中配置模型、代理、签到任务和 API Key。
4. 客户端调用时使用面板生成的 API Key。

账号凭证仅保存在运行目录的 `accounts/` 中，发布包和 Git 仓库都不包含任何账号。

## API 调用示例

```bash
curl http://127.0.0.1:1995/v1/models \
  -H "Authorization: Bearer 你的API_KEY"
```

```bash
curl http://127.0.0.1:1995/v1/chat/completions \
  -H "Authorization: Bearer 你的API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "你的模型名",
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

## 本地配置说明

- 可选参数可以通过环境变量或运行目录下的 `secrets.local.json` 配置。
- `secrets.local.json` 已被 `.gitignore` 忽略，请勿提交到仓库或发到公开网络。
- 仓库和 Release 源码包中都不包含 `secrets.local.json`、`accounts/`、`usage/` 或任何个人账号数据。

## 发布包与 Releases

- Releases 页面：[https://github.com/JDWXX/workbuddy2api-hub/releases](https://github.com/JDWXX/workbuddy2api-hub/releases)
- Release 中提供纯净源码压缩包，解压后按本教程部署即可。
- 发布包不包含账号数据、用量数据或本地敏感配置，运行后账号默认为空。

## 免责声明

本项目仅用于学习、研究与个人测试用途，不提供任何可用性保证或商业服务。使用本项目产生的任何风险（包括账号风控、限流、封禁等）均由使用者自行承担。请遵守相关平台的服务条款及当地法律法规。
