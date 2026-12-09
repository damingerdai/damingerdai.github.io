---
title: 将 Git 仓库从 SHA-1 迁移到 SHA-256
date: 2026-12-09 21:30:00
tags:
  - Git
  - GitHub
  - SHA-256
categories:
  - 软件
description: 记录一次 Git 仓库从 SHA-1 到 SHA-256 的迁移过程，以及 Git 和 GitHub 对 SHA-256 的支持情况。
---

最近创建了一个新的 GitHub 仓库，在初始化远程仓库时选择了 SHA-256。不过，本地仓库仍然使用 SHA-1，因此在第一次推送代码时遇到了下面的错误：

```text
fatal: the receiving end does not support this repository's hash algorithm
```

由于这是一个新项目，本地只有三个 commit，迁移成本比较低，所以决定将本地仓库也迁移到 SHA-256，顺便了解一下 Git 对 SHA-256 的支持情况。


## Git 与 SHA-256

Git 从 2005 年诞生以来，默认使用 SHA-1 作为对象的哈希算法。Git 中的 commit、tree、blob 和 tag 都通过对象哈希进行标识。

2017 年，Google 和 CWI 公布了 SHAttered 项目，成功构造出两个内容不同但 SHA-1 哈希值相同的 PDF 文件。虽然 Git 后来引入了针对已知碰撞攻击的检测机制，但向 SHA-256 迁移仍然是长期的发展方向。

Git 对 SHA-256 的支持经历了几个阶段：

- 2020 年 10 月：Git 2.29 引入实验性的 SHA-256 仓库支持。
- 2023 年 8 月：Git 2.42 将 SHA-256 仓库格式移出实验阶段。
- 2024 年 4 月：Git 2.45 引入初步的 SHA-1 和 SHA-256 兼容对象格式支持，但这并不意味着不同格式的仓库已经可以直接互相 push 和 fetch。

从 Git 客户端支持一种新的对象格式，到托管平台和周边工具支持这种格式，中间还有不少工作需要完成。

## GitHub 对 SHA-256 的支持

截至 2026 年 12 月 9 日，我已经实际验证了 GitHub 可以接收 SHA-256 仓库的推送。GitHub 远程仓库使用 SHA-256，而本地仓库使用 SHA-1 时，直接推送会失败。

这次迁移完成后，使用 SSH 正常推送了全部提交，并成功建立了本地 main 分支与 origin/main 的跟踪关系。

需要注意的是，GitHub 能够托管 SHA-256 仓库，并不代表所有第三方 Git 客户端、CI/CD 工具和 GitHub Actions 都已经兼容这种格式。尤其是一些将 commit hash 长度写死为 40 个字符的脚本，需要额外检查。

GitHub 开始公开支持 SHA-256 的具体日期及预览功能的限制，仍应以其官方公告为准。

## SHA-1 和 SHA-256 的区别

SHA-1 和 SHA-256 都是密码学哈希算法，两者最直观的区别是哈希值的长度。

| 对比项 | SHA-1 | SHA-256 |
| --- | --- | --- |
| 哈希长度 | 160 bit | 256 bit |
| 十六进制字符数 | 40 | 64 |
| 二进制大小 | 20 字节 | 32 字节 |
| 理想情况下的碰撞安全强度 | 80 bit | 128 bit |
| 实用碰撞攻击 | 已存在 | 尚无已知实用攻击 |
| Git 工具链兼容性 | 成熟 | 需要视工具而定 |

SHA-256 有更大的哈希空间和更强的抗碰撞能力，相应的对象标识和索引也会占用更多空间。对于普通项目，我更关心的是工具链兼容性，而不是这部分存储开销。

Git 的 commit hash 不只是对源代码进行哈希计算。一个 commit 对象还包含 tree hash、父提交的 hash、作者、提交者、时间和提交信息等内容。因此，迁移哈希算法后，原有的 commit hash 都会发生变化。

## 迁移本地 Git 仓库

Git 没有一个简单的命令可以直接修改现有仓库的对象格式。我采用的是 `git fast-export` 和 `git fast-import`，将提交历史导出，再导入一个新的 SHA-256 仓库。

以下操作针对普通的单工作区仓库，假设当前分支为 `main`，远程 SHA-256 仓库为空，且没有复杂的 submodule 或特殊引用。

### 检查仓库状态

```bash
git rev-parse --show-object-format
git status
```

原仓库返回 `sha1`。迁移之前，先提交需要保留的修改，确保工作区干净。

### 导出提交历史

```bash
git fast-export --all --signed-tags=strip > ../git-history.export
git remote get-url origin > ../git-origin.txt
```

`--all` 用于导出引用可达的历史，`--signed-tags=strip` 会移除签名标签的签名。原有签名不能在对象哈希改变后继续有效。

导出文件放在项目目录之外，避免后续误提交。

### 备份原有仓库

```bash
mv .git ../git-sha1-backup.git
```

这里没有直接删除 `.git`，而是保留了一份完整备份。如果迁移出现问题，还可以恢复原来的仓库。执行前应确认备份路径不存在。

### 创建 SHA-256 仓库

```bash
git init --object-format=sha256 -b main
git rev-parse --show-object-format
```

此时应该返回：

```text
sha256
```

### 导入提交历史

```bash
git fast-import < ../git-history.export
git reset --mixed HEAD
```

使用 `--mixed` 是为了重新同步 Git 索引，同时不覆盖工作区文件。

### 检查迁移结果

```bash
git status
git log --oneline
git fsck --full
git branch -a
git tag
```

这次迁移前后的提交记录如下：

| SHA-1 | SHA-256 |
| --- | --- |
| `4c5451f` | `211196e` |
| `e83885a` | `dd201e7` |
| `27f4615` | `8300ae7` |

三个 commit 的顺序、提交信息、作者和提交时间都保持一致，只有对象哈希发生了变化。

还可以比较迁移前后的提交数量：

```bash
git --git-dir=../git-sha1-backup.git rev-list --all --count
git rev-list --all --count
```

如果需要进一步验证代码内容，可以将两个仓库的快照分别解压到临时目录进行比较：

```bash
old_dir=$(mktemp -d)
new_dir=$(mktemp -d)

git --git-dir=../git-sha1-backup.git archive main | tar -xf - -C "$old_dir"
git archive main | tar -xf - -C "$new_dir"

diff -r "$old_dir" "$new_dir"
```

没有差异输出，说明两个导出的文件快照内容一致。这不能代替对全部历史、文件模式和特殊对象的验证。

### 推送到 GitHub

```bash
git remote add origin "$(cat ../git-origin.txt)"
git push -u origin main
```

这次推送成功了，GitHub 正常创建了远程 main 分支：

```text
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

如果还有需要发布的其他分支和标签，可以检查后分别推送。

## 迁移失败如何回滚

因为之前保留了原来的 `.git` 目录，所以回滚比较简单：

```bash
mv .git ../git-sha256-failed.git
mv ../git-sha1-backup.git .git

git status
git rev-parse --show-object-format
```

这只会恢复本地仓库，不会改变 GitHub 上远程仓库的哈希算法。如果迁移后已经产生新的提交，需要先保存这些提交，再进行回滚。

## 迁移需要注意什么

`git fast-export` 和 `git fast-import` 可以迁移普通的提交历史，但并不是对整个 `.git` 目录进行无损转换。

原来的 commit hash 会发生变化，签名无法原样保留，本地 Git 配置、hooks、reflog 等也不会自动迁移。对于包含 submodule、特殊引用或复杂分支结构的仓库，还需要额外处理和验证。

如果旧 commit hash 已经被其他项目、部署脚本或发布流程引用，这些引用也需要考虑如何更新。

## 直接创建 SHA-256 仓库

如果是尚未初始化的新项目，可以直接指定对象格式：

```bash
git init --object-format=sha256 -b main
```

也可以将 SHA-256 设置为新建本地仓库的默认格式：

```bash
git config --global init.defaultObjectFormat sha256
```

不过，我暂时不打算修改全局配置，还是根据具体项目和远程仓库的支持情况来选择比较合适。

## 总结

这次迁移的主要原因其实很简单：这是一个新仓库，只有三个 commit，没有多少历史包袱，正好可以尝试一下 SHA-256。

对于已经维护多年的项目，我暂时没有主动迁移的打算。改变所有 commit hash 带来的影响，可能远大于迁移本身的工作量。现阶段，新项目可以尝试 SHA-256，已有项目则没有必要急着迁移。

## 参考资料

- [Git 2.29 released](https://github.blog/open-source/git/git-2-29-released/)
- [Git 2.42 Release Notes](https://git.kernel.org/pub/scm/git/git.git/tree/Documentation/RelNotes/2.42.0.txt?h=v2.42.0)
- [Highlights from Git 2.45](https://github.blog/open-source/git/highlights-from-git-2-45/)
- [Git Hash Function Transition](https://git-scm.com/docs/hash-function-transition)
- [git-fast-export](https://git-scm.com/docs/git-fast-export)
- [git-fast-import](https://git-scm.com/docs/git-fast-import)
- [SHA-256 Git repositories are now in public preview](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/)
