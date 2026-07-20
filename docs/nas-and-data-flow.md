# NAS 与测序数据流

## 建议数据路径

```mermaid
flowchart LR
    P2["P2 Solo 原始信号"] --> WS["工作站本地 8TB SSD"]
    WS -->|"后台同步"| NAS["NAS"]
    NAS --> ANALYSIS["生信分析 / 归档"]
```

测序时优先写工作站本地 SSD，避免将网络或机械盘瞬时抖动引入采集过程。

2.5GbE 实际常见传输速度约 `250-290MB/s`，适合后台归档。未来多客户端并发或频繁传输 TB 级数据时，再评估升级 10GbE。

## NFS 挂载示例

共享路径以 DSM 实际设置为准：

```bash
sudo mkdir -p /data/sequencing
sudo mount -t nfs 192.168.50.10:/volume1/sequencing /data/sequencing
df -h /data/sequencing
```

## SMB 挂载示例

```bash
sudo apt install -y cifs-utils
sudo mkdir -p /data/sequencing
sudo mount -t cifs //192.168.50.10/sequencing /data/sequencing \
  -o username=<NAS用户>,vers=3.0
```

## 凭据保护

不要把 NAS 密码直接写入公开脚本、Shell 历史或世界可读的 `/etc/fstab`。生产环境应使用权限为 `600` 的凭据文件或受控密钥管理方式。

## 备份提醒

NAS 快照不等于备份。重要数据至少保留第二份独立副本，并定期做恢复测试。

