# 提交归属检查表

这份文档用于复核 Git 提交记录与 GitHub 账号归属，配合仓库中的技术问答练习使用。

## 提交前

- 确认修改对应的真实内容，避免把无关文件提交进来。
- 用 `git diff --cached` 检查暂存区。
- 核对 `git config user.name` 和 `git config user.email`。
- 共同作者使用本人确认的 GitHub 关联邮箱或 noreply 邮箱。
- 在说明正文后留一个空行，再添加 `Co-authored-by: Name <email>`。

## 提交后

```bash
git show -s --format=fuller HEAD
git show -s --format=%B HEAD
git log -1 --format=%B | git interpret-trailers --parse
```

本地命令只能确认提交对象中的元数据。推送后还要打开 GitHub commit 页面，核对账号链接。

## 检查推送目标

```bash
git remote -v
git branch --show-current
git status --short
```

推送前核对远端地址和当前分支，避免把练习提交推到其他项目。上述命令不会打印访问令牌，但分享输出前仍应检查远端 URL 是否含有凭据。

## 合并后

检查默认分支保留的最终提交，尤其是 squash 合并后的提交说明。不要仅凭 PR 标题、评论或分支提交就认定作者归属已生效。

## 参考

- [GitHub：多作者提交](https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors)
- [GitHub：提交邮箱](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)
