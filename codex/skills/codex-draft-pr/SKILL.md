---
name: codex-draft-pr
description: 用于 GitHub 仓库的每轮文件修改、回退、草稿 PR 更新、转正式评审及用户合并后的本地同步。纯咨询和只读审查不发布。
---

# Codex 的 GitHub 任务流程

每个独立任务一个分支和一个 PR。每次恢复会话都以 Git 和 GitHub 实况为准。遵守项目指令、当前用户授权和工具权限。以下 gh 命令可用等价 GitHub 连接器操作替代。涉及多个仓库时分别确认目标。

## 动手前

- 读取项目 AGENTS.md，检查 git status -sb、git diff、git diff --cached、git remote -v、git worktree list --porcelain。记录起始分支和用户已有改动。避免输出凭据。保护论文、根配置、CI 和忽略规则等任务范围外文件。
- 确认目标仓库、可写远端和基线。优先使用关联 PR 的 base 或用户指定分支，否则查 gh repo view --json defaultBranchRef。fetch 基线，以下 BASE 代表远端跟踪引用。核对 gh pr list --state all --head 分支名 的仓库、作者、状态、目标及提交，避免串用其他任务或已合并的分支。fork 要区分推送仓库与 PR 目标。目标不清先问。
- 已有专属分支直接复用。新任务从最新 BASE 用 git switch --no-track -c codex/短任务名 BASE 建分支。Codex 已分配且确认属于本任务的 detached HEAD 可从 HEAD 建分支。禁止直接修改默认或共享分支。若存在无关改动或并行任务，优先使用独立 worktree，遵循 Codex 桌面端路径与关联要求。需要用户未提交内容且无法隔离时先问。不要自动 stash、清理或重置。
- 对已正式送审的同一任务追加修改时，先将原 PR 转回草稿并验证。已合并后新增工作另建分支和 PR。

## 首轮及每轮修改

1. 每轮有实际差异都至少做一次独立提交，独立改动可拆分。运行适用测试，检查 git diff --check。只暂存本次路径或片段，检查 git diff --cached 和待推送的全部提交，排除凭据、产物、用户改动和无关历史。有其他暂存内容时隔离提交，不能安全分离就停下说明。提交标题写明类型、范围和变化，正文记录原因、验证及未解决问题。禁止空提交、覆盖历史和强推。
2. 首次 git push -u REMOTE HEAD:BRANCH，后续明确推送同一目标。首个有效提交立即查重并用 gh pr create --draft --repo OWNER/REPO --base BASE_NAME --head BRANCH --title TITLE --body-file FILE 创建草稿。fork 指明头分支所有者。正文写目的、范围、验证和风险。遵循模板。能用 attach_pull_request 时关联到当前 Codex 对话。
3. 后续推送沿用原 PR，以 GitHub Commits 作为逐轮日志，更新正文中的验证与范围，保留人工内容。回退按用户指定路径或片段操作，先核对 merge-base 与最新基线差异，避免引入上游无关变化，另做 revert 提交。无变化不提交。
4. 用 gh pr view 核对 URL、isDraft、baseRefName、headRefOid 与本地 HEAD。每轮返回链接、短 SHA、改动与测试结果。测试失败保留草稿并说明。网络或权限异常先核实现状再重试，避免重复创建。若仍失败，明确哪些提交仅在本地、哪些步骤未完成，下轮优先补齐。

## 正式评审

仅用户明确要求送审时执行。重新 fetch，检查 git diff BASE...HEAD、提交列表、工作区、测试和 CI。存在未解决失败或范围问题时说明并保留草稿。完善标题和正文，去掉 WIP，使用 gh pr ready NUMBER 将同一 PR 转正式，复查状态并给出链接及待完成检查。由用户在 GitHub 合并，不开启自动合并。提示合并后回复“已合并”。

## 合并后

收到合并通知或同步请求，按原仓库和 PR 编号查询 state、mergedAt、baseRefName、mergeCommit，必须确认 MERGED。fetch 最新目标分支并确认包含合并结果，兼容 squash。找到实际检出基线的 worktree，在该目录操作。若无且当前为干净的本任务普通检出，可切回基线，缺失时从远端创建跟踪分支。不得切走其他任务或占用别的 worktree 的分支。
检查目标工作区干净、无未完成 Git 操作且本地基线是远端基线祖先，再 git merge --ff-only BASE。分叉、领先、脏工作区或无法定位主检出时保留现场并说明。核对 HEAD 与远端跟踪 SHA 一致，报告路径、分支、最新提交及状态。保留任务分支和 worktree，除非用户要求清理。
