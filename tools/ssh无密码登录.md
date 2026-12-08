## SSH公钥认证

### 本地生成密钥

```bash
# 生成密钥
ssh-keygen -t rsa
# 或
ssh-keygen -b 4096 -t rsa
```

执行命令需要两次输入密码，服务器导入公钥之后第一次登录需要输入该密码。

> $ ssh-keygen -t rsa
> Generating public/private rsa key pair.
> **Enter file in which to save the key (/home/yuchao/.ssh/id_rsa):**
> **Enter passphrase (empty for no passphrase):** 
> **Enter same passphrase again:** 
> Your identification has been saved in /home/yuchao/.ssh/id_rsa
> Your public key has been saved in /home/yuchao/.ssh/id_rsa.pub
> The key fingerprint is:
> SHA256:IOADRe/QfJGIDZErAXCPguZUPmajhQudYYghXUVBM/s yuchao@yuchao
> The key's randomart image is:
> +---[RSA 3072]----+
> |X*XO.=Oo         |
> |**BXo .=         |
> |+=BO* +          |
> |*.B+oo o         |
> | =  .   E        |
> |                 |
> |                 |
> |                 |
> |                 |
> +----[SHA256]-----+

### 上传公钥到服务器

```bash
ssh-copy-id -i ~/.ssh/id_xxx.pub username@server-ip
```

输入用户密码即可，`SSH`公钥就会自动上传了，公钥保存在服务器的`.ssh/authorized_keys` 中。此后登录服务器，仅仅第一次需要输入密钥密码， 之后不想要输入密码。


## GNOME Keyring 管理 SSH 密码

当设备只支持密码认证时，可以在运行 SSH 客户端的 Linux 桌面上使用 GNOME Keyring 保存密码，通过 `SSH_ASKPASS` 辅助程序向 SSH 提供密码。
Codex 也可以使用普通的 `ssh` 命令登录已授权的设备。

### 安装工具

Ubuntu GNOME 桌面环境：

```bash
sudo apt install libsecret-tools
mkdir -p ~/.local/bin
```

Keyring 需要在当前用户的桌面会话中解锁。

### 保存地址组凭据

示例中两个设备组分别共用一套登录凭据。

| 地址组  | 网段             | 用户名 |
|---------|------------------|--------|
| lab     | `192.168.1.0/24` | admin  |
| staging | `192.168.2.0/24` | admin  |

在自己的终端中执行以下命令，按提示输入各组的密码。

```bash
secret-tool store --label="Lab SSH" service ssh group lab user admin
secret-tool store --label="Staging SSH" service ssh group staging user admin
```

参数含义如下。

| 参数          | 含义                     |
|---------------|--------------------------|
| `store`       | 保存凭据                 |
| `--label`     | Keyring 中显示的记录名称 |
| `service ssh` | 服务类型                 |
| `group lab`   | 自定义地址组名称         |
| `user admin`  | 登录用户名               |

`service`、`group` 和 `user` 都是查询属性，密码作为秘密值保存。同组可以为不同用户名保存独立凭据。重复存储相同属性可更新对应密码。Keyring 的属性采用字符串精确匹配，网段匹配由辅助程序负责。

### 配置 SSH_ASKPASS

创建 `~/.local/bin/device-askpass` 文件。程序只处理符合 OpenSSH 密码提示格式且包含已配置 IP 地址的请求。

```python
#!/usr/bin/env python3
import ipaddress
import os
import re
import sys

groups = {
    "192.168.1.0/24": "lab",
    "192.168.2.0/24": "staging",
}

if len(sys.argv) != 2:
    sys.exit(1)

match = re.fullmatch(r"([^@\s]+)@([0-9.]+)'s password:\s*", sys.argv[1])
if not match:
    sys.exit(1)

user, host = match.groups()
try:
    address = ipaddress.ip_address(host)
except ValueError:
    sys.exit(1)

for network, group in groups.items():
    if address in ipaddress.ip_network(network):
        os.execv("/usr/bin/secret-tool", [
            "secret-tool", "lookup",
            "service", "ssh", "group", group, "user", user,
        ])

sys.exit(1)
```

设置执行权限。

```bash
chmod 700 ~/.local/bin/device-askpass
```

在 `~/.ssh/config` 中添加对应地址组的 SSH 配置。

```sshconfig
Host 192.168.1.* 192.168.2.*
    User admin
    PreferredAuthentications password
    StrictHostKeyChecking yes
    NumberOfPasswordPrompts 1
```

首次连接每台设备前，在自己的终端中手动核对主机指纹并将其加入 `known_hosts`。例如暂时使用 `ssh -o StrictHostKeyChecking=ask admin@192.168.1.10`。

### 使用普通 SSH 命令

在要使用此凭据机制的终端设置环境变量。

```bash
export SSH_ASKPASS="$HOME/.local/bin/device-askpass"
export SSH_ASKPASS_REQUIRE=force
```

只能在自己这个终端设置。

登录已有凭据的设备或执行命令。

```bash
ssh 192.168.1.10
ssh admin@192.168.2.20 'uname -a'
```

SSH 自动调用辅助程序，程序根据 IP 和用户名找到对应凭据，将密码直接交给 SSH。新增同组设备时无需再次保存密码。如果需要添加其他地址组，应同步更新凭据记录、辅助程序和 SSH 配置。

`SSH_ASKPASS_REQUIRE=force` 会影响当前环境中的其他 SSH 密码提示，因此建议仅在需要该机制的终端设置。退出该环境或执行以下命令即可恢复普通的交互认证。

```bash
unset SSH_ASKPASS SSH_ASKPASS_REQUIRE
```

### Codex 使用方式

在设置上述环境变量的终端启动 Codex 并告诉它使用 `ssh` 登录指定地址。Codex 必须能够访问当前用户的 Keyring 会话和目标设备网络，沙箱限制可能要求用户批准沙箱外执行。

密码无需出现在对话、SSH 参数或明文配置中。拥有当前用户任意命令执行权限的程序仍可能主动读取已解锁的 Keyring，因此该方案无法提供对 Codex 的强制凭据隔离。设备支持公钥认证时，可以使用加密私钥与 SSH Agent。


## 附录

### secret-tool 使用说明

```
# 存储
secret-tool store --label='Label' {attribute} {value} ...
# 查找
secret-tool lookup {attribute} {value} ...
# 清空
secret-tool clear {attribute} {value} ...
# 搜索
secret-tool search [--all]{attribute} {value} ...
```

### 参考资料

- [SSH无密码登录：只需两个简单步骤 (Linux)](https://www.linuxdashen.com/ssh-key：两个简单步骤实现ssh无密码登录)
- [OpenSSH 客户端手册](https://man.openbsd.org/ssh.1)
- [GNOME libsecret](https://gnome.pages.gitlab.gnome.org/libsecret/)
- [Secret Service 查询属性规范](https://specifications.freedesktop.org/secret-service/latest/lookup-attributes.html)
