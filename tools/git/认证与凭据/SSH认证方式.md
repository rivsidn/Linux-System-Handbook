
› SSH 会通过 SSH Key、ssh-agent 和 ~/.ssh/config 完成认证。

给我解释一下，SSH 的认证方式


• SSH 认证的核心思想是：使用私钥证明身份，而不把私钥或账户密码发送给 GitHub。

你可以把 SSH Key 理解成一套成对的钥匙：

私钥：保存在你的电脑上，绝不能交给别人
公钥：上传到 GitHub，可以公开

例如：

~/.ssh/id_ed25519          私钥
~/.ssh/id_ed25519.pub      公钥

## SSH 认证过程

假设执行：

git push

并且远程地址是：

git@github.com:rivsidn-yc/omarchy.git

认证过程大致如下：

Git
  ↓ 调用 SSH
连接 github.com
  ↓
GitHub 表明自己的服务器身份
  ↓
你的电脑检查 ~/.ssh/known_hosts
  ↓
GitHub 要求客户端证明身份
  ↓
客户端使用私钥完成数字签名
  ↓
GitHub 使用已上传的公钥验证签名
  ↓
验证成功，GitHub 找到公钥所属账号
  ↓
GitHub 再检查该账号是否有仓库权限
  ↓
允许或拒绝 push

这里涉及两个方向的身份验证：

1. 你的电脑确认对方真的是 GitHub。
2. GitHub 确认你拥有某个 SSH 私钥。

### 第一步：服务器证明自己的身份

第一次执行：

ssh -T git@github.com

可能看到：

The authenticity of host 'github.com' can't be established.
Are you sure you want to continue connecting?

接受后，GitHub 服务器的主机公钥信息会记录到：

~/.ssh/known_hosts

以后再次连接时，SSH 会检查服务器身份是否与记录一致。

这一步主要用于防止你连接到冒充 GitHub 的服务器。

### 第二步：客户端证明自己的身份

你的电脑会选择一把私钥，例如：

~/.ssh/id_ed25519

GitHub 发送一段临时数据，你的 SSH 客户端用私钥对它进行数字签名。

GitHub 使用你之前上传的公钥验证签名：

本地私钥签名
       ↓
GitHub 上的公钥验证

验证成功只能说明：

> 当前连接者确实持有与该公钥匹配的私钥。

整个过程中，私钥不会发送给 GitHub。GitHub 保存的只是公钥。

## SSH Key 是什么

通常使用下面的命令生成：

ssh-keygen -t ed25519 -C "your-email@example.com"

它会生成两个文件：

~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub

其中：

- id_ed25519 是私钥，必须保密。
- id_ed25519.pub 是公钥，可以上传到 GitHub。
- -C 后面的内容只是备注，不参与账号认证。

公钥内容大概是：

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... your-email@example.com

将它添加到 GitHub：

GitHub → Settings → SSH and GPG keys → New SSH key

GitHub 会把这把公钥与当前 GitHub 账号关联。

## ssh-agent 是什么

如果生成私钥时为它设置了密码短语（passphrase），使用私钥时需要解锁。

ssh-agent 是一个在内存中管理已解锁私钥的程序。你可以把私钥加入 agent：

ssh-add ~/.ssh/id_ed25519

输入一次密码短语之后，一段时间内进行 git push 时，通常不需要重复输入。

查看 agent 中已经加载的密钥：

ssh-add -l

这里要区分：

- SSH 私钥：真正用于证明身份。
- 私钥的 passphrase：保护本地私钥文件。
- ssh-agent：临时保存已解锁的私钥状态。

ssh-agent 并不是必须的。如果私钥没有设置 passphrase，SSH 可以直接读取私钥文件；如果设置了，SSH 也可
以每次提示输入。agent 主要是为了安全性和使用方便。

## ~/.ssh/config 是什么

~/.ssh/config 用来告诉 SSH：

> 连接某个主机时，应该使用什么用户名、地址和私钥。

例如：

Host github.com
   lk143

GitHub.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

字段含义：

- Host：命令中使用的主机名或别名。
- HostName：实际连接的服务器。
- User：SSH 用户；GitHub 固定使用 git。
- IdentityFile：指定使用哪一个私钥。
- IdentitiesOnly yes：只使用明确指定的私钥，避免试用其他密钥。

不过，上面的片段应写成标准形式：

Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

如果不写 ~/.ssh/config，SSH 也会尝试默认名称的私钥，比如：

~/.ssh/id_ed25519
~/.ssh/id_rsa

因此，配置文件也不是必需的。但在一台电脑使用多个 GitHub 账号时，它非常重要。

## 两个 GitHub 账号为什么需要 Host 别名

你有两个账号：

rivsidn
rivsidn-yc

假设它们各自使用一把私钥：

~/.ssh/id_ed25519_rivsidn
~/.ssh/id_ed25519_rivsidn_yc

可以配置：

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

这里的：

github-rivsidn
github-rivsidn-yc

只是你在本机定义的别名。两者最终都连接到：

github.com

但会选择不同的私钥：

github-rivsidn
    → id_ed25519_rivsidn
    → GitHub 识别为 rivsidn

github-rivsidn-yc
    → id_ed25519_rivsidn_yc
    → GitHub 识别为 rivsidn-yc

对应的仓库地址分别写成：

git@github-rivsidn:rivsidn/some-repo.git
git@github-rivsidn-yc:rivsidn-yc/omarchy.git

例如当前仓库使用第二个账号：

git remote set-url origin git@github-rivsidn-yc:rivsidn-yc/omarchy.git

测试账号对应关系：

ssh -T git@github-rivsidn-yc

成功时 GitHub 会返回类似：

Hi rivsidn-yc! You've successfully authenticated, but GitHub does not provide shell access.

“does not provide shell access” 不是报错。它表示 SSH 身份认证已经成功，但 GitHub 不允许你通过 SSH 登
录一台普通服务器终端；这个 SSH 通道只用来执行 Git 等受支持的操作。

## SSH 认证成功不等于一定能 push

SSH Key 认证解决的是：

> GitHub 识别出你是哪个账号。

然后 GitHub 还会检查：

> 这个账号是否有目标仓库的写权限？

因此可能出现：

SSH 认证成功为 rivsidn

但你尝试向仅属于 rivsidn-yc 的私有仓库推送，仍然会被拒绝。

完整判断是：

私钥
  → GitHub 找到对应公钥
  → 识别为某个 GitHub 账号
  → 棾查这个账号对目标仓库的权限
  → 允许或拒绝操作

最后概括一下三个组件：

- SSH Key：实际用于证明身份。
- ssh-agent：在内存中管理和解锁私钥，属于可选组件。
- ~/.ssh/config：决定连接某个地址时选择哪把私钥，也是可选组件；多账号时强烈建议使用。



› 接受后，GitHub 服务器的主机公钥信息会记录到：

  ~/.ssh/known_hosts


  这句话的意思是，User 本地也会存储github server 的公钥？


• 对，理解得基本正确：用户本地会保存 GitHub SSH 服务器的“主机公钥”信息，通常记录在：

  ~/.ssh/known_hosts

  不过需要区分两类公钥，它们用途正好相反。

   公钥                 保存在哪里                       用来验证谁
  ━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   GitHub 的主机公钥    你的 ~/.ssh/known_hosts          你的电脑验证 GitHub 服务器
  ───────────────────  ───────────────────────────────  ────────────────────────────
   你的用户公钥         GitHub 账号的 SSH Keys 设置中    GitHub 验证你的电脑/私钥

  完整过程是双向的：

  你的电脑                                   GitHub
     │                                        │
     │  用 known_hosts 中的主机公钥            │
     │  验证对方确实是 GitHub  ───────────────→ │
     │                                        │
     │  ←──────── 用 GitHub 保存的用户公钥      │
     │             验证你持有对应私钥            │

  更准确地说，known_hosts 记录通常包含：

  github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...

  包括：

  - 主机名，例如 github.com
  - 密钥类型，例如 ssh-ed25519
  - GitHub SSH 服务器的主机公钥

  也可能看到被哈希处理的主机名：

  |1|一串哈希内容|另一串内容 ssh-ed25519 AAAAC3...

  这种情况下，主机名被隐藏了，但 SSH 仍然可以用它匹配 github.com。

  第一次连接时出现：

  The authenticity of host 'github.com' can't be established.
  Are you sure you want to continue connecting?

  真正的意思是：

  > 我的 known_hosts 中还没有 GitHub 的主机公钥，所以暂时无法确认这个服务器是不是以前信任过的 GitHub。
  > 你是否确认并保存它？

  你接受以后，SSH 保存主机公钥。下次连接时会比较：

  服务器这次提供的主机公钥
              ↕ 比较
  known_hosts 中之前保存的主机公钥

  如果一致，就继续连接。

  如果不一致，SSH 通常会发出类似警告：

  WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!

  这可能意味着：

  - 连接到了冒充 GitHub 的服务器；
  - DNS、代理或网络被劫持；
  - GitHub 合法更换了主机密钥；
  - 本地保存的是过期或错误的记录。

  所以不应该看到警告后就盲目删除 known_hosts 记录，而应先通过 GitHub 官方公布的 SSH key fingerprints
  核对。

  还有一个细节：本地保存的是 GitHub SSH 服务的主机公钥，不是 GitHub 网站的 HTTPS 证书，也不是 GitHub
  某个用户的 SSH 公钥。它代表的是 github.com 这台 SSH 服务的身份。

  一句话概括：

  > GitHub 保存你的公钥，用于确认“你是谁”；你的电脑保存 GitHub 的主机公钥，用于确认“服务器是谁”。


## 主机密钥、用户密钥

• 因为 SSH 服务器本身也有一套公钥和私钥，这套密钥叫作“主机密钥（Host Key）”。

  你之前接触的是“用户密钥”，现在这里说的是另一套完全不同的密钥：

   密钥用途                     私钥保存在哪里    公钥保存在哪里
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━
   服务器证明“我是 GitHub”      GitHub 服务器     用户的 ~/.ssh/known_hosts
  ───────────────────────────  ────────────────  ───────────────────────────
   用户证明“我是 rivsidn-yc”    用户电脑          GitHub 账号设置中

  也就是说，一次 SSH 连接中，双方各有自己的一套密钥：

  你的电脑                              GitHub 服务器

  用户私钥                              用户公钥
  id_ed25519                            GitHub 账号设置
  用于证明“我是某个用户”                 用于验证用户

  GitHub 主机公钥                       GitHub 主机私钥
  known_hosts                           GitHub 自己保管
  用于验证“这是 GitHub”                  用于证明服务器身份

  GitHub 在部署 SSH 服务器时，会预先生成服务器的主机密钥对：

  GitHub 主机私钥：由 GitHub 严格保管
  GitHub 主机公钥：可以公开给所有用户

  普通 SSH 服务器也一样。例如，一台安装了 OpenSSH 的 Linux 服务器通常会有：

  /etc/ssh/ssh_host_ed25519_key       # 主机私钥
  /etc/ssh/ssh_host_ed25519_key.pub   # 主机公钥

  这些密钥通常在服务器安装或初始化时生成。GitHub 是大型基础设施，实际保存和分发方式会更复杂，但原理相
  同。

  连接时，服务器会：

  1. 告诉客户端自己使用哪个主机公钥。
  2. 使用对应的主机私钥签署本次连接的数据。
  3. 客户端使用主机公钥验证签名。
  4. 客户端确认这个公钥是不是自己信任的 GitHub 主机公钥。

  之所以必须有主机私钥，是因为只发送公钥无法证明身份。任何假服务器都可以说：

  > 这是我的公钥，请相信我。

  但假服务器没有 GitHub 真正主机公钥所对应的私钥，所以无法生成能通过验证的签名。

  核心是两次不同方向的证明：

  服务器主机密钥：
  GitHub 向你证明“我是 GitHub”

  用户身份密钥：
  你向 GitHub 证明“我是这个公钥对应的用户”

  因此，SSH 并不是只有用户拥有私钥，而是客户端和服务器都可能拥有各自用途不同的私钥。

