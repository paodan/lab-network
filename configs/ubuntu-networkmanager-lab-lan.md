# Ubuntu NetworkManager 内网配置

先识别 2.5G 内网接口名称：

```bash
ip -br link
ip -br addr
nmcli device status
```

假设接口为 `eno2`，配置静态地址：

```bash
sudo nmcli con add type ethernet ifname eno2 con-name lab-lan \
  ipv4.method manual ipv4.addresses 192.168.50.1/24 \
  ipv4.never-default yes ipv6.method disabled

sudo nmcli con up lab-lan
```

验证：

```bash
ip addr show eno2
ip route
```

实验室内网接口不应提供默认网关或 DNS。

