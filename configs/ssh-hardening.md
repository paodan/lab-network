# SSH 安全加固

## MacBook 生成密钥

```bash
ssh-keygen -t ed25519
ssh-copy-id <Linux用户名>@<工作站Tailscale-IP>
```

确认新终端窗口可以通过密钥登录后，再关闭密码登录。

## 关闭密码登录

编辑：

```bash
sudo nano /etc/ssh/sshd_config.d/00-disable-password.conf
```

写入：

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

检查并重载：

```bash
sudo sshd -t
sudo sshd -T | grep -E 'pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin'
sudo systemctl reload ssh
```

## 日志审计

```bash
w
last -ai
sudo journalctl -u ssh --since today | grep 'Accepted'
sudo journalctl -u ssh --since today | grep -E 'Failed|Invalid user|authentication failure'
tailscale status
```

