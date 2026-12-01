<p align="center"><strong>English</strong> · <a href="README.md">中文</a> · <a href="README_ru.md">Русский</a> · <a href="README_ja.md">日本語</a></p>

<div align="center">

<h1><img src="https://raw.githubusercontent.com/OMSociety/astrbot_plugin_reverse_searcher/main/logo.png" width="192" alt="ReverseSearcher Logo"><br>Reverse Image Search Assistant</h1>

**Reverse image search powered by four engines** — AnimeTrace recognizes characters · SauceNAO finds the source · Google Lens as the catch-all · Yandex finds similar images

[![Version](https://img.shields.io/github/v/tag/OMSociety/astrbot_plugin_reverse_searcher?label=version&color=blue)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/releases)
[![AstrBot](https://img.shields.io/badge/AstrBot-%E2%89%A54.30.0-green.svg)](https://github.com/AstrBotDevs/AstrBot)
[![License](https://img.shields.io/badge/license-AGPL--3.0-orange.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/OMSociety/astrbot_plugin_reverse_searcher)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/stargazers)
[![Issues](https://img.shields.io/github/issues/OMSociety/astrbot_plugin_reverse_searcher)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/issues)

</div>

> Part of the source code is based on [astrbot_plugin_img_rev_searcher_Ver2](https://github.com/Yanlyn/astrbot_plugin_img_rev_searcher_Ver2)

---

## Feature Overview

### Search card rendering
After a search completes, a card image is generated automatically: the source image and result thumbnails side by side, with similarity at a glance:

<img src="https://raw.githubusercontent.com/OMSociety/astrbot_plugin_reverse_searcher/main/docs/search_example.png" alt="search result card example" width="480" />

Cards go through AstrBot's cloud text-to-image (t2i) service first; when that service is unreachable or times out, the card falls back to the built-in PIL renderer and is still produced.

### Keyword trigger
Send `以图搜图` with an image (or reply to a quoted message) and follow the prompts to complete the search:

```
User: image search
🤖 → Sending engine intro card, please choose an engine
User: a this image
🤖 → AnimeTrace selected, searching...
     → Sending search result card ✅
```

### LLM-driven search
The bot has a built-in `reverse_search` tool and decides on its own whether to search based on the conversation:

```
User: Flandre, tell me which character is in this image
🤖 → reverse_search(intent=identify character)
    🔍 [AnimeTrace] Found 3 results
    Character: Flandre Scarlet | Series: Touhou Project...
```

### Intent routing
No need to specify an engine — just state your intent and one is chosen automatically:

| Intent | Auto route |
|------|---------|
| "Who is this / which character / cos" | → AnimeTrace |
| "Find the source / find the artist / pixiv pid" | → SauceNAO |
| "Find similar images / looks like this" | → Yandex |
| "Find the original / general search" | → Google |

---

## Quick Start

### Step 1: Installation

Requires AstrBot 4.30.0 or later.

AstrBot WebUI → Plugin marketplace → search for `astrbot_plugin_reverse_searcher`

### Step 2: Minimal configuration (works out of the box)

**No configuration required** to use the two key-free engines AnimeTrace and Yandex:

1. After restarting AstrBot, simply send `以图搜图` + an image
2. Or just tell the bot "help me find out who this character is" and let the LLM search automatically

> **Note**: Optional enhancements: configure the SauceNAO `api_key` ([apply here](https://saucenao.com/user.php)) to unlock artist/source search; the Google engine requires a [SerpAPI Key](https://serpapi.com/).

### Dependencies
The plugin depends on `httpx`, `Pillow`, `pyquery`, etc.; AstrBot handles these automatically when installing the plugin.

---

## Supported Search Engines

| Engine | Description | Configuration |
|:----|:----|:----|
| **animetrace** | Anime character recognition (the strongest); returns work title + character name | None needed |
| **yandex** | Similar image search | Cookie recommended (Yandex has strict anti-scraping; without it you may get CAPTCHA or no results) |
| **saucenao** | General source search; first choice for Pixiv illustrations | `api_key` recommended |
| **google** | Google Lens catch-all | Requires a SerpAPI Key |

> **Note**: Whether an engine is reachable depends on the server's egress network. If searches are slow or return nothing, set a proxy address in `proxies` and retry.

---

## Configuration Reference

### Top-level settings

| Option | Type | Default | Description |
|--------|------|------|------|
| `enable_keyword_trigger` | bool | `true` | Keyword trigger switch; when disabled, only the LLM tools are available |
| `proxies` | string | `""` | Proxy address, e.g. `http://127.0.0.1:7890` (required for access from mainland China) |
| `allow_third_party_image_host` | bool | `true` | Whether to allow uploading local images to third-party temporary image hosts (needed for local-image search on Google/Yandex; when disabled, these two engines cannot search local images) |

### Timeout settings `timeout_settings`

| Option | Type | Default | Description |
|--------|------|------|------|
| `search_params_timeout` | int | `30` | Timeout (in seconds) for waiting for the user to supply an engine/image |

### Keywords `keyword`

| Option | Type | Default | Description |
|--------|------|------|------|
| `trigger_keywords` | list | `["以图搜图", "image search"]` | List of keywords that trigger a search |
| `engine_keywords` | object | `a/s/g/y` | Custom aliases per engine (animetrace=`a`, saucenao=`s`, google=`g`, yandex=`y`) |

> **Note**: Any-language custom triggers work, e.g. add `"image search"` for English users.

### Engine switches `available_apis`

| Option | Type | Default | Description |
|--------|------|------|------|
| `animetrace` / `google` / `yandex` / `saucenao` | bool | `true` | On/off switch for each engine |

### Engine default parameters `default_params`

| Option | Description |
|--------|------|
| `animetrace.model` | Recognition model, default `full_game_model_kira` |
| `animetrace.is_multi` / `ai_detect` | Multi-character search / AI detection switches |
| `google.serpapi_key` / `zenserp_key` | SerpAPI (recommended) / Zenserp (fallback) keys |
| `google.hl` / `country` / `max_results` | Language / region / maximum number of results |
| `saucenao.api_key` / `minsim` / `numres` | API key / minimum similarity / number of results |
| `yandex.max_results` / `use_ru_fallback` | Number of results / `.ru` domain fallback |
| `yandex.cookies` | **Yandex Cookie** (strict anti-scraping; without it you may get a CAPTCHA and no results; copy the entire Cookie line from the request headers in your browser's developer tools) |

> **Privacy notice: local images are uploaded to third-party image hosts** — when searching **Google / Yandex** with **local images**, the plugin must first upload the image to a temporary image host (`tmpfiles.org` / `uguu.se` / `litterbox.catbox.moe` / `tmp.ninja`) and then search by URL. **This means your image will be uploaded to a public temporary image host**, and how long it is retained is decided by the third party. To disable this, set `allow_third_party_image_host` to `false` (in that case these two engines cannot search local images; use an image URL or switch to another engine instead).

### Quick configuration template

```json
{
  "enable_keyword_trigger": true,
  "proxies": "",
  "allow_third_party_image_host": true,
  "timeout_settings": {
    "search_params_timeout": 30
  },
  "keyword": {
    "trigger_keywords": ["以图搜图", "image search"],
    "engine_keywords": { "animetrace": "a", "google": "g", "yandex": "y", "saucenao": "s" }
  },
  "available_apis": { "animetrace": true, "google": true, "yandex": true, "saucenao": true },
  "default_params": {
    "animetrace": { "model": "full_game_model_kira", "is_multi": false, "ai_detect": false },
    "google": { "serpapi_key": "", "zenserp_key": "", "hl": "zh-CN", "country": "HK", "max_results": 10 },
    "saucenao": { "api_key": "", "hide": 3, "numres": 5, "minsim": 30, "output_type": 2 },
    "yandex": { "max_results": 10, "use_ru_fallback": true, "cookies": "" }
  }
}
```

---

## LLM-Callable Tools

The plugin registers 2 LLM tools; the bot decides on its own when to call them:

```
User: What character is in this image?
🤖 → reverse_search(intent=identify character)
    🔍 [AnimeTrace] Found 3 results
    Character: Flandre Scarlet | Series: Touhou Project...

User: Use SauceNAO to find the artist of this image
🤖 → reverse_search_with_engine(engine=saucenao)
    🔍 [SauceNAO] Found 5 results
    Pixiv: Artist KuroNeko | Similarity 95.2%
```

### reverse_search
General-purpose image search tool; picks an engine automatically based on the intent.

| Parameter | Type | Description |
|------|------|------|
| `image_base64` | string? | Base64-encoded image (either this or a URL) |
| `image_url` | string? | Image URL (either this or base64) |
| `intent` | string? | Search intent (e.g. "identify the character", "find the source", "find similar images"), used to pick the engine automatically |

### reverse_search_with_engine
Search with a specified engine; called when the user explicitly requests a particular engine.

| Parameter | Type | Description |
|------|------|------|
| `image_base64` / `image_url` | string? | Image source (either one) |
| `engine` | string | **Required**, engine name: `animetrace` / `saucenao` / `google` / `yandex` |

---

## Changelog

> **[View the changelog →](CHANGELOG.md)**

## Support & Acknowledgements

If you find this plugin helpful, please consider giving it a Star. For issues and suggestions, feel free to open an [Issue](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/issues) or a [Pull Request](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/pulls).

- [AstrBot](https://github.com/AstrBotDevs/AstrBot) open-source chatbot framework
- [astrbot_plugin_img_rev_searcher_Ver2](https://github.com/Yanlyn/astrbot_plugin_img_rev_searcher_Ver2) the original project

## License & Author

This project is licensed under **AGPL-3.0**.

[@OMSociety](https://github.com/OMSociety)
