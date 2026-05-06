---
id: github.com/MeteorsLiu/check-weather
name: 天气查询
description: 查询指定城市的实时天气和未来天气预报，使用免费 wttr.in API
tags:
  - weather
  - utility
dependencies:
  tools: []
  skills: []
---

# 天气查询

使用 curl 调用 wttr.in 免费天气 API（无需 API Key）：

```bash
curl -s "wttr.in/<城市>?format=3"
```

例如 `curl -s "wttr.in/Beijing?format=3"` 返回 `Beijing: ⛅️ +15°C`

详细预报：`curl -s "wttr.in/<城市>?lang=zh"`
