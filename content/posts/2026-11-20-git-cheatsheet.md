+++
title = 'Git 日常操作备忘录'
date = 2026-11-20T15:00:00+08:00
draft = false
tags = ['Git', '工具', '备忘']
description = '整理日常开发中最高频的 Git 命令与几个救命技巧：改提交、暂存现场、撤销操作。'
+++

Git 命令太多，真正每天用的就那十几条。这篇备忘录只记高频操作和几个关键时刻能救命的技巧。

## 日常三板斧

```bash
git status                  # 先看一眼现状
git add -p                  # 逐块确认要提交的改动
git commit -m "feat: 描述"   # 提交
```

`git add -p` 值得强烈推荐：它会逐块询问你是否暂存，强迫你在提交前 review 一遍自己的改动，能拦下很多手滑。

## 改最后一个提交

提交信息写错了，或者漏了一个文件：

```bash
git add 漏掉的文件
git commit --amend --no-edit
```

> 注意：amend 会改写提交历史，**已经 push 到共享分支的提交不要 amend**。

## 临时保存现场

改到一半需要切分支修 bug：

```bash
git stash push -m "写到一半的功能"
git switch hotfix-branch
# ...修完回来
git switch -
git stash pop
```

## 撤销的艺术

| 场景 | 命令 |
|------|------|
| 撤销工作区某文件的修改 | `git restore 文件` |
| 把文件移出暂存区 | `git restore --staged 文件` |
| 撤销某次提交（生成反向提交） | `git revert <commit>` |
| 找回"删掉"的提交 | `git reflog` |

`git reflog` 是最后的后悔药：它记录了 HEAD 的所有移动轨迹，误操作 reset 之后几乎都能从这里找回来。

## 小结

- 高频命令形成肌肉记忆，低频命令记在备忘录里
- 改写历史的操作（amend / rebase / reset）只用于未共享的提交
- 遇到事故先别慌，`reflog` 里大概率有救