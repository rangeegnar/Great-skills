# Greate Skills

从一条路由或一个函数出发，先把源码里的执行顺序写清楚，再画成能对照编号阅读的流程图。

| 技能 | 输入 | 输出 |
| --- | --- | --- |
| [write-call-chain](skills/write-call-chain/SKILL.md) | 功能、路由或入口函数 | 中文调用树、带层级编号的主流程 |
| [draw-call-chain](skills/draw-call-chain/SKILL.md) | 编号笔记或 Mermaid 大纲 | 离线 HTML、可嵌入 Markdown 的 SVG |

## 安装

克隆仓库后，将 `skills/` 下的两个目录完整复制到用户目录的 `.agents/skills/` 下，保留配套示例。已有同名技能时先备份。

```sh
git clone https://github.com/rangeegnar/call-chain-skills.git
```

## 在项目里使用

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

## 示例

- [OpenSandbox 创建沙箱：调用树与主流程](skills/write-call-chain/references/opensandbox-create.md)
- Gateway SSE：[调用链笔记](skills/write-call-chain/references/gateway-sse.md) · [绘图输入](skills/draw-call-chain/references/gateway-sse-input.md) · [HTML 示例](skills/draw-call-chain/assets/gateway-sse-example.html)（下载后用浏览器打开）
