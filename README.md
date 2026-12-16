# Great Skills

这里收录了四个技能。你可以筛选不与现有 PR 重复的贡献选题。也可以从路由或函数出发，梳理调用链并绘制流程图，或对照指定版本的原文翻译技术文档、校订术语。

| 技能 | 输入 | 输出 |
| --- | --- | --- |
| [write-call-chain](skills/write-call-chain/SKILL.md) | 功能、路由或入口函数 | 中文调用树、带层级编号的主流程 |
| [draw-call-chain](skills/draw-call-chain/SKILL.md) | 编号笔记或 Mermaid 大纲 | 离线 HTML、可嵌入 Markdown 的 SVG |
| [technical-doc-translation](skills/technical-doc-translation/SKILL.md) | 技术文档或已有译文、目标语言、参考版本（可选） | 术语统一、保留代码和链接结构的译文或校订稿 |
| [find-target-pr](skills/find-target-pr/SKILL.md) | 目标仓库、数量、链路（可选） | PR 选题、查重证据和八维质量评价（1–10 分） |

## 安装

克隆仓库后，按需将 `skills/` 下的技能目录完整复制到用户目录的 `.agents/skills/` 下，保留配套示例。已有同名技能时先备份。

```sh
git clone https://github.com/rangeegnar/Great-skills.git
```

## 在项目里使用

### 梳理调用链并绘图

写笔记时请显式输入 `@write-call-chain`。例如，在有流式响应接口的项目中：

```text
@write-call-chain 从 POST /threads/{thread_id}/runs/stream 开始追读。
谁启动后台任务？谁消费结束信号？用户审批后是继续当前 run，还是发起新请求？
```

再把笔记交给绘图技能，也可以直接提供自己的编号笔记：

```text
@draw-call-chain 把上面的主流程画成 flow.html 和 flow.svg。
保留编号，把后台任务和响应迭代器分开，标明数据交接点。
```

在同目录的 Markdown 中插入 `![调用链](./flow.svg)`。

### 翻译与校订技术文档

```text
@technical-doc-translation 把 docs/deployment.md 翻译成中文，另存为 docs/zh/deployment.md。
保留命令、配置键和 API 路径，检查新目录下的相对链接是否有效。
```

```text
@technical-doc-translation 对照当前提交的英文原文，校订 docs/zh/ 下的译文。
重点核对超时和重试条件，统一 checkpoint 和 checkpointer 的写法，保留已有的中文补充。
```

## 调用链示例

- [OpenSandbox 创建沙箱：调用树与主流程](skills/write-call-chain/references/opensandbox-create.md)
- Gateway SSE：[调用链笔记](skills/write-call-chain/references/gateway-sse.md) · [绘图输入](skills/draw-call-chain/references/gateway-sse-input.md) · [HTML 示例](skills/draw-call-chain/assets/gateway-sse-example.html)（下载后用浏览器打开）
