# MITM

Track hostnames needed by enabled rewrite scripts.

Only add hostnames required by active rewrites. Avoid broad wildcards unless the rewrite is trusted and necessary.

Example:

```text
hostname = example.com, api.example.com
```

## Active Rewrite Hostnames

- `rewrite/siri-llm.snippet` (Siri LLM): `prod-yabuli.qianwen.com`, `oauth2-open.qianwen.com`, `yabuli-sh-prod.oss-cn-shanghai.aliyuncs.com`
