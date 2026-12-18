# 腾讯文档 Codex Skill（兼容版）

基于腾讯文档团队 SkillHub v1.0.42 工作流的非官方 OpenAI / Codex 兼容适配，支持腾讯文档的五个 MCP 服务。

## 支持能力

- 搜索、读取和管理腾讯文档
- Word 文档、Excel 表格、PPT 幻灯片和收集表
- 智能文档、智能表格、知识库及思维导图

## Codex 安装

克隆本仓库，并将 `skills/tencent-docs` 复制到用户级 Skill 目录。

```bash
git clone https://github.com/dowevip/tencent-docs-codex-skill.git
mkdir -p ~/.codex/skills
cp -R tencent-docs-codex-skill/skills/tencent-docs ~/.codex/skills/
```

如已安装同名 Skill，请先备份。将 [鉴权说明](skills/tencent-docs/references/auth.md) 中的五个 MCP 配置合并到 `~/.codex/config.toml`，通过安全的环境变量 `TENCENT_DOCS_TOKEN` 提供自己的 Token。重新启动 Codex。

使用腾讯文档官方[授权页面](https://docs.qq.com/scenario/open-claw.html) 获取 Token。

## ChatGPT 插件

仓库包含插件清单及 MCP 配置，可在支持自定义插件和 MCP 凭据的 OpenAI 客户端中使用。五个服务均需使用本人授权的腾讯文档 Token。

## 调用示例

安装 Skill 并连接 MCP 后，可以直接使用自然语言，明确操作目标是腾讯文档即可。例如：

- 帮我查看腾讯文档里最近浏览的五份文件。
- 在腾讯文档里搜索「项目进度」相关文件。
- 帮我阅读腾讯文档中的项目周报，并总结重点。
- 在腾讯文档里创建一份会议纪要。
- 在腾讯文档里新建一张项目排期表。
- 帮我把这份报告制作成腾讯文档的 PPT。

也可以通过 Skill 名称显式调用（适用于支持该调用方式的 Codex 客户端）：

```text
$tencent-docs 获取我最近查看的五份腾讯文档。
```

## 安全与来源

MCP 请求发送至腾讯文档官方服务。仓库不包含账户 Token 或个人文档；辅助脚本需要审查并经用户明确同意后运行。

本项目是私人兼容适配，非腾讯或 OpenAI 官方发布。原版工作流、参考资料与辅助脚本的权利归其各自权利人所有。随附安装包没有提供明确的开源许可，本仓库不另行授予第三方材料的许可。
