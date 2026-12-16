# Rewrite

Put Quantumult X rewrite snippets in this folder.

Recommended format (remote rewrite files do **not** use `[rewrite_local]` or `[mitm]` section headers):

```text
hostname = example.com

^https?:\/\/example\.com\/api\/ url script-response-body https://raw.githubusercontent.com/GnaixEuy/quantumultx-config/refs/heads/main/script/example.js
```

Keep each service in its own snippet so it can be enabled or disabled independently.

## Modules

### `siri-llm.snippet` — Siri LLM (v1.6.2)

将国行 iOS（Apple Intelligence 默认走通义千问）中的 **Siri 通用问答/画图**、**写作工具「撰写」**、**相机「视觉智能（识图）」**在本地通过 MITM + 脚本拦截，改为调用你自己配置的大模型 API（Grok / Claude / GPT / Gemini / DeepSeek 及 OpenAI / Claude / Azure 兼容中转），无需自建服务器。

- 远程重写地址：
  ```text
  https://raw.githubusercontent.com/GnaixEuy/quantumultx-config/refs/heads/main/rewrite/siri-llm.snippet
  ```
- 对应脚本与详细文档：[script/siri-llm/README.md](../script/siri-llm/README.md)

#### 快速使用方法

1. 在 Quantumult X 中开启 **MITM**，生成并安装信任 CA 证书。
2. 启用重写：
   - 使用主配置 `config/quantumultx.conf` 时，`[rewrite_remote]` 已默认引用并启用本文件；
   - 或在 Quantumult X「重写 → 引用」中手动添加上方远程重写地址（重写文件自带 `[mitm]` 3 个域名，启用后会自动生效）。
3. 打开 **iOS 设置 → 千问 → 反馈与申诉**（或直接在 Safari 访问 `https://oauth2-open.qianwen.com/gateway/oauth/banned`），会自动跳转到本地托管的网页设置面板。
4. 在面板的 **「模型」** 页选择服务商（或添加自定义中转），填写 **API Key** 与模型名，先点 **「测试连接」** 确认连通，再点底部 **「保存」**。
5. 可按需在 **「接管」** 页单独开关 Siri 对话、写作工具、视觉智能、设置页账号名四项功能；在 **「设置 → 通用」** 中调整超时时间、请求策略组（如 `AI`）与日志等级。

