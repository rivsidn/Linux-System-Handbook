
用于提供认证.



credential.helper 的功能是：帮助 Git 获取、保存和删除访问远程服务器所需的用户名及凭据。

当你通过 HTTPS 操作 GitHub，例如：

git push
git pull
git fetch
git clone

GitHub 需要确认你的身份。现在 GitHub 不再接受账户密码进行 Git 操作，所以这里的“密码”通常是 Personal Access Token（PAT）。

Git 的认证过程大致是：

执行 git push
    ↓
Git 询问 credential.helper
    ↓
helper 查找用户名和 Token
    ↓
找到：交给 Git，用它向 GitHub 认证
没找到：Git 提示你登录或输入凭据
    ↓
认证成功后，helper 可能保存新凭据

所以，credential.helper 不是凭据本身，而是一个“凭据管理工具”的配置。

例如：

git config --global credential.helper store

意思是：

> 让 Git 使用名为 store 的 helper 管理 HTTPS 凭据。

store 收到 Git 的请求后，会从 ~/.git-credentials 查找凭据；新凭据也可能被它保存到该文件中。

不同 helper 的主要区别是“凭据保存在哪里、保存多久以及是否加密”：

credential.helper=store

永久保存到磁盘，默认是明文。

credential.helper='cache --timeout=3600'

临时保存在内存中，一小时后失效。

credential.helper=manager

交给 Git Credential Manager，通常保存到系统的安全密钥环。

还有一个关键点：它主要服务于 HTTP/HTTPS 远端。例如：

https://github.com/rivsidn-yc/omarchy.git

如果使用 SSH 远端：

git@github-rivsidn-yc:rivsidn-yc/omarchy.git

通常就不使用 Git 的 credential.helper；SSH 会通过 SSH Key、ssh-agent 和 ~/.ssh/config 完成认证。

另外，不要把它和 commit 身份配置混淆：

git config user.name
git config user.email

这两个决定 commit 中记录的作者信息。

git config credential.helper

这个决定 Git 通过 HTTPS 连接 GitHub 时，从哪里取得登录凭据。

简单地说：

- user.name / user.email：这次提交写的是谁。
- credential.helper：谁有权限把提交推到远程仓库。
- remote.origin.url：要连接哪个远程仓库，以及使用 HTTPS 还是 SSH。

