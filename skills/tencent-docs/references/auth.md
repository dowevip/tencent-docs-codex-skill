# 腾讯文档鉴权（OpenAI 适配）

个人版通常共用同一 Token。通过腾讯文档开放平台的[获取 Token 页面](https://docs.qq.com/scenario/open-claw.html)登录、阅读授权范围并由用户自行获取。原始说明要求 Authorization 请求头，直接使用令牌原值；不要自行添加 Bearer 前缀。

| 服务 | URL |
|---|---|
| tencent-docs | https://docs.qq.com/openapi/mcp |
| slide-mcp | https://docs.qq.com/api/v6/slide/mcp |
| doc-mcp | https://docs.qq.com/api/v6/doc/mcp |
| sheet-mcp | https://docs.qq.com/api/v6/sheet/mcp |
| form-mcp | https://docs.qq.com/api/v6/form/mcp |

在支持私有 MCP 的 ChatGPT 插件界面，使用自定义 Authorization 请求头（若该界面支持），由用户直接填入凭据，不嵌入 ZIP。

在本地 Codex，合并以下配置到 ~/.codex/config.toml，环境变量由启动该 Codex 进程的安全环境提供：

```toml
[mcp_servers.tencent-docs]
url = "https://docs.qq.com/openapi/mcp"
env_http_headers = { Authorization = "TENCENT_DOCS_TOKEN" }

[mcp_servers.slide-mcp]
url = "https://docs.qq.com/api/v6/slide/mcp"
env_http_headers = { Authorization = "TENCENT_DOCS_TOKEN" }

[mcp_servers.doc-mcp]
url = "https://docs.qq.com/api/v6/doc/mcp"
env_http_headers = { Authorization = "TENCENT_DOCS_TOKEN" }

[mcp_servers.sheet-mcp]
url = "https://docs.qq.com/api/v6/sheet/mcp"
env_http_headers = { Authorization = "TENCENT_DOCS_TOKEN" }

[mcp_servers.form-mcp]
url = "https://docs.qq.com/api/v6/form/mcp"
env_http_headers = { Authorization = "TENCENT_DOCS_TOKEN" }


```

不要自动修改配置或读取令牌。用户确认连接后，检查实际发现的工具及 schema，再用最小只读操作验证。ChatGPT Plus 是否开放私有 MCP 连接应以账号界面与官方支持范围为准，无法连接时不绕过；本地 Codex 可使用原生 MCP 配置方案。400006 说明授权失败；请用户自行检查令牌，不索取聊天中的令牌。
