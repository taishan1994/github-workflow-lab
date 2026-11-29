# GitHub Workflow Lab

用于练习和记录真实 GitHub 协作流程的公开仓库：从报告问题，到修改、提交 PR 和合并，再到共同作者与技术问答。

## 从一个真实问题开始

1. 用 Issue 描述现状、期望结果和验收条件。
2. 从 main 创建分支，完成范围清楚的修改。
3. 打开 PR，说明改了什么以及如何验证，使用 `Closes #编号` 关联问题。
4. 根据修改风险决定是否请人审查；验证后合并，保留讨论记录。

```bash
git clone https://github.com/taishan1994/github-workflow-lab.git
cd github-workflow-lab
git switch -c docs/your-change
# 编辑文档后先检查实际差异
git diff
git add README.md
git commit -m "docs: explain a real workflow improvement"
git push -u origin docs/your-change
gh pr create --base main --title "docs: explain a real workflow improvement" --body-file pr-body.md
```

## 共同作者

当两个人实际参与同一项修改时，可在提交说明末尾添加共同作者信息。姓名和邮箱应由共同作者确认，邮箱应关联其 GitHub 账号。

```text
docs: clarify a jointly tested workflow

Co-authored-by: Actual Collaborator <verified-address@example.com>
```

上面是格式示例，不是实际共同作者。不要将不参与工作的人、虚构账号或演示邮箱添加为作者。

## 技术问答

开启 Discussions 后，可在 Q&A 分类中讨论 Git、PR、分支和文档协作问题。提问应包含可复现的情况；回答应解释原因和验证方式。由提问者或维护者判断是否解决，再标记答案。

## 成就与记录

GitHub 成就是平台根据活动授予的附带记录，不是本仓库可以直接发放的证书。条件、计数和更新时间可能变化；实际获得情况以个人主页为准。

本仓库不通过虚构共同作者、垃圾提问或冒用账号制造记录。

## 提交前检查

- 内容是否解决了明确的问题？
- 命令中的路径、分支与文件名是否一致？
- 是否误加入密码、访问令牌、`.env`、浏览器数据或私人文件？
- 提交归属是否准确，共同作者是否真实参与？

本仓库只存放公开流程说明，不同步本机项目、密钥或账号配置。
