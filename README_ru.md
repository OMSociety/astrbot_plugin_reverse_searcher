<p align="center"><a href="README.md">中文</a> · <a href="README_en.md">English</a> · <strong>Русский</strong> · <a href="README_ja.md">日本語</a></p>

<div align="center">

<h1><img src="https://raw.githubusercontent.com/OMSociety/astrbot_plugin_reverse_searcher/main/logo.png" width="192" alt="ReverseSearcher Logo"><br>Ассистент обратного поиска изображений</h1>

**Обратный поиск изображений на четырёх движках** —— AnimeTrace узнаёт персонажа · SauceNAO находит первоисточник · Google Lens подстраховывает · Yandex ищет похожее

[![Version](https://img.shields.io/github/v/tag/OMSociety/astrbot_plugin_reverse_searcher?label=version&color=blue)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/releases)
[![AstrBot](https://img.shields.io/badge/AstrBot-%E2%89%A54.30.0-green.svg)](https://github.com/AstrBotDevs/AstrBot)
[![License](https://img.shields.io/badge/license-AGPL--3.0-orange.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/OMSociety/astrbot_plugin_reverse_searcher)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/stargazers)
[![Issues](https://img.shields.io/github/issues/OMSociety/astrbot_plugin_reverse_searcher)](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/issues)

</div>

> Часть исходного кода основана на [astrbot_plugin_img_rev_searcher_Ver2](https://github.com/Yanlyn/astrbot_plugin_img_rev_searcher_Ver2)

---

## Обзор возможностей

### Рендеринг карточек результатов
После завершения поиска автоматически создаётся карточка-изображение: исходное изображение и миниатюры результатов в одном кадре, схожесть видна с первого взгляда:

<img src="https://raw.githubusercontent.com/OMSociety/astrbot_plugin_reverse_searcher/main/docs/search_example.png" alt="пример карточки с результатами поиска" width="480" />

Карточка сначала рендерится через облачную службу текст-в-изображение (t2i) AstrBot; если она недоступна или не отвечает вовремя, рендеринг переходит на встроенный PIL, и карточка всё равно создаётся.

### Триггер по ключевому слову
Отправьте `以图搜图` вместе с изображением (или в ответ на цитируемое сообщение) и следуйте подсказкам:

```
Пользователь: image search
🤖 → Отправляю карточку с обзором движков, выберите движок
Пользователь: a это изображение
🤖 → Выбран AnimeTrace, выполняю поиск...
     → Отправляю карточку с результатами ✅
```

### Поиск по инициативе LLM
В бота встроен инструмент `reverse_search`; он сам решает по содержанию диалога, нужно ли выполнять поиск:

```
Пользователь: Фландре, посмотри, кто персонаж на этой картинке
🤖 → reverse_search(intent=найти персонажа)
    🔍 [AnimeTrace] Найдено 3 результатов
    Персонаж: Фландре Скарлет | Произведение: Touhou Project...
```

### Маршрутизация по намерению
Движок указывать не нужно — достаточно назвать намерение, и он выберется автоматически:

| Намерение | Автоматический выбор |
|------|---------|
| «Кто это / какой персонаж / косплей» | → AnimeTrace |
| «Найти источник / найти автора / pixiv pid» | → SauceNAO |
| «Найти похожие / похоже на это» | → Yandex |
| «Найти оригинал / общий поиск» | → Google |

---

## Быстрый старт

### Шаг 1: установка

Требуется AstrBot 4.30.0 или новее.

AstrBot WebUI → Маркетплейс плагинов → найдите `astrbot_plugin_reverse_searcher`

### Шаг 2: минимальная настройка (работает сразу после установки)

**Настройка не требуется** для двух движков без ключей — AnimeTrace и Yandex:

1. После перезапуска AstrBot просто отправьте `以图搜图` + изображение
2. Или просто попросите бота «посмотри, кто этот персонаж», и LLM выполнит поиск автоматически

> **Примечание**: Необязательные расширения: настройте `api_key` для SauceNAO ([страница заявки](https://saucenao.com/user.php)), чтобы открыть поиск по художникам/источникам; движку Google нужен [ключ SerpAPI](https://serpapi.com/).

### Установка зависимостей
Плагин зависит от `httpx`, `Pillow`, `pyquery` и др.; AstrBot устанавливает их автоматически при установке плагина.

---

## Поддерживаемые поисковые движки

| Движок | Описание | Настройка |
|:----|:----|:----|
| **animetrace** | Распознавание аниме-персонажей (самое сильное); возвращает название произведения + имя персонажа | Настраивать не нужно |
| **yandex** | Поиск похожих изображений | Рекомендуется задать Cookie (у Yandex строгая защита от ботов; без Cookie возможны CAPTCHA или пустой результат) |
| **saucenao** | Универсальный поиск источника; первый выбор для иллюстраций Pixiv | Рекомендуется задать `api_key` |
| **google** | Универсальный запасной вариант Google Lens | Нужен ключ SerpAPI |

> **Примечание**: Доступность движков определяется исходящей сетью сервера. Если поиск идёт медленно или ничего не находит, сначала укажите адрес прокси в `proxies`, затем повторите попытку.

---

## Описание параметров конфигурации

### Параметры верхнего уровня

| Параметр | Тип | По умолчанию | Описание |
|--------|------|------|------|
| `enable_keyword_trigger` | bool | `true` | Переключатель триггера по ключевому слову; после отключения доступны только инструменты LLM |
| `proxies` | string | `""` | Адрес прокси, например `http://127.0.0.1:7890` (обязателен при доступе из материкового Китая) |
| `allow_third_party_image_host` | bool | `true` | Разрешить ли загрузку локальных изображений на сторонние временные image-хостинги (нужно для поиска по локальным изображениям в Google/Yandex; при отключении эти два движка не смогут искать по локальным изображениям) |

### Настройки таймаутов `timeout_settings`

| Параметр | Тип | По умолчанию | Описание |
|--------|------|------|------|
| `search_params_timeout` | int | `30` | Таймаут (в секундах) ожидания от пользователя движка/изображения |

### Ключевые слова `keyword`

| Параметр | Тип | По умолчанию | Описание |
|--------|------|------|------|
| `trigger_keywords` | list | `["以图搜图", "image search"]` | Список ключевых слов, запускающих поиск |
| `engine_keywords` | object | `a/s/g/y` | Пользовательские псевдонимы движков (animetrace=`a`, saucenao=`s`, google=`g`, yandex=`y`) |

> **Примечание**: Подойдёт триггер на любом языке, например добавьте `"image search"` для английских запросов.

### Включённые движки `available_apis`

| Параметр | Тип | По умолчанию | Описание |
|--------|------|------|------|
| `animetrace` / `google` / `yandex` / `saucenao` | bool | `true` | Переключатели включения/отключения каждого движка |

### Параметры движков по умолчанию `default_params`

| Параметр | Описание |
|--------|------|
| `animetrace.model` | Модель распознавания, по умолчанию `full_game_model_kira` |
| `animetrace.is_multi` / `ai_detect` | Поиск нескольких персонажей / детекция ИИ |
| `google.serpapi_key` / `zenserp_key` | Ключи SerpAPI (рекомендуется) / Zenserp (резервный) |
| `google.hl` / `country` / `max_results` | Язык / регион / максимальное число результатов |
| `saucenao.api_key` / `minsim` / `numres` | Ключ API / минимальная схожесть / число результатов |
| `yandex.max_results` / `use_ru_fallback` | Число результатов / переключение на домен `.ru` |
| `yandex.cookies` | **Cookie для Yandex** (строгая защита от ботов; без Cookie возможны CAPTCHA и пустой результат; скопируйте строку Cookie целиком из заголовков запроса в инструментах разработчика браузера) |

> **Раскрытие информации о приватности: локальные изображения загружаются на сторонние image-хостинги** — при поиске в **Google / Yandex** по **локальному изображению** плагину нужно сначала загрузить изображение на временный image-хостинг (`tmpfiles.org` / `uguu.se` / `litterbox.catbox.moe` / `tmp.ninja`) и только затем выполнять поиск по URL. **Это означает, что ваше изображение будет загружено на общедоступный временный image-хостинг**, а срок его хранения определяется третьей стороной. Чтобы отключить это, установите `allow_third_party_image_host` в `false` (в этом случае эти два движка не смогут искать по локальным изображениям; используйте URL изображения или другой движок).

### Быстрый шаблон конфигурации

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

## Инструменты, доступные для LLM

Плагин регистрирует 2 инструмента LLM; бот сам решает, когда их вызывать:

```
Пользователь: Кто этот персонаж на картинке?
🤖 → reverse_search(intent=найти персонажа)
    🔍 [AnimeTrace] Найдено 3 результатов
    Персонаж: Фландре Скарлет | Произведение: Touhou Project...

Пользователь: Найди через SauceNAO художника этой картинки
🤖 → reverse_search_with_engine(engine=saucenao)
    🔍 [SauceNAO] Найдено 5 результатов
    Pixiv: Художник KuroNeko | Схожесть 95.2%
```

### reverse_search
Универсальный инструмент поиска изображений; автоматически выбирает движок по намерению.

| Параметр | Тип | Описание |
|------|------|------|
| `image_base64` | string? | Изображение в кодировке base64 (или URL — что-то одно) |
| `image_url` | string? | URL изображения (или base64 — что-то одно) |
| `intent` | string? | Намерение поиска (например «найти персонажа», «найти источник», «найти похожие»), используется для автоматического выбора движка |

### reverse_search_with_engine
Поиск с указанием движка; вызывается, когда пользователь явно просит определённый движок.

| Параметр | Тип | Описание |
|------|------|------|
| `image_base64` / `image_url` | string? | Источник изображения (что-то одно) |
| `engine` | string | **Обязательно**, имя движка: `animetrace` / `saucenao` / `google` / `yandex` |

---

## Список изменений

> **[Посмотреть список изменений →](CHANGELOG.md)**

## Поддержка и благодарности

Если этот плагин вам полезен, поставьте Star. Вопросы и предложения оставляйте в [Issue](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/issues) или [Pull Request](https://github.com/OMSociety/astrbot_plugin_reverse_searcher/pulls).

- [AstrBot](https://github.com/AstrBotDevs/AstrBot) фреймворк опенсорсных чат-ботов
- [astrbot_plugin_img_rev_searcher_Ver2](https://github.com/Yanlyn/astrbot_plugin_img_rev_searcher_Ver2) исходный проект

## Лицензия и автор

Проект распространяется по лицензии **AGPL-3.0**.

[@OMSociety](https://github.com/OMSociety)
