# 琉影 × Antigravity 协作协议

本仓库是琉影（用户的 AI 助手）与 Google Antigravity Remote Agents 的联合工作区。

## 分工

- **琉影**：拆任务、写 issue、盯进度、验收 PR、向用户汇报。
- **Antigravity（Remote Agents，云端）**：领 issue，在云端写代码、跑测试、提 PR。电脑关机也能跑。
- **用户**：发起任务、拍板、最终确认。

## 流程

1. 琉影把任务写成 GitHub issue（目标、范围、验收标准、禁止事项）。
2. 用户在 antigravity.google.com 的 Remote 模式挂载本仓库，发起任务让 Antigravity 处理指定 issue（或用 Automations 定时领活）。
3. Antigravity 在独立分支开发，完成后提 PR，并在 PR 描述里写清改了什么、怎么验证。
4. 琉影验收 PR（看 diff、跑检查），通过后合并并向用户汇报；不通过就在 PR 里留言要求修改。

## 规则

- 一个 issue 一个分支，一个 PR 只解决一个 issue。
- 不直接往 main 推代码（协议文件等文档除外）。
- 不写入任何个人信息、账号、密钥；密钥走各平台的安全存储。
- 任务状态以 issue/PR 为准，协作空间看板同步镜像。
