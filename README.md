# opencode-commands

OpenCode 的两个自定义命令：`/startpoint`（首次 Build 后初始化项目规范并建立项目起点文档）和 `/checkpoint`（检查并保存当前项目进度）。

## 文件

- `startpoint.md` / `checkpoint.md`：OpenCode 原版，放在 `~/.config/opencode/commands/` 下直接用。
- `dsh/startpoint/SKILL.md`、`dsh/checkpoint/SKILL.md`：DSH 适配版，放在 `~/.dsh/skills/` 下（目录名与 skill 名一致），退出重进 DSH、开新会话后可用。
- `pi/prompts/startpoint.md`、`pi/prompts/checkpoint.md`：Pi 适配版（prompt template），放在 `~/.pi/agent/prompts/` 下，在 Pi 里跑 `/reload` 后可用。

## 注意

- 两个命令都不自动提交 Git、不自动推送；提交和推送都要用户确认。
- 不要把 API Key、密码、令牌写进任何文档。
