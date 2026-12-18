# 运营后台广告位与发送事件

`configure-campaign-operations` 是一个 Codex Skill，用于配置和核对活动广告位、Push 和 WhatsApp 定时事件。它先确认要操作的项目，再说明各项目还需要哪些信息、素材和名单，以及后台接受的格式。保存后会给出一张含后台编号和排期的 Markdown 核对表。

## 安装

1. 下载此仓库并解压，或使用 Git 克隆。
2. 将 `skills/configure-campaign-operations` 整个文件夹复制到 `~/.agents/skills/`，保留 `SKILL.md` 和 `references/`。如果只在一个项目使用，则复制到项目的 `.agents/skills/`。[Codex 技能安装说明](https://developers.openai.com/api/reference/cli)
3. 在 Codex 中调用 `$configure-campaign-operations`。配置需要团队已有的运营后台访问权限和可用的浏览器控制或连接器。

## 调用示例

> 用 $configure-campaign-operations 帮我配置首页高低版本 Banner 和 WhatsApp 定时事件。已有活动链接和创意图，请先告诉我还需要提供哪些配置和名单。
