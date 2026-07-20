# Lab Network

实验室局域网与 Tailscale 远程访问部署资料。

本项目整理了一套面向测序工作站、NAS 和实验室电脑的网络方案：使用独立 2.5GbE 内网承载测序数据流，工作站通过单独接口接入校园网，校外设备通过 Tailscale 安全访问 Linux 工作站。

## 项目目标

- 建立与校园网隔离的高速实验室数据内网。
- 让 P2 Solo 采集数据优先写入工作站本地 SSD，再后台同步到 NAS。
- 保留 SSH 命令行和 RDP 图形桌面两种远程管理方式。
- 避免未经批准的 DHCP、桥接、NAT 共享认证和公网端口暴露。
- 提供可审阅、可验收、可长期维护的实施文档和模板。

## 推荐架构

```mermaid
flowchart LR
    P2["P2 Solo"] -->|"USB-C"| WS["Ubuntu 工作站"]
    WS -->|"2.5GbE: 192.168.50.1/24"| SW["2.5G 交换机"]
    NAS["NAS: 192.168.50.10/24"] --> SW
    PC["实验室电脑: 192.168.50.101-199/24"] --> SW
    WS -->|"Wi-Fi 或独立有线网卡"| CAMPUS["校园网"]
    MAC["校外 MacBook"] -->|"Tailscale"| WS
```

工作站是双网络主机，不是软路由。实验室内网接口不设置默认网关和 DNS，不启用桥接、IP Forwarding、NAT 或 Internet Connection Sharing。

## 快速入口

- [项目概览](docs/overview.md)
- [网络拓扑与地址规划](docs/topology.md)
- [实施指南](docs/implementation-guide.md)
- [Tailscale 远程访问](docs/tailscale-remote-access.md)
- [NAS 与测序数据流](docs/nas-and-data-flow.md)
- [安全加固](docs/security-hardening.md)
- [故障排查](docs/troubleshooting.md)
- [参考资料](docs/references.md)

## 清单与模板

- [实施前检查清单](checklists/pre-deployment-checklist.md)
- [最终验收清单](checklists/acceptance-checklist.md)
- [运行维护清单](checklists/maintenance-checklist.md)
- [向学校网络中心咨询模板](templates/network-center-request-template.md)
- [设备台账模板](templates/device-inventory.csv)
- [IP 地址规划模板](templates/ip-address-plan.csv)
- [变更记录模板](templates/change-log-template.md)

## 配置片段

- [Ubuntu NetworkManager 内网配置](configs/ubuntu-networkmanager-lab-lan.md)
- [SSH 安全加固](configs/ssh-hardening.md)
- [UFW 防火墙规则](configs/ufw-rules.md)
- [MacBook SSH 配置示例](configs/macbook-ssh-config-example)

## 合规与安全边界

实施前应确认学校网络中心对科研工作站接入、远程组网工具、固定设备认证和服务器接入方式的政策。

本项目不建议也不提供以下做法：

- 将实验室交换机直接接回校园网。
- 在校园网侧私设 DHCP 服务。
- 桥接校园网和实验室数据内网。
- 开启 NAT 或 Internet Connection Sharing 共享校园网认证。
- 将 SSH、RDP 或 NAS 服务直接映射到公网。

## 原始文档

Word 版完整教程保留在：

- [实验室局域网与Tailscale远程访问完整教程.docx](instruction/实验室局域网与Tailscale远程访问完整教程.docx)

## 项目状态

当前状态：`draft`

建议在真实部署后补充设备型号、接口名称、测试截图、验收记录和学校网络中心反馈。

