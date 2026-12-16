# Script

Store JavaScript files used by rewrite modules and scheduled tasks.

Conventions:

- one script per service or task
- no cookies, tokens, or account-specific data in source files
- use clear names such as `bilibili.js`, `jd_task.js`, or `weather_checkin.js`

## Modules

- [`siri-llm/`](./siri-llm/README.md): Siri LLM (v1.6.2) Quantumult X 脚本集合，配套重写为 [`rewrite/siri-llm.snippet`](../rewrite/siri-llm.snippet)。完整配置与使用方法见 [`script/siri-llm/README.md`](./siri-llm/README.md)。

