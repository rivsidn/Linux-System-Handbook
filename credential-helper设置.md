
credential.helper 是 Git 的“凭据存储后端”，store 只是其中最简单、也最不安全的一种，因为它把
Token 明文写入磁盘。

常见选项如下：

 Helper              保存位置                      安全性    特点
━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 store               ~/.git-credentials                低    永久明文保存
──────────────────  ────────────────────────────  ────────  ──────────────────────────────
 cache               内存                              中    到期或重启后消失
──────────────────  ────────────────────────────  ────────  ──────────────────────────────
 manager             系统密钥环                        高    Git Credential Manager，推荐
──────────────────  ────────────────────────────  ────────  ──────────────────────────────
 libsecret           Linux 密钥环                      高    常用于 GNOME、Secret Service
──────────────────  ────────────────────────────  ────────  ──────────────────────────────
 osxkeychain         macOS Keychain                    高    macOS 原生
──────────────────  ────────────────────────────  ────────  ──────────────────────────────
 wincred             Windows Credential Manager      较高    较旧的 Windows helper
──────────────────  ────────────────────────────  ────────  ──────────────────────────────
 gh 提供的 helper    GitHub CLI 管理                   高    适用于 GitHub，使用方便

### 1. 临时保存在内存：cache

git config --global credential.helper 'cache --timeout=3600'

这里的 3600 是保存一小时。它不会将 Token 明文写入凭据文件，但重启、进程退出或超时后需要重新认证。

适合临时环境，不太适合每天使用的个人电脑。

### 2. Git Credential Manager：推荐

如果系统已经安装 Git Credential Manager：

git config --global credential.helper manager

它通常会把凭据放入操作系统的安全密钥环，而不是 ~/.git-credentials。

检查是否已经安装：

git credential-manager --version

某些旧版本使用：

git credential-manager-core --version

> 密钥环就是对token 又做了一层加密.

### 3. Linux 的 libsecret

如果系统安装了 git-credential-libsecret，可以配置：

git config --global credential.helper libsecret

它会通过 Secret Service 把凭据保存到 GNOME Keyring、KWallet 等系统密钥环中。

先检查是否可用：

command -v git-credential-libsecret
git help -a | rg credential

不同 Linux 发行版对它的打包方式和安装位置不同，因此不一定默认存在。

### 4. 使用 GitHub CLI

> 就是github 对各种方式做了一层封装.
> gh 本身可以存储token，但是做不到根据仓库自动切换到指定用户.

针对 GitHub，也可以让 gh 帮 Git 配置认证：

gh auth login
gh auth setup-git
gh auth status

gh auth login 会优先尝试使用系统密钥环。需要注意，如果系统没有可用的密钥环，GitHub CLI 可能退回到普
通文件存储；登录时一般会显示相应提示。

可以检查状态：

gh auth status

### 5. SSH：你的多账号场景更推荐

SSH 不属于 credential.helper，但对同一台电脑上的多个 GitHub 账号来说，通常比 HTTPS Token 更清晰。每
个账号使用独立 SSH Key，再通过 ~/.ssh/config 的 Host 别名区分：

Host github-rivsidn
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_rivsidn
    IdentitiesOnly yes

Host github-rivsidn-yc
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_rivsidn_yc
    IdentitiesOnly yes

对应远端：

git@github-rivsidn:rivsidn/example.git
git@github-rivsidn-yc:rivsidn-yc/omarchy.git

这样不需要把 GitHub Token 交给 Git 的 credential helper，也不容易在两个账号之间串号。

### 从 store 切换出去

先查看目前到底配置了哪些 helper：

git config --show-origin --get-all credential.helper

移除全局的 store：

git config --global --unset-all credential.helper

然后选择新的方式。例如 Git Credential Manager：

git config --global credential.helper manager

或者暂时使用内存缓存：

git config --global credential.helper 'cache --timeout=3600'

旧 Token 不会因为修改配置而自动从 ~/.git-credentials 消失。确认不再需要后，可以只删除 GitHub 条目：

printf "protocol=https\nhost=github.com\n\n" |
    git credential-store erase

随后检查：

cat ~/.git-credentials

如果这个文件已经空了，可以再删除空文件。对于你同时使用 rivsidn 和 rivsidn-yc 的情况，我更建议使用前
面讲的“两个 SSH Key + 两个 Host 别名”。

