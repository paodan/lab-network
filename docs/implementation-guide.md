# 实施指南

## 方案 A：工作站 Wi-Fi 上校园网

1. P2 Solo 用原装 USB-C 线直连工作站主板接口。
2. 工作站板载 2.5G 网口用 Cat6/Cat6A 成品线连接 2.5G 交换机。
3. NAS 的 2.5G 网口连接同一交换机。
4. 实验室电脑的有线网口连接同一交换机。
5. 工作站和实验室电脑分别通过校园 Wi-Fi 完成 Portal 认证。
6. 实验室交换机不要连接校园网墙口。

## 方案 B：工作站有线上校园网

给工作站增加一张千兆或 2.5G PCIe 网卡。新增网卡连接校园墙口并自动获取 IP；原有板载 2.5G 网卡继续连接实验室交换机。

该方案通常比 Wi-Fi 更适合长期无人值守。

## Ubuntu 工作站内网配置

先识别接口名称：

```bash
ip -br link
ip -br addr
nmcli device status
```

假设 2.5G 内网接口为 `eno2`：

```bash
sudo nmcli con add type ethernet ifname eno2 con-name lab-lan \
  ipv4.method manual ipv4.addresses 192.168.50.1/24 \
  ipv4.never-default yes ipv6.method disabled

sudo nmcli con up lab-lan
```

确认实验室接口没有默认网关：

```bash
ip addr show eno2
ip route
```

正确路由应只有一个校园网默认路由，并包含实验室内网直连路由：

```text
default via <校园网网关> dev <校园网接口>
192.168.50.0/24 dev eno2 proto kernel scope link src 192.168.50.1
```

## NAS 配置

在群晖 DSM 中进入“控制面板 -> 网络 -> 网络界面”，选中连接实验室交换机的 2.5G 接口，配置：

```text
IP 地址：192.168.50.10
子网掩码：255.255.255.0
默认网关：留空
DNS 服务器：留空
```

NAS 管理页面、SMB/NFS 共享和 SSH 仅应绑定或允许实验室内网访问。初期不要把 NAS 直接连接校园网。

## 实验室电脑配置

实验室电脑采用“双连接”：

```text
Wi-Fi：自动获取 IP/DNS，完成校园网认证
有线：192.168.50.101/24，不填写网关和 DNS
```

## 连通性和速度验证

```bash
# 工作站测试 NAS
ping -c 4 192.168.50.10

# NAS 或电脑测试工作站
ping -c 4 192.168.50.1
```

确认链路速度：

```bash
sudo ethtool eno2 | grep -E 'Speed|Duplex|Link detected'
```

`2.5GbE` 良好状态下，`iperf3` 通常应接近 `2.2-2.4Gbit/s`。

