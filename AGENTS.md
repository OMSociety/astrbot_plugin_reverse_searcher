# AGENTS.md

本文件写给在本仓库工作的 Agent。只写工具管不住、但可判定的约定；不描述现状，不列变更历史。

## 项目定位

- AstrBot 插件（Star）：把用户发来的图片或图片 URL 交给四个图搜引擎，结果渲染成一张图片卡片回复；同一套搜索能力另以两个 LLM 工具提供给 Agent。
- 引擎标识固定为 `animetrace`、`saucenao`、`google`、`yandex`；标签、官网、配色、意图权重只在 `ReverseSearcher/engine_registry.py` 定义。
- 引擎接入 = 一个请求类（`ReverseSearcher/utils/api_request/*_req.py`，继承 `base_req.py` 的 `BaseSearchReq`）+ 一个解析器（`ReverseSearcher/utils/response_parser/*_parser.py`）+ 一条 `ENGINE_REGISTRY` 条目；三处名称不同，靠 `inject_request_classes()` 与注册表键对齐。
- 宿主基线 AstrBot 4.30.0（`metadata.yaml` 的 `astrbot_version: ">=4.30.0"`）。需要读宿主源码时指向本机 AstrBot 的 `core` 目录，只作只读参考。

## 目录职责

- `main.py`：Star 生命周期、私聊/群聊入口、关键词与引擎关键词解析、等待用户补图的状态机、图片下载与发送。不拼卡片像素，不写引擎请求细节。
- `ReverseSearcher/model.py`：`BaseSearchModel` 的搜索编排——引擎分发、原始结果转卡片数据、三级渲染回退、错误卡片。不发消息，不读宿主配置。
- `ReverseSearcher/utils/render_card.py`：卡片渲染层（HTML 模板走云端 t2i、PIL 手绘、字体懒加载、base64 缩略图）。不发消息，不下载图片。
- `ReverseSearcher/utils/templates.py`：结果卡片与错误卡片的 HTML 模板字符串，只放模板与占位符。
- `ReverseSearcher/engine_intro_pil.py`：引擎介绍图，纯 PIL 绘制，只由 `main.py` 的 `_send_engine_intro()` 在云端渲染失败时调用。
- `ReverseSearcher/engine_registry.py`：引擎元数据、`COLOR_THEME`、`INTENT_KEYWORD_WEIGHTS`、`IntentRouter`、请求类注入。
- `ReverseSearcher/utils/network.py`：httpx 客户端封装（代理解析、Cookie 解析、手动逐跳跟随重定向）。
- `ReverseSearcher/utils/api_request/`：每引擎一个请求类，只组请求、取响应、交解析器；`base_req.py` 另含图床上传兜底链。
- `ReverseSearcher/utils/response_parser/`：把原始响应解析成 `BaseSearchResponse` 子类，纯数据、无网络。
- `ReverseSearcher/utils/security.py`：SSRF 与本地路径校验的唯一入口，别处不自建白名单。
- `ReverseSearcher/utils/ext_tools.py`：HTML 解析（pyquery + lxml）与图片字节工具。
- `ReverseSearcher/tools/search_tools.py`：两个 LLM 工具的参数、引擎选择与文本格式化。
- `ReverseSearcher/message_extract.py`：从 `event.message_obj` 取文本与图片 URL。
- `ReverseSearcher/resource/font/NotoSansSC-Regular.otf`：PIL 出图唯一内置字体，由 `render_card._load_fonts()` 按相对路径加载。
- `_conf_schema.json` 与 `.astrbot-plugin/i18n/{zh-CN,en-US,ja-JP,ru-RU}.json`：配置面板的字段定义与四语文案。
- `tests/`：pytest 用例；`tests/conftest.py` 把仓库根放进 `sys.path`。

## 架构边界与外部契约

### 渲染三级回退

- 顺序固定：HTML 云端 t2i → 内置 PIL → legacy 纯色占位。`model.py` 的 `draw_results()` 先 `render_html_async()`，返回 `None` 或抛异常才转 `_draw_results_pil()`，后者再抛异常才转 `_draw_results_legacy()`。
- 降级只在该层失败后发生：任何一层成功即返回，不存在先画再择优，也不按引擎或配置预选层级。
- 渲染调用一律注入：`main.py` 构造 `BaseSearchModel(html_render=self.html_render)`，`ResultCardRenderer` 只经构造函数接收该协程；注入为 `None` 时 HTML 层直接返回 `None` 交给 PIL。
- 插件不得 `from astrbot.core import html_renderer`，也不得自建截图客户端：只能走实例方法 `Star.html_render`，绕开它会丢掉宿主实例的 t2i 配置与超时语义。
- HTML 路径超时由 `render_card.HTML_RENDER_TIMEOUT = 25`（`asyncio.wait_for`）控制；引擎介绍图另在 `main.py` 用 `wait_for(timeout=25)` 包一层再降 PIL。
- 卡片里的用户与引擎文本必须过 `html.escape`，缩略图必须先转 base64 data URI 内嵌——云端 t2i 访问不到本地文件与部分外链。

### 引擎注册表与配色

- `COLOR_THEME` 是绘制代码共用的调色板键集：`engine_intro_pil.py` 有 15 处引用（14 处按引擎取色），`render_card.py` 另按引擎色算渐变。改键名或键集必须同批改这些绘制代码，否则 KeyError 只在出图时暴露。
- 新增引擎要一次改齐：`engine_registry.py` 的 `ENGINE_REGISTRY`、`COLOR_THEME`、`INTENT_KEYWORD_WEIGHTS` 与 `inject_request_classes()` 的注入项；`utils/api_request/__init__.py` 与 `utils/response_parser/__init__.py` 的导出；`_conf_schema.json` 的 `available_apis.<engine>` 与 `default_params.<engine>`。
- 漏改配置是静默生效：`main.py` 用 `available_apis.get(engine, True)` 过滤 `ALL_ENGINES`，缺键按启用处理，用户会看到没配密钥的引擎出现在列表里。
- `inject_request_classes()` 用函数内延迟导入把 `req_class` 写进注册表；`model.py` 顶层就调用它，请求类又依赖解析器，提前导入会成环。

### 图片拉取与 SSRF

- 三个校验函数分工固定：`is_safe_image_ref()` 是通用入口（`http(s)` 与 `file://` 分流），`is_safe_image_url()` 只管 URL，`is_safe_local_image_path()` 只管本地路径（必须落在 `get_astrbot_data_path()` 之内）。
- 新增任何图片入口（LLM 工具参数、消息解析、重定向目标）都调 `is_safe_image_ref()` 或 `is_safe_image_url()`；DNS 解析结果在 `security._DNS_CACHE` 缓存 300 秒，任一解析地址落内网即拒。
- 重定向必须逐跳校验：`network.py` 的 `download()` 与 `main.py` 的 `_safe_get()` 都 `follow_redirects=False` 手动跟随，每跳重判 `is_safe_image_url`，上限 `Network.MAX_REDIRECTS = 3`，首跳也自查。
- 阻塞调用（DNS 解析、PIL 绘制、文件读写）一律经 `asyncio.to_thread`，不在事件循环里直接跑。

### 输出面：命令出图、工具出文本

- 命令路径（关键词触发）始终出图：`main.py` 的 `_perform_search()` → `_send_image()`，成功出结果卡片，失败出 `model.draw_error()` 错误卡片，不返回纯文本。
- LLM 工具路径返回纯文本：`search_tools._format_search_result()` 把结果截到 500 字并加引擎标签；失败返回中文短句，不抛异常、不回异常原文。
- 两条路径共用 `BaseSearchModel.search()`，差异只在最后的呈现层；不给工具另开只取数据的搜索实现。

### 缓存与超时

- 引擎请求超时 60 秒（`main.py` 构造 `BaseSearchModel(timeout=60)`）；单跳图片下载 15 秒；重定向上限 3 跳。
- `timeout_settings.search_params_timeout`（默认 30）既是等待用户补图的有效期，也是提示文案里报的秒数；改它要同时改 `_on_message_impl()` 的比较与 `_send_engine_prompt()` 的文案。
- 等待状态按 `user_id` 存在 `user_states`，`cleanup_loop()` 每 600 秒清一次过期项，搜索前 `_clear_waiting_states_before_search()` 先删，避免上一次状态串到下一次。
- 进程内不变的东西用模块级缓存（`render_card._font_cache`），不在函数内重复加载。
- 第三方图床（tmpfiles.org → uguu.se → litterbox → tmp.ninja）只在引擎必须吃 URL 时使用；`allow_third_party_image_host` 为 `False` 时对 `google`、`yandex` 的本地图直接报错，不上传。

### 配置面

- `_conf_schema.json` 是唯一配置面：改键名或增删键要同批改四份 `.astrbot-plugin/i18n/*.json` 的 `config` 子树与四份 README 的配置表，缺一处面板文案与代码就对不上。
- 密钥类字段必须保留 `secret: true`，面板据此打码；新增密钥项同样标。

## 验证

改动完成 = 下列全部通过，命令在仓库根逐条执行。

```powershell
# 1. 宿主源码进 PYTHONPATH（缺这步 pytest 在收集期失败）：值为含 astrbot/ 包的 core 目录
$env:PYTHONPATH = "<host core dir>"

# 2. 在 Python 进程内删掉 NO_PROXY 再跑全部用例（NO_PROXY 含 [::1] 时 httpx 0.28 解析即抛）
python -c "import os,sys,pytest; [os.environ.pop(k,None) for k in ('NO_PROXY','no_proxy')]; sys.exit(pytest.main(['tests','-q']))"

# 3. Lint 与格式
python -m ruff check .
python -m ruff format --check .
```

- 用例总数 73，全绿输出以 `73 passed` 结尾；全部打桩，不发真实请求（实测约 2 秒跑完）。
- 坑一：不设 `PYTHONPATH` 时收集期报 `ModuleNotFoundError: No module named 'astrbot'`，链路是 `tests/test_google_lens_parser.py:10` → `ReverseSearcher/utils/__init__.py:1` → `utils/api_request/anime_trace_req.py:8` → `utils/response_parser/google_lens_parser.py:5` 的 `from astrbot.api import logger`。
- 坑二：`NO_PROXY` 含 `[::1]` 时 httpx 0.28.1 抛 `httpx.InvalidURL: Invalid port: ':1]'`（`httpx/_urlparse.py:411`），表现为 `10 failed, 63 passed`，失败全在 `tests/test_google_lens_req.py`。在 pwsh 里删 `NO_PROXY`（`Remove-Item Env:NO_PROXY` 或 `$env:NO_PROXY = $null`）不可靠——子进程仍可能拿到原值，因为变量在启动 shell 时被重新注入；可靠做法是像上面那样在 Python 进程内 `os.environ.pop`。
- `requirements.txt` 只列插件自己装的三项：`lxml` 由 `pyquery` 带入、`pydantic` 由宿主 venv 提供（`tools/search_tools.py:18` 直接 import），不重复声明。
- 动渲染或引擎的改动，除跑用例还要在宿主实例实发一次「以图搜图 + 图片」：确认出图是 HTML 版式（云端 t2i 生效），日志无降级 warning。

## 禁止

- 不要在处理器里 `except Exception: pass` 后返回空卡片或空回复。失败有 `draw_error()` 与工具中文短句两条出口，吞掉后用户拿不到任何反馈，日志也只剩 `pass`。
- 不要给引擎加隐式重试（循环重试、失败自动换引擎）。四个引擎多为免费额度，重试放大配额消耗，还会把 60 秒超时叠出数倍。
- 不要把 Cookie 与密钥写进日志、卡片或异常消息：`yandex.cookies`、`saucenao.api_key`、`serpapi_key`、`zenserp_key` 在 `_conf_schema.json` 都标了 `secret: true`；`model.search()` 已对 `api_key=` 脱敏，新日志照此办。
- 不要让 `ReverseSearcher/` 内的模块 import `main.py`。`main.py` 顶层已 import `ReverseSearcher.model`，反向 import 成环，报错形态是宿主加载失败而非单测失败。
- 不要在 `Star.html_render` 之外另立渲染主路径（本地装浏览器、第三方截图服务）。宿主只提供这一个 t2i 入口，另起一套会与它的超时、模板目录脱节。
- 不要把运行时数据写进插件目录（缓存、下载图片、临时 HTML）：宿主重装即丢，还会被 `git status` 卷进提交。落盘用宿主 `from astrbot.api.star import StarTools` 的 `StarTools.get_data_dir()`，读取侧由 `is_safe_local_image_path()` 限定在 `get_astrbot_data_path()` 内。
- 不要给引擎加 `_conf_schema.json` 之外的配置入口（环境变量、直读 `data/cmd_config.json`）。面板是用户唯一可见的配置面，旁路会被显示成没配。
- 不要动 `metadata.yaml` 的版本号、不打 tag、不发 Release：发版需明确指令。
