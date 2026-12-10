# High-Bandwidth Proxies for Video Download
[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/144-high-bandwidth-proxies.png)](https://oxylabs.io/products/high-bandwidth-proxies?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[High-Bandwidth Proxies](https://oxylabs.io/products/high-bandwidth-proxies?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877) are optimized servers designed for scraping **video and audio data at scale**. They provide the speed and stability needed to download multimedia content from popular platforms without interruptions,  timeouts, or slow speeds. Ideal for AI training data collection, media archiving, content analysis, or other large-scale data projects.

- [What are high-bandwidth proxies?](#what-are-high-bandwidth-proxies)
- [Key features and benefits](#key-features-and-benefits)
- [Integration examples](#integration-examples)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What are high-bandwidth proxies?

Most proxy traffic is small: a page of HTML, a JSON response, a few images. Video and audio are not
— a single file can outweigh thousands of page fetches, and a pool tuned for many small requests
will time out or throttle long before the download finishes.

High-bandwidth proxies are built for the other shape of traffic: sustained, large transfers, with
200+ Gbps of infrastructure and load balancing across servers so a long download does not stall
halfway. If you are collecting media at scale rather than scraping pages, this is the product that
matches the work.

## Key features and benefits

### Features

- **High performance:** 200+ Gbps bandwidth with traffic load balancing across multiple servers
- **Diverse IP network:** Millions of IPs from various subnets with rotation and cooldown mechanisms
- **High throughput and success:** Optimized IP pool management with automatic error detection
- **Easy integration:** Works with `yt-dlp` and other popular open-source libraries


### Benefits

- **High success rates at scale:** Distribute requests accross multiple proxies to overcome anti-bot systems
- **Stable connections:** Avoid blocks, timeouts, and failed downloads during long sessions
- **Handle millions of requests:** Process massive video datasets efficiently without bottlenecks
- **Competitive pricing:** Cost-effective for high-volume operations


## Integration examples

After acquiring High-Bandwidth Proxies, you'll get the following proxy configuration details:
- A dedicated **proxy endpoint**
- Proxy **username** and **password**
- Proxy **port number** (default is `60000`)

### Testing your connection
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


## Practical use cases

| Use case | Why bandwidth is the constraint |
| --- | --- |
| AI training data collection | Media datasets are measured in terabytes, not pages |
| Media archiving | Long transfers that must not break part-way |
| Content analysis | Whole files, not thumbnails or previews |
| Streaming availability checks | Sustained throughput from a given location |
| Ad creative collection | Video assets rather than markup |
| Large file mirroring | Steady rates over hours, not seconds |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How are these different from ordinary proxies?

They are tuned for sustained throughput rather than request count — 200+ Gbps of dedicated
bandwidth, load balanced across servers, with rotation and cooldown so long transfers survive.

### Do I need them for normal web scraping?

No. For HTML and JSON, residential or datacenter proxies are the right fit and cost less.

### Will they stop downloads timing out?

That is what they are for. Timeouts on media usually come from throughput limits rather than from
being challenged.

### Which protocols are supported?

HTTP, HTTPS and SOCKS5, authenticated with a username and password.

### How do I test throughput before committing?

Run the connection test in this README against one of your own files and watch the rate, not just
the status code.

## Learn more

- [High-Bandwidth Proxies](https://oxylabs.io/products/high-bandwidth-proxies?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877)
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=high-bandwidth-proxies&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
