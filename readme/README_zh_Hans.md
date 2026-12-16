# AnySearch n8n 官方节点（`@anysearch/n8n-nodes-anysearch`）

[English](../README.md)

[AnySearch](https://www.anysearch.com) 面向 [n8n](https://n8n.io) 的官方集成节点，基于 AnySearch REST API 提供通用网页搜索、动态垂类能力发现与垂类检索、1–5 并发批量搜索以及公开网页正文提取能力，并原生支持作为 Tool 挂载至 n8n **AI Agent** 工作流（`usableAsTool: true`）。

## 安装方式

### 在 n8n 界面中安装

1. 打开 **Settings → Community Nodes**，点击 **Install**。
2. 输入包名 `@anysearch/n8n-nodes-anysearch` 并确认安装。
3. 按提示重启 n8n（Queue 模式下请在所有 Worker 安装相同版本）。

### 使用 npm 安装（自托管）

```bash
mkdir -p ~/.n8n/nodes
cd ~/.n8n/nodes
npm install @anysearch/n8n-nodes-anysearch
```

安装完成后重启 n8n 即可加载节点。

## 凭据配置（可选）

**AnySearch API** 凭据为可选项：

- **匿名免费额度**：不配置凭据，或在凭据中将 **API Key** 留空，即可使用基于 IP 的每日免费匿名额度。
- **API Key 鉴权**：前往 [AnySearch 控制台](https://www.anysearch.com/console/api-keys) 创建密钥并填入 **AnySearch API** 凭据，请求将携带 `Authorization: Bearer <API_KEY>`。保存凭据时的连通性测试调用 `GET /v1/domains`，不消耗搜索配额。

当显式填写的密钥无效、过期或被禁用时，节点会直接报错，不会静默回退到匿名配额。

## 支持的资源与操作

| 资源与操作                        | 对应 REST 接口                   | 输出说明                                                                                                           |
| --------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Search → Search**               | `POST /v1/search`                | 默认每条搜索结果输出为独立 Item；关闭 **Simplify** 则输出包含 `request_id`、`results`、`metadata` 的单条完整响应。 |
| **Search → Batch Search**         | 1–5 路并发 `POST /v1/search`     | 按输入顺序逐条返回结果或错误，保留 `query_index` 与 Item 配对关系。                                                |
| **Extract → Extract Content**     | `POST /v1/extract`               | 返回目标 `url`、网页 `title`、清洗后的 `content`（上限 50,000 字符）及 `request_id`。                              |
| **Capability → List All Domains** | `GET /v1/domains`                | 动态列出全部能力领域与子领域数量（不消耗搜索配额）。                                                               |
| **Capability → Get Sub-Domains**  | `GET /v1/sub-domains?domain=...` | 动态查询所选领域的实时 `sub_domain` 标签、`required` 必填标记及参数说明（不消耗搜索配额）。                        |

## 开箱即用工作流示例

| 示例文件                                                                 | 场景说明                                                                                          | 运行要求                                             |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| [搜索 → 提取正文 → 生成调研报告](../examples/search-extract-report.json) | 输入调研主题，检索高相关网页并提取全文，交由大模型生成带引用链接的结构化报告                      | 任意 OpenAI 兼容模型凭据；AnySearch API Key 可选     |
| [AI Agent 实时联网搜索助手](../examples/ai-agent-realtime-search.json)   | 将 AnySearch 搜索与网页正文提取作为 Tool 挂载到 n8n **AI Agent** 节点，支持实时联网检索与引用回答 | 支持 Tool Calling 的模型凭据；AnySearch API Key 可选 |

在 n8n 画布中选择 **Workflows → Import from File** 即可导入运行，详见 [示例导入指南](../examples/README.md)。

## 隐私与支持

- 隐私说明详见 [PRIVACY.md](../PRIVACY.md) 及 [AnySearch 隐私政策](https://www.anysearch.com/legal?type=privacy)。
- [npm 包主页](https://www.npmjs.com/package/@anysearch/n8n-nodes-anysearch) · [官方文档](https://www.anysearch.com/docs) · [源码仓库](https://github.com/anysearch-team/n8n-nodes-anysearch)
- 维护团队：`anysearch-team` · 联系邮箱：`service@anysearch.com`

节点代码采用 [MIT 许可证](../LICENSE.md) 开源。AnySearch 名称与品牌标识归 AnySearch Team 所有。
