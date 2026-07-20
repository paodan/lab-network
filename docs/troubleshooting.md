# 故障排查

| 现象 | 优先检查 | 处理方向 |
| --- | --- | --- |
| 工作站能上网但访问不了 NAS | `ip route`、两端 IP 和掩码、交换机链路灯 | 确保都在 `192.168.50.0/24` 且无重复 IP |
| 插线后工作站不能上网 | 内网口是否设置了默认网关/DNS | 删除内网默认路由，校园接口保留唯一默认网关 |
| 2.5G 只协商到 1G | `ethtool`、网线、端口规格 | 更换 Cat6/Cat6A 成品线，确认交换机/NAS端口为 2.5G |
| Tailscale 显示离线 | 校园 Portal、工作站休眠、系统时间 | 恢复互联网认证，禁用自动睡眠 |
| SSH 超时 | Tailscale 在线性、`100.x` 地址、UFW | `ping` 后用 `nc` 测试 22 端口 |
| SSH Permission denied | Linux 短用户名、`authorized_keys` 权限 | 检查 `~/.ssh` 为 `700`、`authorized_keys` 为 `600` |
| RDP 黑屏 | 会话模式、显示器、GNOME 服务 | 改用远程登录或保持显示器连接；SSH 重启服务 |
| NAS 传输慢 | `iperf3` 与磁盘性能分别测试 | 先定位网络还是硬盘、RAID、小文件瓶颈 |

## 常用命令

| 目的 | 命令 |
| --- | --- |
| 查看接口和 IP | `ip -br addr` |
| 查看路由 | `ip route` |
| 查看 NetworkManager | `nmcli device status` |
| 查看 2.5G 链路 | `sudo ethtool eno2` |
| 测试 NAS | `ping -c 4 192.168.50.10` |
| 查看 Tailscale | `tailscale status` |
| 查看 Tailscale IP | `tailscale ip -4` |
| SSH 登录 | `ssh lab-workstation` |
| 新建后台会话 | `tmux new -s analysis` |
| 恢复后台会话 | `tmux attach -t analysis` |
| 当前登录 | `w` |
| 历史登录 | `last -ai` |
| SSH 日志 | `sudo journalctl -u ssh --since today` |

