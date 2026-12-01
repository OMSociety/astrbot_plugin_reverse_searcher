<p align="center"><a href="README.md">中文</a> · <a href="README_en.md">English</a> · <a href="README_ru.md">Русский</a> · <strong>日本語</strong></p>

<div align="center">

<h1><img src="https://raw.githubusercontent.com/OMSociety/astrbot_plugin_reverse_searcher/main/logo.png" width="192" alt="ReverseSearcher Logo"><br>逆画像検索アシスタント</h1>

**4 つのエンジンによる逆画像検索** —— AnimeTrace でキャラ判定 · SauceNAO で出典特定 · Google Lens で総合フォロー · Yandex で類似画像検索

[![Version](https://img.shields.io/github/v/tag/OMSociety/astrbot_plugin_reverse_searcher?label=version&color=blue)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/releases)
[![AstrBot](https://img.shields.io/badge/AstrBot-%E2%89%A54.30.0-green.svg)](https://github.com/AstrBotDevs/AstrBot)
[![License](https://img.shields.io/badge/license-AGPL--3.0-orange.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/OMSociety/astrbot_plugin_reverse_searcher)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/stargazers)
[![Issues](https://img.shields.io/github/issues/OMSociety/astrbot_plugin_reverse_searcher)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/issues)

</div>

> ソースコードの一部は [astrbot_plugin_img_rev_searcher_Ver2](https://github.com/Yanlyn/astrbot_plugin_img_rev_searcher_Ver2) を基にしています

---

## 機能概要

### 検索カードのレンダリング
検索完了後、カード画像を自動生成。元画像と結果サムネイルを同じ画面に並べ、類似度がひと目でわかります:

<img src="https://raw.githubusercontent.com/OMSociety/astrbot_plugin_reverse_searcher/main/docs/search_example.png" alt="検索結果カードの例" width="480" />

カードはまず AstrBot のクラウドテキスト画像化（t2i）でレンダリングし、クラウドに到達できない、またはタイムアウトした場合は内蔵の PIL 描画にフォールバックして、カードはそのまま生成されます。

### キーワードトリガー
`以图搜图` に画像を添えて送信（または引用メッセージへの返信）すると、ガイドに沿って検索できます:

```
ユーザー: 以图搜图
🤖 → エンジン紹介カードを送信しました。エンジンを選択してください
ユーザー: a この画像
🤖 → AnimeTrace を選択しました。検索中...
     → 検索結果カードを送信 ✅
```

### LLM による自律検索
ボットには `reverse_search` ツールが組み込まれており、会話内容から検索の要否を自律的に判断します:

```
ユーザー: フラン、この画像のキャラクターは誰？
🤖 → reverse_search(intent=キャラ特定)
    🔍 [AnimeTrace] 3 件の結果が見つかりました
    キャラクター: フランドール・スカーレット | 作品: 東方Project...
```

### インテントルーティング
エンジンを指定しなくても、意図を伝えるだけで自動選択:

| 意図 | 自動ルーティング |
|------|---------|
| 「これ誰 / どのキャラ / コスプレ」 | → AnimeTrace |
| 「出典探し / 作者探し / pixiv pid」 | → SauceNAO |
| 「類似画像探し / これに似てる」 | → Yandex |
| 「元画像探し / 総合検索」 | → Google |

---

## クイックスタート

### ステップ 1: インストール

AstrBot 4.30.0 以上が必要です。

AstrBot WebUI → プラグインマーケット → `astrbot_plugin_reverse_searcher` を検索

### ステップ 2: 最小構成（インストールするだけですぐ使える）

キー不要の 2 エンジン AnimeTrace・Yandex は**設定不要**で利用可能:

1. AstrBot 再起動後、`以图搜图` + 画像を送るだけ
2. またはボットに「このキャラは誰？」と話しかければ LLM が自動で検索

> **ヒント**：任意の拡張: SauceNAO の `api_key`（[申請ページ](https://saucenao.com/user.php)）を設定するとイラストレーター/出典検索が利用可能に。Google エンジンには [SerpAPI Key](https://serpapi.com/) が必要です。

### 依存関係のインストール
プラグインは `httpx`、`Pillow`、`pyquery` などに依存します。AstrBot がプラグインのインストール時に自動で処理します。

---

## 対応検索エンジン

| エンジン | 説明 | 必要な設定 |
|:----|:----|:----|
| **animetrace** | アニメキャラ認識（最強）。作品名 + キャラ名を返す | 設定不要 |
| **yandex** | 類似画像検索 | Cookie 推奨（Yandex はボット対策が厳しく、未設定では CAPTCHA や結果なしになる場合あり） |
| **saucenao** | 総合出典検索。Pixiv イラストの第一候補 | `api_key` 推奨 |
| **google** | Google Lens 総合フォロー | SerpAPI Key が必要 |

> **ヒント**：エンジンに到達できるかはサーバーの出口ネットワーク次第です。検索が遅い、または結果が出ない場合は、まず `proxies` にプロキシを設定してから再試行してください。

---

## 設定項目の説明

### トップレベル設定

| 設定項目 | 型 | デフォルト | 説明 |
|--------|------|------|------|
| `enable_keyword_trigger` | bool | `true` | キーワードトリガーの有効/無効。無効時は LLM ツールのみ使用可能 |
| `proxies` | string | `""` | プロキシアドレス。例: `http://127.0.0.1:7890`（中国本土からのアクセスには必須） |
| `allow_third_party_image_host` | bool | `true` | ローカル画像をサードパーティの一時画像ホストへアップロードすることを許可するか（Google/Yandex のローカル画像検索に必要。無効化するとこの 2 エンジンではローカル画像検索不可） |

### タイムアウト設定 `timeout_settings`

| 設定項目 | 型 | デフォルト | 説明 |
|--------|------|------|------|
| `search_params_timeout` | int | `30` | ユーザーによるエンジン/画像の追加入力の待機タイムアウト（秒） |

### キーワード `keyword`

| 設定項目 | 型 | デフォルト | 説明 |
|--------|------|------|------|
| `trigger_keywords` | list | `["以图搜图", "image search"]` | 検索をトリガーするキーワードのリスト |
| `engine_keywords` | object | `a/s/g/y` | 各エンジンのカスタム別名（animetrace=`a`、saucenao=`s`、google=`g`、yandex=`y`） |

> **ヒント**：トリガーはどの言語でも設定できます。英語圏向けに `"image search"` を追加するのも有効です。

### エンジンの有効化 `available_apis`

| 設定項目 | 型 | デフォルト | 説明 |
|--------|------|------|------|
| `animetrace` / `google` / `yandex` / `saucenao` | bool | `true` | 各エンジンの有効/無効スイッチ |

### エンジンのデフォルトパラメータ `default_params`

| 設定項目 | 説明 |
|--------|------|
| `animetrace.model` | 認識モデル。デフォルトは `full_game_model_kira` |
| `animetrace.is_multi` / `ai_detect` | 複数キャラ検索 / AI 検出スイッチ |
| `google.serpapi_key` / `zenserp_key` | SerpAPI（推奨）/ Zenserp（予備）のキー |
| `google.hl` / `country` / `max_results` | 言語 / 地域 / 最大結果数 |
| `saucenao.api_key` / `minsim` / `numres` | API Key / 最低類似度 / 結果数 |
| `yandex.max_results` / `use_ru_fallback` | 結果数 / `.ru` ドメインへのフォールバック |
| `yandex.cookies` | **Yandex の Cookie**（ボット対策が厳しく、未記入だと CAPTCHA で結果なしになる可能性あり。ブラウザの開発者ツールのリクエストヘッダーから Cookie 全体をコピー） |

> **プライバシーに関する開示: ローカル画像はサードパーティの画像ホストへアップロードされます** —— **ローカル画像**で **Google / Yandex** を検索する場合、プラグインは画像をまず一時画像ホスト（`tmpfiles.org` / `uguu.se` / `litterbox.catbox.moe` / `tmp.ninja`）へアップロードし、URL 形式で検索する必要があります。**つまり、あなたの画像は公開の一時画像ホストへアップロードされます**。保持期間はサードパーティが決めます。無効化するには `allow_third_party_image_host` を `false` に設定してください（この場合、この 2 エンジンではローカル画像検索ができず、画像 URL の使用か他のエンジンへの切り替えが必要です）。

### クイック設定テンプレート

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

## LLM が呼び出せるツール

プラグインは 2 つの LLM ツールを登録しており、ボットが呼び出しタイミングを自律的に判断します:

```
ユーザー: この画像は何のキャラクター？
🤖 → reverse_search(intent=キャラ特定)
    🔍 [AnimeTrace] 3 件の結果が見つかりました
    キャラクター: フランドール・スカーレット | 作品: 東方Project...

ユーザー: SauceNAO でこの画像のイラストレーターを調べて
🤖 → reverse_search_with_engine(engine=saucenao)
    🔍 [SauceNAO] 5 件の結果が見つかりました
    Pixiv: イラストレーター KuroNeko | 類似度 95.2%
```

### reverse_search
汎用画像検索ツール。意図に応じてエンジンを自動選択します。

| パラメータ | 型 | 説明 |
|------|------|------|
| `image_base64` | string? | 画像の base64 エンコード（URL とどちらか一方） |
| `image_url` | string? | 画像の URL（base64 とどちらか一方） |
| `intent` | string? | 検索意図（例:「キャラ特定」「出典特定」「類似画像探し」）。エンジン自動選択に使用 |

### reverse_search_with_engine
エンジンを指定して検索。ユーザーが特定のエンジンを明示的に要求した場合に呼び出します。

| パラメータ | 型 | 説明 |
|------|------|------|
| `image_base64` / `image_url` | string? | 画像のソース（どちらか一方） |
| `engine` | string | **必須**。エンジン名: `animetrace` / `saucenao` / `google` / `yandex` |

---

## 更新履歴

> **[更新履歴を見る →](CHANGELOG.md)**

## 応援と謝辞

このプラグインが役に立ったら、Star をお願いします。問題や提案があれば [Issue](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/issues) または [Pull Request](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/pulls) へお寄せください。

- [AstrBot](https://github.com/AstrBotDevs/AstrBot) オープンソースのチャットボットフレームワーク
- [astrbot_plugin_img_rev_searcher_Ver2](https://github.com/Yanlyn/astrbot_plugin_img_rev_searcher_Ver2) オリジナルプロジェクト

## ライセンスと作者

本プロジェクトは **AGPL-3.0** で公開されています。

[@OMSociety](https://github.com/OMSociety)
