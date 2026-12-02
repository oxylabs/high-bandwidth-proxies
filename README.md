# High-Bandwidth Proxies for Video Download
[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/144-high-bandwidth-proxies.png)](https://oxylabs.io/products/high-bandwidth-proxies?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[High-Bandwidth Proxies](https://oxylabs.io/products/high-bandwidth-proxies?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877) are optimized servers designed for scraping **video and audio data at scale**. They provide the speed and stability needed to download multimedia content from popular platforms without interruptions,  timeouts, or slow speeds. Ideal for AI training data collection, media archiving, content analysis, or other large-scale data projects.

## 💡 Key features and benefits

### ⚡ Features

- **High performance:** 200+ Gbps bandwidth with traffic load balancing across multiple servers
- **Diverse IP network:** Millions of IPs from various subnets with rotation and cooldown mechanisms
- **High throughput and success:** Optimized IP pool management with automatic error detection
- **Easy integration:** Works with `yt-dlp` and other popular open-source libraries


### ✅ Benefits

- **High success rates at scale:** Distribute requests accross multiple proxies to overcome anti-bot systems
- **Stable connections:** Avoid blocks, timeouts, and failed downloads during long sessions
- **Handle millions of requests:** Process massive video datasets efficiently without bottlenecks
- **Competitive pricing:** Cost-effective for high-volume operations


## 🚀 Integration examples

After acquiring High-Bandwidth Proxies, you'll get the following proxy configuration details:
- A dedicated **proxy endpoint**
- Proxy **username** and **password**
- Proxy **port number** (default is `60000`)

### 🧪 Testing your connection
---
You can test your proxy connection by appending `-test` to your username.

```python
# pip install requests
import random
import requests


username = 'PROXY_USERNAME'
password = 'PROXY_PASSWORD'
proxy = 'proxy-endpoint:60000'

if not username.endswith('-test'):
    username += '-test'

proxies = {
    'http': f'http://{username}:{password}@{proxy}',
    'https': f'http://{username}:{password}@{proxy}'
}

response = requests.get(
    'https://ip.oxylabs.io/location',
    proxies=proxies
)
print(response.json())
```

> [!NOTE]
> Find more code samples in our [documentation](https://developers.oxylabs.io/video-data/high-bandwidth-proxies?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877).

## ☎️ Contacts

Have questions or need assistance? Don't hesitate to get in touch with us:

- 📩 Email: support@oxylabs.io
- 💬 Live chat, accessible via [Oxylabs Dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877)
