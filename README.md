# 国内接入大模型 API 配置手册

Cursor、Claude Code、Chatbox 这类客户端默认连官方端点。国内用起来通常卡在两处：没有外币卡，直连延迟高。把端点换成一个兼容协议的网关就能用，改的只是 `Base URL` 和 `Key` 两个值。

本仓库记录三种协议的可复制配置、常见报错对照，以及怎么看懂三项计价。

> 示例网关：`https://tokenapix.com`（OpenAI / Claude / Gemini 三协议同一 Key，人民币计价，支付宝到账）

---

## 1. 三种协议的最小可用请求

### OpenAI 协议

```bash
curl -sS https://tokenapix.com/v1/chat/completions \
  -H "Authorization: Bearer sk-xxx" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash-1017","messages":[{"role":"user","content":"hi"}]}'
```

### Claude / Anthropic 协议

```bash
curl -sS https://tokenapix.com/v1/messages \
  -H "x-api-key: sk-xxx" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-opus-4.5","max_tokens":64,"messages":[{"role":"user","content":"hi"}]}'
```

### Gemini 协议

```bash
curl -sS "https://tokenapix.com/v1beta/models/gemini-3-5-flash-lite:generateContent" \
  -H "x-goog-api-key: sk-xxx" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"hi"}]}]}'
```

三条都返回 200，说明账号、Key、路径、协议四样全对。

---

## 2. Cursor

`Settings → Models`：

1. 关掉 OpenAI 官方 Key 的默认项，选自定义 / Override。
2. Base URL 填 `https://tokenapix.com/v1`。
3. API Key 填 `sk-...`。
4. 模型名手动加，例如 `deepseek-v4.1-flash-1017`、`gemini-3-5-flash-lite`。

报 404「页面不存在」就把 Base URL 的 `/v1` 去掉再试一次——不同版本拼接方式不一样。

---

## 3. Claude Code

```bash
export ANTHROPIC_BASE_URL="https://tokenapix.com"
export ANTHROPIC_AUTH_TOKEN="sk-xxx"
export ANTHROPIC_MODEL="claude-opus-4.5"
export ANTHROPIC_SMALL_FAST_MODEL="gemini-3-5-flash-lite"
```

注意：这里的 Base URL **不带** `/v1`，Claude Code 会自己拼 `/v1/messages`。

PowderShell：

```powershell
$env:ANTHROPIC_BASE_URL="https://tokenapix.com"
$env:ANTHROPIC_AUTH_TOKEN="sk-xxx"
```

如果同时存在 `ANTHROPIC_API_KEY`，删掉它——两者冲突时会一直 401。

---

## 4. 报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| 401 无效的令牌 | Key 没复制全 / 被禁用 | 控制台「API 密钥」看状态，重新复制 |
| 404 model not found | 模型 id 写错 | 用「模型广场」里的确切 id，点号和连字符都要对 |
| 404 页面不存在 | Base URL 多了或少了 `/v1` | 两种都试一次 |
| 429 | 并发或速率超限 | 降并发重试；持续 429 需要提额度 |
| 余额不足 | 余额为 0 | 充值后立即生效，不需重启客户端 |
| 200 但内容为空 | `max_tokens` 太小 / 推理模型把额度烧在思考上 | 调大 `max_tokens` |

---

## 5. 三项计价怎么算

账单 = 未命中输入 × 输入价 + 命中缓存 × 缓存价 + 输出 × 输出价，单位都是元/百万 Token。

举例（deepseek-v4.1-flash-1017，输入 0.450、输出 3.92、缓存 0.005）：

```
未命中输入  2000 × 0.450 / 1e6 = 0.000900
命中缓存   18000 × 0.005 / 1e6 = 0.000090
输出        2000 × 3.92  / 1e6 = 0.007840
合计                          = 0.008830
```

长文档、长代码库场景，缓存命中能省一个数量级；只看输入价会被误导，输出价通常才是大头。

全量 108 款模型价格：<https://tokenapix.com/guides/model-price-list.html>

---

## 6. 相关文档

- [Cursor 接入步骤](https://tokenapix.com/guides/cursor-cn.html)
- [Claude Code 配置](https://tokenapix.com/guides/claude-code-cn.html)
- [Gemini /v1beta 用法](https://tokenapix.com/guides/gemini-api-cn.html)
- [错误码对照](https://tokenapix.com/guides/error-codes.html)
- [中转站怎么选](https://tokenapix.com/guides/api-relay-how-to-choose.html)
- [价格总表（108 款）](https://tokenapix.com/guides/model-price-list.html)

## License

MIT
