# Contributing

欢迎通过 issue 或 pull request 改进本项目。

## 建议贡献内容

- 补充实际部署记录和验收结果。
- 修正命令、路径、接口名或系统版本差异。
- 增加学校网络中心反馈和合规注意事项。
- 改进 NAS 权限、备份、恢复演练和运维流程。
- 补充不同 Ubuntu、DSM 或 Tailscale 版本下的差异。

## 文档约定

- Markdown 文档放在 `docs/`、`checklists/`、`configs/` 或 `templates/`。
- 原始 Word 交付文档保留在 `instruction/`。
- 配置示例应使用占位符，不提交真实 IP、账号、密钥、密码或学校内部敏感信息。
- 涉及网络接入、认证、VPN、远程组网的建议应明确合规前提。

## Pull Request 检查

- [ ] 没有提交密码、密钥、Token 或个人敏感信息。
- [ ] 没有建议未经批准的 NAT、桥接、DHCP 或公网端口映射。
- [ ] 命令示例标注了适用系统或前提。
- [ ] 文档链接可访问。

