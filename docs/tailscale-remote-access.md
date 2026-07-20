# Tailscale 远程访问

Tailscale 为校外 MacBook 和校园内 Linux 工作站建立加密虚拟网络。工作站主动向外建立连接，通常不需要校园网分配公网 IP，也不需要在校园出口做端口映射。

正式使用前，应确认学校允许科研工作站安装此类组网工具。

## Ubuntu 工作站安装

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale status
tailscale ip -4
```

浏览器打开命令给出的认证链接，使用与 MacBook 相同的 Tailscale 账号授权，并记录工作站的 `100.x.x.x` 地址。

## MacBook 验证

```bash
ping <工作站Tailscale-IP>
nc -vz <工作站Tailscale-IP> 22
```

## 安装 SSH 服务

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

如果启用了 UFW，仅允许 Tailscale 接口访问 SSH：

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw status
```

## 从 MacBook 登录

```bash
ssh <Linux用户名>@<工作站Tailscale-IP>
```

长时间任务建议使用 `tmux` 或 Slurm，不要依赖普通 SSH 窗口持续在线。

## 图形桌面

Ubuntu 可使用“桌面共享”或“远程登录”。

| 模式 | 含义 | 推荐用途 |
| --- | --- | --- |
| 桌面共享 | 控制本地显示器上已经登录的同一桌面 | 观察或操作 MinKNOW 当前会话 |
| 远程登录 | 从远程登录一个桌面会话 | 无人值守的图形管理 |

UFW 规则示例：

```bash
sudo ufw allow in on tailscale0 to any port 3389 proto tcp
```

MacBook 可使用 Windows App（原 Microsoft Remote Desktop）连接 `100.x.x.x:3389`。

