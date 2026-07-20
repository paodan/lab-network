# UFW 防火墙规则

以下规则假设 SSH 和 RDP 只允许从 Tailscale 接口访问。

查看状态：

```bash
sudo ufw status verbose
```

允许 Tailscale 访问 SSH：

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp
```

允许 Tailscale 访问 RDP：

```bash
sudo ufw allow in on tailscale0 to any port 3389 proto tcp
```

启用前请确认当前 SSH 会话不会被误断开。生产环境建议明确默认策略：

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

启用：

```bash
sudo ufw enable
sudo ufw status numbered
```

