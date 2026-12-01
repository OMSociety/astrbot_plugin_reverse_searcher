<p align="center"><strong>中文</strong> · <a href="README_en.md">English</a> · <a href="README_ru.md">Русский</a> · <a href="README_ja.md">日本語</a></p>

<div align="center">

<h1><img src="https://raw.githubusercontent.com/OMSociety/astrbot_plugin_reverse_searcher/main/logo.png" width="192" alt="ReverseSearcher Logo"><br>图片反搜助手</h1>

**四大引擎反向搜图** —— AnimeTrace 认角色 · SauceNAO 找出处 · Google Lens 兜底 · Yandex 找相似

[![Version](https://img.shields.io/github/v/tag/OMSociety/astrbot_plugin_reverse_searcher?label=version&color=blue)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/releases)
[![AstrBot](https://img.shields.io/badge/AstrBot-%E2%89%A54.30.0-green.svg)](https://github.com/AstrBotDevs/AstrBot)
[![License](https://img.shields.io/badge/license-AGPL--3.0-orange.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/OMSociety/astrbot_plugin_reverse_searcher)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/stargazers)
[![Issues](https://img.shields.io/github/issues/OMSociety/astrbot_plugin_reverse_searcher)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/issues)

[功能概览](#功能概览) • [快速开始](#快速开始) • [支持的搜索引擎](#支持的搜索引擎) • [配置项说明](#配置项说明) • [LLM 可调用工具](#llm-可调用工具) • [更新日志](CHANGELOG.md)

</div>

> 部分源码基于 [astrbot_plugin_img_rev_searcher_Ver2](https://github.com/Yanlyn/astrbot_plugin_img_rev_searcher_Ver2)

---

## 功能概览

### 搜索卡片渲染
搜索完成后自动生成一张卡片图片：源图 + 结果缩略图同框，相似度一目了然：

<img src="https://raw.githubusercontent.com/OMSociety/astrbot_plugin_reverse_searcher/main/docs/search_example.png" alt="搜索结果卡片示例" width="480" />

卡片优先走 AstrBot 云端文转图（t2i）；云端不可达或超时时自动降级为内置 PIL 绘制，卡片仍会生成。

### 关键词触发
发送 `以图搜图` 并附上图片（或回复引用消息），即可按引导完成搜索：

```
用户: 以图搜图
🤖 → 发送引擎介绍卡片，请选择引擎
用户: a 这张图
🤖 → 已选择 AnimeTrace，正在搜索...
     → 发送搜索结果卡片 ✅
```

### LLM 主动搜图
机器人内置 `reverse_search` 工具，根据对话内容自主判断是否搜图：

```
用户: 芙兰，帮我看看这张图的角色是谁
🤖 → reverse_search(intent=找角色)
    🔍 [AnimeTrace] 找到 3 个结果
    角色: 芙兰朵露·斯卡蕾特 | 作品: 东方Project...
```

### 意图路由
无需指定引擎，说意图即可自动选：

| 意图 | 自动路由 |
|------|---------|
| 「这是谁 / 哪个角色 / cos」 | → AnimeTrace |
| 「找出处 / 找作者 / pixiv pid」 | → SauceNAO |
| 「找相似图 / 像这个」 | → Yandex |
| 「找原图 / 综合搜索」 | → Google |

---

## 快速开始

### 第一步：安装

需要 AstrBot 4.30.0 及以上。

AstrBot WebUI → 插件市场 → 搜索 `astrbot_plugin_reverse_searcher`

### 第二步：最小配置（装好即用）

**无需任何配置**即可使用 AnimeTrace、Yandex 两个免 Key 引擎：

1. 重启 AstrBot 后，直接发送 `以图搜图` + 图片
2. 或直接对机器人说「帮我看看这个角色是谁」让 LLM 自动搜图

> **提示**：可选增强：配置 SauceNAO `api_key`（[申请地址](https://saucenao.com/user.php)）解锁画师/出处搜索；Google 引擎需 [SerpAPI Key](https://serpapi.com/)。

### 依赖安装
插件依赖 `httpx`、`Pillow`、`pyquery` 等，AstrBot 安装插件时自动处理。

---

## 支持的搜索引擎

| 引擎 | 说明 | 需要配置 |
|:----|:----|:----|
| **animetrace** | 动漫角色识别（最强），返回作品名 + 角色名 | 免配置 |
| **yandex** | 相似图片搜索 | 建议配 Cookie（Yandex 反爬严格，未配置时可能 CAPTCHA/无结果） |
| **saucenao** | 综合出处搜索，Pixiv 插画首选 | 建议配 `api_key` |
| **google** | Google Lens 综合兜底 | 需 SerpAPI Key |

> **提示**：引擎是否可达由服务器出口网络决定；搜索偏慢或没有结果时，先在 `proxies` 填入代理地址，再重试。

---

## 配置项说明

### 顶层配置

| 配置项 | 类型 | 默认 | 说明 |
|--------|------|------|------|
| `enable_keyword_trigger` | bool | `true` | 关键词触发开关；关闭后仅 LLM 工具可用 |
| `proxies` | string | `""` | 代理地址，如 `http://127.0.0.1:7890`（国内访问必填） |
| `allow_third_party_image_host` | bool | `true` | 是否允许把本地图上传到第三方临时图床（Google/Yandex 本地图搜需要；关闭后这两引擎不可用本地图搜） |

### 超时配置 `timeout_settings`

| 配置项 | 类型 | 默认 | 说明 |
|--------|------|------|------|
| `search_params_timeout` | int | `30` | 等待用户补充引擎/图片的超时（秒） |

### 关键词 `keyword`

| 配置项 | 类型 | 默认 | 说明 |
|--------|------|------|------|
| `trigger_keywords` | list | `["以图搜图", "image search"]` | 触发搜索的关键词列表 |
| `engine_keywords` | object | `a/s/g/y` | 各引擎的自定义别名（animetrace=`a`、saucenao=`s`、google=`g`、yandex=`y`） |

### 引擎启用 `available_apis`

| 配置项 | 类型 | 默认 | 说明 |
|--------|------|------|------|
| `animetrace` / `google` / `yandex` / `saucenao` | bool | `true` | 各引擎启停开关 |

### 引擎默认参数 `default_params`

| 配置项 | 说明 |
|--------|------|
| `animetrace.model` | 识别模型，默认 `full_game_model_kira` |
| `animetrace.is_multi` / `ai_detect` | 多角色搜索 / AI 检测开关 |
| `google.serpapi_key` / `zenserp_key` | SerpAPI（推荐）/ Zenserp（备用）Key |
| `google.hl` / `country` / `max_results` | 语言 / 地区 / 最大结果数 |
| `saucenao.api_key` / `minsim` / `numres` | API Key / 最低相似度 / 结果数 |
| `yandex.max_results` / `use_ru_fallback` | 结果数 / `.ru` 域名回退 |
| `yandex.cookies` | **Yandex Cookie**（反爬严格，不填可能 CAPTCHA 无结果；从浏览器开发者工具的请求头复制整段 Cookie） |

> **隐私披露：本地图会上传第三方图床**——使用**本地图片**搜 **Google / Yandex** 时，插件需把图片先上传到临时图床（`tmpfiles.org` / `uguu.se` / `litterbox.catbox.moe` / `tmp.ninja`）再以 URL 形式搜索。**这意味着你的图片会被上传到公网临时图床**，保留时长由第三方决定。若需关闭，将 `allow_third_party_image_host` 设为 `false`（此时这两引擎不可用本地图搜，需改用图片 URL 或换用其他引擎）。

### 快速配置模板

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

## LLM 可调用工具

插件注册 2 个 LLM 工具，机器人会自主判断何时调用：

```
用户: 这张图是什么角色？
🤖 → reverse_search(intent=找角色)
    🔍 [AnimeTrace] 找到 3 个结果
    角色: 芙兰朵露·斯卡蕾特 | 作品: 东方Project...

用户: 用 SauceNAO 查一下这张图的画师
🤖 → reverse_search_with_engine(engine=saucenao)
    🔍 [SauceNAO] 找到 5 个结果
    Pixiv: 画师 KuroNeko | 相似度 95.2%
```

### reverse_search
通用搜图工具，根据意图自动选择引擎。

| 参数 | 类型 | 说明 |
|------|------|------|
| `image_base64` | string? | 图片 base64 编码（与 URL 二选一） |
| `image_url` | string? | 图片 URL（与 base64 二选一） |
| `intent` | string? | 搜索意图（如「找角色」「找出处」「找相似图」），用于自动选引擎 |

### reverse_search_with_engine
指定引擎搜图，当用户明确要求使用某引擎时调用。

| 参数 | 类型 | 说明 |
|------|------|------|
| `image_base64` / `image_url` | string? | 图片来源（二选一） |
| `engine` | string | **必填**，引擎名：`animetrace` / `saucenao` / `google` / `yandex` |

---

## 更新日志

> **[查看更新日志 →](CHANGELOG.md)**

## 支持与致谢

如果这个插件对你有帮助，欢迎点亮 Star，有问题和建议请提交 [Issue](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/issues) 或 [Pull Request](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/pulls)。

- [AstrBot](https://github.com/AstrBotDevs/AstrBot) 开源聊天机器人框架
- [astrbot_plugin_img_rev_searcher_Ver2](https://github.com/Yanlyn/astrbot_plugin_img_rev_searcher_Ver2) 原始项目

## 许可证与作者

本项目采用 **AGPL-3.0** 开源协议。

[@OMSociety](https://github.com/OMSociety)
