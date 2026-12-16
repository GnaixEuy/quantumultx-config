# Siri LLM (Quantumult X)

将国行 iOS（Apple Intelligence 默认接入通义千问）中的 **Siri 通用问答/画图**、**写作工具「撰写」**、**相机「视觉智能（识图）」**拦截到 Quantumult X 本地脚本，改由你自己配置的大模型 API 回答（支持 Grok / Claude / GPT / Gemini / DeepSeek，以及 OpenAI 兼容、OpenAI Responses、Claude、Azure 格式中转，最多可添加 20 个自定义服务商），无需自建服务器。

## 上游信息

- 原作者：`baby`
- 上游仓库：<https://github.com/githubdulong/Script/tree/master/BabyBackup/siri-llm>
- 同步版本：`v1.6.2`
- 同步提交：`e4f002ae48fc294ad190370ae8eb2d819dad1d7e`
- 协议：MIT（内嵌 `@nsnanocat/util` 2.7.5，Apache-2.0，见 `LICENSE`、`NOTICE` 与 `licenses/NSNanoCat-util.txt`）

## 文件说明

仅同步了 Quantumult X 实际引用的 4 个打包脚本（不包含 Surge/Stash 专用的 `SiriLLM.panel.js`）：

| 脚本 | 拦截地址 | 作用 |
| --- | --- | --- |
| `SiriLLM.request.js` | `prod-yabuli.qianwen.com/v1/sessions/.../responses` | 按 User-Agent 接管 Siri 对话/追问、写作工具「撰写」、视觉智能识图，调用大模型与画图接口并按千问协议返回 |
| `SiriLLM.account.js` | `oauth2-open.qianwen.com/gateway/oauth2/me` | 将「iOS 设置 → 千问」账号显示替换为当前「模型名 · 余额」 |
| `SiriLLM.image.js` | `yabuli-sh-prod.oss-cn-shanghai.aliyuncs.com/.../siri-llm/...` | 返回脚本缓存在本地的生成图片，不访问外网 OSS |
| `SiriLLM.web.js` | `oauth2-open.qianwen.com/gateway/oauth/banned` 与 `/siri-llm/*` | 劫持「反馈与申诉」入口并在本地托管网页设置面板 |

- 配套重写文件：[`rewrite/siri-llm.snippet`](../../rewrite/siri-llm.snippet)
- 配套图标：[`resource/icons/siri-llm.png`](../../resource/icons/siri-llm.png)

## 使用方法

### 1. 前置条件

1. 国行 iOS 设备已在系统设置中开启 Apple Intelligence / 千问扩展。
2. Quantumult X 已开启 **重写（Rewrite）** 与 **MITM**，并在系统「设置 → 通用 → 关于本机 → 证书信任设置」中信任 Quantumult X 的 CA 证书。
3. 准备开发者平台的 **API Key**（ChatGPT / Claude 网页端订阅账号不可用），并确保所选模型域名已走可用出口（本仓库主配置 `filter/ai-all-in-one.list` 已将主流 AI 域名分流至 `AI` 策略组）。

### 2. 导入重写

- **方式 A（使用主配置）**：`config/quantumultx.conf` 的 `[rewrite_remote]` 已默认启用 `Siri LLM`，直接更新主配置即可。
- **方式 B（单独订阅重写）**：在 Quantumult X「重写 → 引用」添加：
  ```text
  https://raw.githubusercontent.com/GnaixEuy/quantumultx-config/refs/heads/main/rewrite/siri-llm.snippet
  ```
  重写文件自带 `[mitm]` 所需的 3 个域名（`prod-yabuli.qianwen.com`、`oauth2-open.qianwen.com`、`yabuli-sh-prod.oss-cn-shanghai.aliyuncs.com`），启用重写后会自动生效。

### 3. 打开网页设置面板并配置

Quantumult X 没有模块参数与状态面板，所有配置均在本地托管的网页设置面板中完成：

1. 打开 **iOS 设置 → 千问 → 反馈与申诉**（或在 Safari 直接访问 `https://oauth2-open.qianwen.com/gateway/oauth/banned`），会自动跳转到设置面板。
2. 切换到 **「模型」** 页：
   - **内置服务商**：选择 `Grok` / `Claude` / `GPT` / `Gemini` / `DeepSeek` / `Relay`，填入 API Key 与模型名（可点模型旁的「选择」拉取模型列表）。
   - **自定义服务商**：在服务商下拉框最底部点「+ 添加服务商……」，可选常用模板（OpenRouter、硅基流动、通义百炼、Kimi、智谱 GLM、豆包、MiniMax、本地 Ollama 等）或四种空白格式（OpenAI 兼容 / OpenAI Responses / Claude / Azure）。
   - **画图（可选）**：在下方「绘图」栏选择支持画图的服务商与模型，可点「画一张试试」验证。
3. 先点 **「测试连接」** 验证未保存的配置是否可用，确认无误后点击底部浮出的 **「保存」**（所有修改必须点「保存」才会写入本地存储 `SiriLLMSettings`）。
4. 按需调整其他标签页：
   - **「概览」**：查看当前模型、成功率、余额、接管状态及最近 8 条请求记录。
   - **「提示词」**：自定义 Siri 对话、写作工具、视觉智能三份系统提示词。
   - **「接管」**：单独开关 4 项接管（视觉智能、写作工具、Siri 对话、设置页账号名），默认全开。
   - **「设置 → 通用」**：设置超时时间（10–110 秒，默认 60 秒）、回答长度上限、请求策略组（如填 `AI`）、账号名格式和日志等级。

## 安全与注意事项

- **不要将 API Key 提交到 Git**：密钥仅保存在设备本地的 Quantumult X 存储中，面板中密钥只进不出（保存后仅脱敏展示首尾字符）。
- **面板访问令牌有效期为 2 小时**：过期后重新点一次「iOS 设置 → 千问 → 反馈与申诉」即可重新进入，不要将带令牌的临时链接长期固定到主屏幕。
- **排障方式**：
  - 点「反馈与申诉」仍进入千问原页面：检查 Quantumult X 的重写、MITM、证书信任是否全部开启，并确认 `oauth2-open.qianwen.com` 未被排除在 MITM 之外。
  - 回答报错或超时：在设置面板「模型」页点「测试连接」看具体报错，或在「设置 → 通用」将 `LogLevel` 调为 `DEBUG` 查看 Quantumult X 日志（日志中不会打印密钥）。
- **已知限制**：
  - 上游作者说明 Quantumult X 版本未在真机完整验证（依据官方文档与模拟测试编写）。
  - 脚本只能等模型生成完毕后一次性返回，无流式逐字输出效果；写长文建议选响应快的模型并调大超时时间。
  - Quantumult X 脚本无法直接将请求原样放行：关闭某项接管或遇到无法解析的请求时，脚本会将原请求代为重发给千问。
