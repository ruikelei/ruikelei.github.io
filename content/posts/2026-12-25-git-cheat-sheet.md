+++
title = 'Git 命令速查手册'
date = 2026-12-25T11:21:00+08:00
draft = false
tags = ['Git', 'GitHub', '版本控制']
description = '从参与开源项目到维护个人仓库，按场景速查 Git 命令。涵盖同步上游、提交 PR、分支管理、撤销与回退，以及常见问题的处理方法。'
+++

> 适用 Git 2.23+（推荐使用 `switch` / `restore` 等新版命令，替代老式 `checkout` 的多义用法）。
> 针对两大场景：**① Fork 开源仓库参与开发（有上游 upstream）**、**② 维护自己的项目（只有 origin，无上游）**。

---

## 一、初始配置

```bash
# 身份信息（服务器上新环境必做）
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"

# 推荐配置
git config --global init.defaultBranch main      # 新仓库默认分支叫 main
git config --global pull.rebase true             # pull 时默认 rebase，历史更干净
git config --global fetch.prune true             # fetch 时自动清理远端已删除的分支引用
git config --global core.quotepath false         # 中文文件名正常显示
git config --global rebase.autoStash true        # rebase 前自动 stash，结束后自动恢复

# 查看所有配置及来源
git config --list --show-origin
```

---

## 二、场景一：Fork 开源仓库工作流

### 2.1 首次克隆并配置上游（一次性操作）

```bash
# 1. 在 GitHub/Gitee 网页上先 Fork 原仓库到自己账号

# 2. 克隆自己的 fork 到服务器（默认远端名为 origin）
git clone git@github.com:你的用户名/项目名.git
cd 项目名

# 3. 添加上游仓库（原开源仓库），约定俗成命名为 upstream
git remote add upstream https://github.com/原作者/项目名.git

# 4. 防止误推到上游（没有权限也推不上去，但保险起见）
git remote set-url --push upstream no-push

# 5. 确认远端配置：应看到 origin（你的 fork）和 upstream（原仓库）
git remote -v
```

### 2.2 开始工作前：同步本地 + fork 与上游 ⭐

> 每次开始新一轮开发前执行，保证基于最新代码开发，避免 PR 冲突。

```bash
# 1. 拉取上游最新代码（只下载，不改动本地文件）
git fetch upstream

# 2. 切到主分支（开源项目可能是 main 或 master，按实际来）
git switch main

# 3. 将上游主分支合并/变基到本地主分支
git rebase upstream/main        # 推荐：主分支没自己的改动时最干净
# 或者：git merge upstream/main

# 4. 推送到自己的 fork，让远程 fork 也同步
git push origin main
```

**一行版（熟练后使用）：**

```bash
git fetch upstream && git switch main && git rebase upstream/main && git push origin main
```

> 💡 GitHub 网页端 fork 页面有 "Sync fork" 按钮，点了之后本地只需：
> `git switch main && git pull`

### 2.3 建分支 → 修改 → 提交 → 推送

```bash
# 1. 确保主分支已同步（见 2.2），然后从最新主分支创建功能分支
git switch main
git switch -c feat/功能描述          # 创建并切换到新分支（新版命令）

# 2. 修改代码后查看状态和差异
git status
git diff                            # 查看未暂存的改动
git diff --staged                   # 查看已暂存的改动

# 3. 暂存并提交
git add 文件路径                     # 添加指定文件（推荐，避免误提交）
git add -p                          # 交互式分块暂存，精细控制
git commit -m "feat: 简明描述本次改动"

# 4. 首次推送新分支到 fork，并建立跟踪关系
git push -u origin feat/功能描述
# 之后再推送只需：
git push
```

推送后到 GitHub 页面发起 **Pull Request**（base 选上游仓库的主分支，compare 选你 fork 的功能分支）。

### 2.4 PR 期间：让功能分支跟上上游进度

```bash
git fetch upstream                  # 获取上游最新
git switch feat/功能描述
git rebase upstream/main            # 把自己的提交"垫"到上游最新代码之上

# 若有冲突：逐个文件解决后
git add 冲突文件
git rebase --continue
# 想放弃这次 rebase：
git rebase --abort

# rebase 改写了历史，推送需强制（用更安全的 --force-with-lease）
git push --force-with-lease
```

### 2.5 PR 被要求修改时

```bash
git switch feat/功能描述
# 直接修改代码，然后：
git add 文件路径
git commit -m "fix: 按 review 意见修改"
git push                            # PR 会自动更新

# 若维护者要求合并为一个提交（squash）：
git rebase -i upstream/main         # 交互界面中把多余提交标记为 squash/fixup
git push --force-with-lease
```

### 2.6 PR 合并后：清理分支

```bash
git switch main
git fetch upstream --prune
git rebase upstream/main
git push origin main

git branch -d feat/功能描述          # 删除本地分支
git push origin --delete feat/功能描述   # 删除 fork 上的远程分支
```

---

## 三、场景二：维护自己的项目（无上游）

> 只有 origin 一个远端，流程简单许多。

### 3.1 服务器上首次获取代码

```bash
git clone git@github.com:你的用户名/你的项目.git
cd 你的项目

# 已有本地项目要关联远程仓库：
git init
git remote add origin git@github.com:你的用户名/你的项目.git
git push -u origin main
```

### 3.2 开始工作前：同步远程最新

```bash
git switch main
git pull --rebase                   # 拉取并变基（配置过 pull.rebase=true 则直接 git pull）
```

### 3.3 日常开发循环

```bash
git switch -c feat/新功能           # 建功能分支（小改动也可直接在 main 上做）

# ...修改代码...
git status
git add 文件路径
git commit -m "feat: 描述改动"

git push -u origin feat/新功能      # 首次推送
git push                            # 后续推送

# 功能完成后合回主分支
git switch main
git pull --rebase                   # 先同步，防止别处（如另一台电脑）推过代码
git merge feat/新功能
git push
git branch -d feat/新功能           # 删掉已合并的分支
```

### 3.4 多台机器协作同一项目

```bash
# 每台机器开始工作前：
git pull --rebase

# 结束工作后：
git push

# 如果忘了 pull 就 commit，push 被拒绝时：
git pull --rebase && git push
```

---

## 四、日常通用命令

### 4.1 查看状态与历史

```bash
git status                          # 工作区状态
git status -sb                      # 精简版（含分支跟踪信息）
git log --oneline -10               # 最近 10 条提交，单行显示
git log --oneline --graph --all     # 图形化查看所有分支
git show 提交哈希                    # 查看某次提交的完整改动
git diff                            # 工作区 vs 暂存区
git diff --staged                   # 暂存区 vs 最新提交
git diff main feat/xxx              # 比较两个分支
git blame 文件路径                   # 逐行查看谁最后改的
```

### 4.2 分支操作（新版 switch 系列）

```bash
git branch                          # 列出本地分支
git branch -a                       # 含远程分支
git branch -vv                      # 查看分支及其跟踪的远程分支
git switch 分支名                    # 切换分支
git switch -c 新分支                 # 创建并切换
git switch -c 新分支 upstream/main   # 基于上游主分支创建（Fork 场景常用）
git switch -c 新分支 origin/远程分支  # 基于远程分支创建本地分支
git switch -                        # 切回上一个分支（类似 cd -）
git branch -m 旧名 新名              # 重命名分支
git branch -d 分支名                 # 删除已合并分支
git branch -D 分支名                 # 强制删除未合并分支（慎用）
```

### 4.3 远程仓库管理

```bash
git remote -v                       # 查看远端列表
git remote add upstream 地址         # 添加上游
git remote set-url origin 新地址     # 修改远端地址（如 HTTPS 换 SSH）
git remote remove upstream          # 移除远端
git fetch --all --prune             # 拉取所有远端并清理失效引用
git branch -u origin/分支名          # 为当前分支设置跟踪关系
```

### 4.4 标签（发布版本）

```bash
git tag                             # 列出标签
git tag -a v1.0.0 -m "首个正式版"    # 创建附注标签
git push origin v1.0.0              # 推送单个标签
git push origin --tags              # 推送所有标签
git tag -d v1.0.0                   # 删除本地标签
git push origin --delete v1.0.0     # 删除远程标签
```

---

## 五、撤销与回退

### 5.1 丢弃工作区改动（新版 restore 系列）

```bash
git restore 文件路径                 # 丢弃某文件的未暂存改动（不可恢复！）
git restore .                       # 丢弃所有未暂存改动（慎用）
git restore --staged 文件路径        # 取消暂存（改动保留在工作区）
git restore --source=HEAD~1 文件路径 # 把文件恢复到上一个提交的版本
git clean -fd                       # 删除未跟踪的文件和目录（先用 -nd 预览）
git clean -nd                       # 预览会删掉哪些未跟踪文件
```

### 5.2 修改提交

```bash
# 修补最后一次提交（改漏的文件、改提交信息）——仅限未推送的提交
git add 漏掉的文件
git commit --amend                  # 会打开编辑器改提交信息
git commit --amend --no-edit        # 只补文件，不改提交信息

# 撤销某次历史提交（生成一个"反向提交"，安全，适合已推送的情况）
git revert 提交哈希
```

### 5.3 回退分支（reset，三档力度）

```bash
git reset --soft HEAD~1     # 撤销最近 1 次提交，改动留在暂存区
git reset --mixed HEAD~1    # 撤销提交和暂存，改动留在工作区（默认）
git reset --hard HEAD~1     # 提交、暂存、工作区全部丢弃（危险！）

# 已推送的提交想回退：优先 revert；确实要 reset 后强推：
git push --force-with-lease
```

> ⚠️ `--force-with-lease` 比 `--force` 安全：若远程分支被别人更新过，会拒绝推送，避免覆盖他人提交。**永远不要对共享主分支强推。**

### 5.4 救命命令：reflog

```bash
git reflog                          # 查看 HEAD 的所有移动记录（包括被 reset 掉的提交）
git reset --hard HEAD@{2}           # 回到误操作之前的状态
```

---

## 六、暂存现场 stash

> 改到一半需要切分支（比如紧急同步上游 / 修 bug）时用。

```bash
git stash push -m "描述当前进度"     # 暂存工作区改动（新版写法）
git stash list                      # 查看所有暂存
git stash pop                       # 恢复最近一次暂存并删除记录
git stash apply stash@{1}           # 恢复指定暂存但保留记录
git stash drop stash@{0}            # 删除指定暂存
git stash push -u -m "含新文件"      # -u 连未跟踪的新文件一起暂存
```

---

## 七、常见问题速解

| 问题 | 解决命令 |
|------|----------|
| push 被拒（远程有新提交） | `git pull --rebase && git push` |
| rebase / merge 冲突了 | 编辑冲突文件 → `git add 文件` → `git rebase --continue`（或 `git merge --continue`） |
| 冲突太乱想重来 | `git rebase --abort` 或 `git merge --abort` |
| 提交到了错误的分支 | 在正确分支 `git cherry-pick 提交哈希`，再回错误分支 `git reset --hard HEAD~1`（未推送时） |
| 提交信息写错（未推送） | `git commit --amend` |
| 不小心 add 了不该提交的文件 | `git restore --staged 文件` |
| 忘记切分支，在 main 上改了代码（未提交） | `git switch -c feat/新分支`（改动会跟着带过去） |
| 想看远程有哪些新东西但不合并 | `git fetch` 后 `git log HEAD..origin/main --oneline` |
| 误删分支 / 误 reset | `git reflog` 找到哈希 → `git branch 分支名 哈希` 或 `git reset --hard 哈希` |
| 中文文件名显示乱码 | `git config --global core.quotepath false` |
| .gitignore 对已跟踪文件不生效 | `git rm --cached 文件` 后重新提交 |
| clone 太大仓库太慢 | `git clone --depth 1 地址`（浅克隆；后续可 `git fetch --unshallow` 补全） |

---

## 八、新旧命令对照表

| 老写法 | 新写法（推荐） | 说明 |
|--------|---------------|------|
| `git checkout 分支` | `git switch 分支` | 切分支 |
| `git checkout -b 新分支` | `git switch -c 新分支` | 建并切分支 |
| `git checkout -- 文件` | `git restore 文件` | 丢弃工作区改动 |
| `git reset HEAD 文件` | `git restore --staged 文件` | 取消暂存 |
| `git stash save "msg"` | `git stash push -m "msg"` | 暂存现场 |
| `git push -f` | `git push --force-with-lease` | 更安全的强推 |

> 老命令仍然可用，但新命令语义单一、不易误操作，建议肌肉记忆切换到新版。

---

## 附：两个场景的每日工作流速记

**Fork 开源仓库（有 upstream）：**

```
fetch upstream → switch main → rebase upstream/main → push origin main
→ switch -c feat/xxx → 改代码 → add → commit → push -u origin feat/xxx → 提 PR
```

**自己的项目（无 upstream）：**

```
switch main → pull --rebase → switch -c feat/xxx → 改代码 → add → commit
→ push → 合回 main → push
```
