
› 是这么回事，我有两个号，rivsidn、rivsidn-yc，这个仓库是在rivsidn-yc 上创建的，我现在想使用这个账号提
  交.

  我一台PC 上只能使用一个账号么？


• 不是，一台 PC 可以同时使用多个 GitHub 账号。关键是区分两件事：

  - “谁有权限 push”：由 HTTPS Token 或 SSH Key 决定。
  - “commit 显示是谁提交的”：由仓库里的 user.name 和 user.email 决定。

  你的场景推荐使用“SSH Key + Host 别名”，每个 GitHub 账号使用一把独立密钥，长期最稳定。

  推荐方案：SSH 多账号

  1. 为 rivsidn-yc 创建独立 SSH Key：

  ssh-keygen -t ed25519 -C "rivsidn-yc 的 GitHub 邮箱" -f ~/.ssh/id_ed25519_rivsidn_yc

  2. 查看公钥：

  cat ~/.ssh/id_ed25519_rivsidn_yc.pub

  复制输出，登录 GitHub 的 rivsidn-yc 账号，进入：

  Settings → SSH and GPG keys → New SSH key

  3. 编辑 ~/.ssh/config，为两个账号配置不同别名：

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

  如果 rivsidn 账号还没有单独的密钥，也可以之后再创建；当前只配置 github-rivsidn-yc 这一段即可。

  4. 测试 rivsidn-yc 的认证：

  ssh -T git@github-rivsidn-yc

  成功时会看到类似：

  Hi rivsidn-yc! You've successfully authenticated...

  5. 把当前仓库切换到这个 SSH 身份：

> 可以通过这种方式设置身份.

  git remote set-url origin git@github-rivsidn-yc:rivsidn-yc/omarchy.git
  git remote -v

  然后推送：

  git push --set-upstream origin main

  设置当前仓库的 commit 身份

  只针对当前仓库设置，不影响其他项目：

  git config user.name "rivsidn-yc"
  git config user.email "rivsidn-yc 账号中已验证的邮箱"

  可以检查：

  git config user.name
  git config user.email

  GitHub 根据 commit 中的邮箱关联账号，因此这里应该使用 rivsidn-yc 账号已验证的邮箱，也可以使用该账号
  GitHub 设置页提供的 noreply 邮箱。

  这个设置只影响后续 commit。已经创建的 commit 不会因为修改配置而自动更换作者。

  以后两个账号的仓库分别使用：

  git@github-rivsidn:用户名/仓库.git
  git@github-rivsidn-yc:用户名/仓库.git

  例如：

  git clone git@github-rivsidn: rivsidn/some-repo.git
  git clone git@github-rivsidn-yc:rivsidn-yc/omarchy.git

  第一条实际使用时需要去掉冒号后的空格：

  git clone git@github-rivsidn:rivsidn/some-repo.git

  这样两个账号可以在同一台 PC 上长期共存，也不需要每次退出再重新登录。

