# Siri LLM (Quantumult X)

将国行 iOS（Apple Intelligence 接入通义千问）中的 Siri 通用问答/画图、写作工具「撰写」、相机「视觉智能（识图）」拦截到本地脚本，改由你自己配置的大模型 API 回答（支持 Grok / Claude / GPT / Gemini / DeepSeek 及 OpenAI / Claude / Azure 兼容中转），无需自建服务器。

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
| `SiriLLM.request.js` | `prod-yabuli.qianwen.com/v1/sessions/.../responses` | 接管 Siri 对话/追问、写作工具「撰写」、视觉智能识图，并调用自定义大模型与画图接口 |
| `SiriLLM.account.js` | `oauth2-open.qianwen.com/gateway/oauth2/me` | 将「设置 → 千问」账号显示替换为当前模型名与余额 |
| `SiriLLM.image.js` | `yabuli-sh-prod.oss-cn-shanghai.aliyuncs.com/.../siri-llm/...` | 返回脚本缓存在本地的生成图片，不访问外网 OSS |
| `SiriLLM.web.js` | `oauth2-open.qianwen.com/gateway/oauth/banned` 与 `/siri-llm/*` | 劫持「反馈与申诉」入口并在本地托管网页设置面板 |

配套重写文件：`rewrite/siri-llm.snippet`
配套图标：`resource/icons/siri-llm.png`

## Quantumult X 使用方式

1. 确保 Quantumult X 已开启 **MITM** 并安装信任证书。
2. 订阅重写资源（主配置 `config/quantumultx.conf` 的 `[rewrite_remote]` 已默认引用）：
   ```text
   https://raw.githubusercontent.com/GnaixEuy/quantumultx-config/refs/heads/main/rewrite/siri-llm.snippet
   ```
3. 打开 **iOS 设置 → 千问 → 反馈与申诉**，浏览器会自动跳转到本地托管的 Siri LLM 设置面板。
4. 在设置面板中填写模型、API Key、提示词以及各项接管开关（Quantumult X 无模块参数与状态面板，所有配置与状态均保存在设备本地的网页设置面板中；**不要将 API Key 提交到 Git**）。

## 注意事项

- 上游作者说明 Quantumult X 版本未在真机完整验证（依据官方文档与模拟环境测试编写），如遇异常可在设置面板中调高 `LogLevel` 排查。
- Quantumult X 脚本无法直接将请求原样放行：关闭某项接管或遇到无法解析的请求时，脚本会将原请求代为转发给千问。
