# pi-sub2api 中文说明

[English README](README.md)

让 [Pi coding agent](https://pi.dev) 使用 [sub2api](https://github.com/Wei-Shaw/sub2api) 网关。

sub2api 用一个 API key 代理多个上游账号。这个扩展在 pi 启动时拉取网关的模型列表，把可对话的模型注册成 `sub2api` provider，于是 `--model sub2api/...` 和 `/models` 直接可用。

除了接入模型，它还做两件事：按模型选择线路协议（见「协议」）；提供 `/usage` 查看网关自己的余额和费用统计，因为网关不返回单价，pi 无法自行估算。

## 安装

```bash
pi install npm:pi-sub2api
```

只试用一次、不安装：

```bash
pi -e npm:pi-sub2api
```

本 fork（含默认上下文窗口配置）也可以从 git 安装：

```bash
pi install git:github.com/barwe/pi-sub2api
```

## 配置

所有配置放在 `~/.pi/agent/auth.json` 的 `sub2api` 条目下：

```json
{
  "sub2api": {
    "type": "api_key",
    "key": "sk-...",
    "env": {
      "SUB2API_BASE_URL": "https://你的网关地址",
      "SUB2API_DEFAULT_CONTEXT_WINDOW": "1000000"
    }
  }
}
```

```bash
chmod 600 ~/.pi/agent/auth.json
```

- `key`：sub2api 后台生成的 API key。
- `env.SUB2API_BASE_URL`：网关地址，结尾不要带 `/v1`；默认 `http://localhost:8080`。
- `env.SUB2API_PROTOCOL`：可选，一般不用填。把所有模型固定到一种线路协议，见「协议」。
- `env.SUB2API_DEFAULT_CONTEXT_WINDOW`：可选，正整数。没有专门规则的模型统一用这个上下文窗口；不填时未知 Claude 模型按 200000、其他按 400000。

单个模型的实际窗口不同，写在 pi 的 `~/.pi/agent/models.json` 里：

```json
{
  "providers": {
    "sub2api": {
      "modelOverrides": {
        "某个低窗口模型": { "contextWindow": 128000 }
      }
    }
  }
}
```

`modelOverrides` 在扩展注册模型之后应用，优先级最高。

环境变量 `SUB2API_KEY`、`SUB2API_BASE_URL`、`SUB2API_PROTOCOL`、`SUB2API_DEFAULT_CONTEXT_WINDOW` 可作兜底，但没有 `auth.json` 时才会用到。

## 协议

sub2api 按 key 所属账号的平台转发，不看请求路径。Anthropic 账号原生走 `/v1/messages`，OpenAI 账号原生走 `/v1/chat/completions`；走非原生路径会多一次转换。

一般不用配置。默认按模型 id 判断：

| 模型 id | pi 的 api | 端点 |
| --- | --- | --- |
| `claude-*` | `anthropic-messages` | `POST {BASE}/v1/messages` |
| 其他 | `openai-completions` | `POST {BASE}/v1/chat/completions` |

`SUB2API_PROTOCOL` 可强制覆盖：

| 值 | 效果 |
| --- | --- |
| 不填或 `auto` | 按上表逐模型判断 |
| `anthropic-messages` | 全部走 `/v1/messages` |
| `openai-completions` | 全部走 `/v1/chat/completions` |
| `openai-responses` | 全部走 `/v1/responses` |

强制只改端点，不改每个模型自己的上下文和输出上限。`openai-responses` 是网关原生路径，GPT-5 系列可保留跨轮推理；一般用法保持默认即可。

启动时 `pi --list-models` 会打印每个模型落在哪个协议：

```bash
pi --list-models
```

```
[sub2api] registered 2 model(s) — anthropic-messages: claude-opus-4-7 | openai-completions: gpt-5.5
```

## 使用

```bash
pi --list-models                          # 模型出现在 sub2api provider 下
pi --provider sub2api --model gpt-5.5
pi --provider sub2api --model claude-opus-4-7
```

交互会话里用 `/usage` 查看余额和费用。

## 注意

- 网关的模型列表不带上下文和输出上限，扩展按模型 id 查表：Claude 各代对齐 pi 内置值，其他模型默认 400000/128000。用 `SUB2API_DEFAULT_CONTEXT_WINDOW` 改默认窗口，单个模型用 models.json 覆盖。
- 输出上限故意保守：少给只会让回复变短，多给会被上游直接 400。
- 嵌入模型和图像生成模型会被过滤，只注册可对话模型。
- pi 里这个 provider 的单价设为 0，费用以 `/usage` 的网关统计为准。

## 开发

```bash
npm install
npm run check          # tsc --noEmit
npm run pack:dry-run   # 查看会打包哪些文件
```

没有构建步骤，也没有测试套件；`src/index.ts` 是唯一入口，pi 用 jiti 直接加载 TypeScript。

## 许可证

MIT
