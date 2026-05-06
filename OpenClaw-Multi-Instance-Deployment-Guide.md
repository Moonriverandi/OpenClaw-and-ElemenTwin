# OpenClaw 多实例部署操作手册

> 本文档记录了在同一台服务器上部署多个 OpenClaw 实例的完整流程。

---

## 背景

在部署 OpenClaw 时，有时需要在同一台服务器上运行多个独立的实例（例如：为不同用户或不同用途创建独立的实例）。本文档详细记录了从创建用户到最终实现实例上线的全部步骤。

---

## 环境信息

- **服务器**：Ubuntu 24.04 LTS
- **OpenClaw 版本**：2026.4.22
- **Tailscale 域名**：myclaw.taild48f74.ts.net
- **Node.js 版本**：24.x

---

## 多实例端口映射总表

| 实例 | 用户名 | 本地端口 | Serve 端口 | 访问 URL |
|------|--------|---------|-----------|----------|
| 实例1 | root | 18789 | 443（默认） | `https://myclaw.taild48f74.ts.net/` |
| 实例2 | dundun | 18790 | 8443 | `https://myclaw.taild48f74.ts.net:8443/` |
| 实例3 | cccc | 18791 | 8444 | `https://myclaw.taild48f74.ts.net:8444/` |

---

## 核心要点

**每个实例的端口映射关系必须一一对应：**

```
用户访问 → Tailscale Serve → OpenClaw 实例
─────────────────────────────────────────────
https://域名/         → 443  → 18789 (root)
https://域名:8443/    → 8443 → 18790 (dundun)
https://域名:8444/    → 8444 → 18791 (cccc)
```

**关键配置三要素：**
1. 本地端口（安装脚本指定）
2. Tailscale Serve 端口（暴露到 Tailscale 网络）
3. allowedOrigins（必须包含完整的访问域名和端口）

---

## 完整操作步骤

### 假设：创建第三个用户 cccc，端口 18791，Serve 端口 8444

---

### 第一步：创建用户

```bash
adduser --disabled-password --gecos "" --shell /bin/bash cccc
```

---

### 第二步：执行安装脚本

```bash
USER=cccc PORT=18791 /root/setup-openclaw.sh
```

**注意**：脚本会自动跳过已安装的 Node.js、OpenClaw 等全局软件，只创建 cccc 用户的独立配置。

---

### 第三步：配置 Tailscale Serve

```bash
# 查看当前配置
tailscale serve status

# 添加 cccc 实例的端口映射（端口 8444 → 18791）
tailscale serve --bg :8444 / http://127.0.0.1:18791

# 验证配置
tailscale serve status
```

**预期输出**：
```
https://myclaw.taild48f74.ts.net      (tailnet only)
|-- / proxy http://127.0.0.1:18789

https://myclaw.taild48f74.ts.net:8443  (tailnet only)
|-- / proxy http://127.0.0.1:18790

https://myclaw.taild48f74.ts.net:8444  (tailnet only)  # 新增
|-- / proxy http://127.0.0.1:18791
```

---

### 第四步：配置 allowedOrigins

```bash
# 设置允许的访问来源（必须包含完整的域名和端口）
su - cccc -c "openclaw config set gateway.controlUi.allowedOrigins '[\"http://localhost:18791\",\"https://myclaw.taild48f74.ts.net:8444\"]'"
```

---

### 第五步：重启服务

```bash
systemctl restart openclaw-cccc
```

---

### 第六步：获取 Dashboard URL

```bash
su - cccc -c 'openclaw dashboard --no-open'
```

---

### 第七步：设备配对（首次访问需要）

1. 在浏览器访问：`https://myclaw.taild48f74.ts.net:8444/#token=xxx`
2. 提示配对请求时，在服务器执行：
```bash
su - cccc -c 'openclaw devices list'
```
3. 获取 requestId 后批准：
```bash
su - cccc -c 'openclaw devices approve <requestId>'
```
4. 刷新浏览器页面

---

## 常用维护命令

```bash
# 查看所有实例状态
systemctl status openclaw
systemctl status openclaw-cccc

# 查看日志
journalctl -u openclaw-cccc -f

# 重启服务
systemctl restart openclaw-cccc

# 查看配置
su - cccc -c 'openclaw config get gateway'
su - cccc -c 'openclaw config get gateway.controlUi.allowedOrigins'

# 获取新 token
su - cccc -c 'openclaw dashboard --no-open'

# 设备管理
su - cccc -c 'openclaw devices list'
su - cccc -c 'openclaw devices approve <requestId>'
```

---

## ⚠️ 关键注意事项

1. **端口不能冲突**：确保每个实例使用不同的本地端口（18789、18790、18791...）
2. **Serve 端口要匹配**：allowedOrigins 中的端口必须与 Tailscale Serve 端口一致
3. **设备配对有时效**：配对请求 ID 有效期有限，批准要及时
4. **先批准再访问**：浏览器提示配对后，先执行 `devices approve` 再刷新页面
5. **Token 独立**：每个实例的 token 不能混用

---

## 故障排查

### DNS 解析问题

如果域名无法解析，确保 Tailscale DNS 配置正确：

```bash
# 检查 Tailscale 状态
tailscale status

# 更新 DNS 配置
tailscale up --accept-dns --ssh

# 验证 DNS 解析
ping myclaw.taild48f74.ts.net
```

### origin not allowed 错误

检查 allowedOrigins 配置是否包含完整的访问地址：

```bash
su - cccc -c 'openclaw config get gateway.controlUi.allowedOrigins'
```

### 服务启动失败

```bash
# 检查服务状态
systemctl status openclaw-cccc

# 查看日志
journalctl -u openclaw-cccc -n 50
```

---

## 相关文件位置

| 文件 | 位置 |
|------|------|
| 安装脚本 | `/root/setup-openclaw.sh` |
| OpenClaw 全局安装 | `/usr/local/bin/openclaw` |
| 用户配置目录 | `/home/<用户名>/.openclaw/` |
| 环境变量文件 | `/opt/openclaw-<用户名>.env` |
| systemd 服务文件 | `/etc/systemd/system/openclaw-<用户名>.service` |

---

*本文档最后更新于 2026-05-06*