# Project Saishi Nexus

Saishi Nexus is a high-performance, domain-centric technical resource aggregation and navigation system designed for developers, researchers, and IT infrastructure teams who need to manage, categorize, and rapidly access a large corpus of external technical references, documentation hubs, and toolchain endpoints. Unlike generic bookmark managers or simple link directories, Saishi Nexus treats each external resource as a first-class entity with rich metadata, status monitoring, and contextual tagging, enabling teams to build a curated, shareable, and machine-accessible knowledge periphery.

Target users include site reliability engineers maintaining distributed system documentation, technical writers curating API reference portals, DevOps leads orchestrating multi-environment toolchains, and open-source maintainers who need to provide downstream consumers with a stable, versioned list of upstream dependencies or related projects. The project solves the fundamental problem of link rot, context drift, and discoverability by providing a lightweight, self-contained static site generator that consumes a declarative YAML catalog and produces a searchable, filterable HTML dashboard, along with a JSON API for programmatic consumption. Saishi Nexus does not store or proxy content; it intelligently structures and presents the URIs that define your technical ecosystem.

## 功能概览

- **Declarative Resource Cataloging** – Define all external URIs in a single YAML manifest with support for categories, tags, operational status, and optional expiry dates, enabling version-controlled infrastructure-as-code for your reference architecture.

- **Automated Health Probes** – Periodic HEAD and GET checks against each registered endpoint with configurable timeout and retry policies, surfacing latency percentiles and HTTP status anomalies directly on the dashboard.

- **Tag-Based Filtering and Faceted Search** – Advanced client-side search engine that supports intersectional tag queries, full-text search over titles and descriptions, and regular expression filters for power users.

- **Static Site Generation with Zero Runtime Dependencies** – Build once, deploy anywhere. The output is a self-contained directory of HTML, CSS, and JavaScript assets that can be served from any web server, CDN, or even a local file system.

- **RESTful JSON API Endpoint** – Expose the entire catalog as a versioned JSON feed for integration with CI/CD pipelines, monitoring agents, or custom frontend overlays, with support for conditional requests using ETags.

- **Custom Metadata Attachment** – Attach arbitrary key-value metadata to each resource, such as internal owner, SLA tier, maintenance window, or upstream issue tracker, enabling fine-grained operational governance.

- **Snapshot Differencing** – Compare two catalog versions and generate a human-readable diff report showing added, removed, or changed URIs, essential for audit trails and change management processes.

- **Embeddable Widget Snippets** – Generate lightweight iframe-able or script-tag-able snippets that display a filtered subset of resources, allowing you to embed live resource lists into existing internal wikis or Confluence pages.

## 应用场景

- **Internal Developer Platform Documentation Hub** – An engineering organization maintains a central page that lists all internal microservice dashboards, logging frontends, metric stores, and CI runners. Saishi Nexus ingests the YAML catalog that SREs update via pull requests, and the generated static site becomes the single source of truth for developer onboarding and daily operations. Health probes immediately flag a degraded monitoring UI, allowing the team to proactively communicate outages.

- **Academic Research Reference Aggregation** – A research lab working on distributed systems curates a list of conference proceedings, arXiv feeds, institutional repositories, and simulation data endpoints. The tag-based search allows researchers to filter by year, topic, or author institution. The JSON API is consumed by a Jupyter notebook that automatically fetches the latest paper URIs for batch downloading and metadata extraction, significantly reducing manual literature review overhead.

- **Open-Source Dependency Mirror Management** – A maintainer of a large open-source project uses Saishi Nexus to track all official mirrors, package registry endpoints, and community-contributed toolchain installers. The snapshot differencing feature is used before each release to verify that no upstream mirror has been deprecated or changed its base URL, ensuring that the installation scripts in the project documentation remain valid across versions.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/saishi-nexus/core.git
cd core

# Install dependencies (requires Python 3.9+ and pip)
pip install -r requirements.txt

# Prepare your catalog YAML (copy the example and edit)
cp config/catalog.example.yaml config/catalog.yaml

# Generate the static site and JSON feed
python -m saishi_nexus build --source config/catalog.yaml --output dist/

# Preview the generated site locally (using Python's built-in HTTP server)
python -m http.server 8000 --directory dist/
# Navigate to http://localhost:8000 to view the dashboard
```

## 安装要求

| 依赖项 | 必需版本 | 说明 |
|--------|----------|------|
| Python | 3.9 - 3.12 | 核心运行时；3.13 目前未经过全面测试，但预期可工作 |
| pip | 21.0 或更高 | 用于安装 Python 包依赖；建议使用虚拟环境 |
| PyYAML | 6.0 或更高 | 解析 catalog YAML 文件；支持所有标准 YAML 1.2 特性 |
| aiohttp | 3.9.0 或更高 | 用于异步健康检查探针；支持 HTTP/2 和连接池复用 |
| markdown | 3.5.0 或更高 | 将资源描述中的 Markdown 字段渲染为 HTML；可选但推荐 |
| jinja2 | 3.1.0 或更高 | 模板引擎，用于生成静态 HTML 页面；支持自定义主题覆盖 |
| click | 8.1.0 或更高 | 命令行接口解析器；提供子命令和参数自动补全 |
| pytest | 7.0.0 或更高 | 仅开发测试需要；运行单元测试和集成测试套件 |
| black | 23.0.0 或更高 | 仅代码格式化需要；贡献者应使用 pre-commit 钩子 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户指南 | docs/user-guide/ | 如何编写 catalog YAML、如何自定义标签、如何使用搜索过滤器、如何解读健康状态面板 |
| 运维手册 | docs/operations/ | 如何配置健康检查的间隔和超时、如何集成 JSON API 到 Prometheus 或 Datadog、如何迁移现有书签数据 |
| 开发参考 | docs/development/ | 如何扩展自定义元数据验证器、如何添加新的输出格式（如 RSS）、如何编写插件钩子 |
| API 规范 | docs/api/ | JSON 响应的完整结构说明、ETag 缓存策略、分页参数（如果启用）、错误码语义 |
| 主题定制 | docs/theming/ | 如何覆盖默认 CSS 变量、如何替换 Jinja2 模板块、如何添加自定义 JavaScript 行为 |
| 贡献者指南 | CONTRIBUTING.md | 如何提交补丁、代码风格约定、commit message 规范、测试覆盖率要求 |

## 资源列表

本项目维护的资源网络涵盖多个技术领域，下列清单列出了当前纳入导航体系的核心外部参考节点。这些 URI 由项目运营团队定期审核，以确保其可用性和内容相关性。资源按功能领域分组，便于快速浏览。

基础设施与网络参考
- saishile.cn
- saishiyou.cn
- saishitai.cn
- saishiguan.cn
- saishizhong.cn
- saishizhan.cn

## 项目结构

```
saishi-nexus/
├── saishi_nexus/                     # 核心 Python 包
│   ├── __init__.py                  # 包版本和公开 API 导出
│   ├── cli/                         # 命令行子命令模块
│   │   ├── __init__.py
│   │   ├── build.py                # 'build' 命令实现，读取 YAML 并生成输出
│   │   ├── check.py                # 'check' 命令，手动触发健康探测并输出报告
│   │   └── diff.py                 # 'diff' 命令，比较两个 catalog 版本
│   ├── catalog/                     # 资源目录数据模型
│   │   ├── __init__.py
│   │   ├── models.py               # Pydantic 模型定义：Resource, Category, Tag
│   │   ├── loader.py               # YAML 加载与验证逻辑，包含自定义构造器
│   │   └── diff_engine.py          # 版本差异计算算法，基于哈希树
│   ├── probes/                      # 健康检查引擎
│   │   ├── __init__.py
│   │   ├── http_probe.py           # 异步 HTTP/HTTPS 探针，支持重定向跟踪
│   │   ├── tcp_probe.py            # TCP 端口连通性检查，用于非 HTTP 资源
│   │   └── scheduler.py            # 并发任务调度器，控制最大并行度和超时
│   ├── generators/                  # 输出生成器
│   │   ├── __init__.py
│   │   ├── static_site.py          # 渲染 Jinja2 模板，生成 HTML/CSS/JS
│   │   ├── json_feed.py            # 生成符合规范 JSON API 响应
│   │   └── widget.py               # 生成可嵌入的代码片段（iframe 和 script）
│   ├── templates/                   # Jinja2 模板文件
│   │   ├── base.html               # 基础布局，包含公共头部和脚本引用
│   │   ├── index.html              # 仪表板主页，含搜索栏和卡片网格
│   │   └── resource_detail.html    # 单个资源的详细视图，含完整元数据
│   └── utils/                       # 通用工具函数
│       ├── __init__.py
│       ├── validators.py           # URL 规范化、标签合法性检查
│       └── formatters.py           # 状态颜色映射、时间戳格式化
├── config/                          # 配置目录
│   ├── catalog.example.yaml        # 示例资源清单，含全部字段说明
│   └── settings.yaml               # 全局设置：探针超时、输出路径、缓存策略
├── tests/                           # 测试套件
│   ├── unit/                       # 单元测试，覆盖数据模型和工具函数
│   ├── integration/                # 集成测试，验证端到端构建流程
│   └── fixtures/                   # 测试用 YAML 样本和预期输出
├── dist/                            # 默认构建输出目录（git 忽略）
│   ├── index.html
│   ├── api/v1/catalog.json
│   └── static/                     # CSS、JS 和字体文件
├── docs/                            # 详细文档（参见上方文档导航）
├── scripts/                         # 辅助脚本
│   ├── pre-commit.sh               # Git pre-commit 钩子，运行 black 和 flake8
│   └── seed_catalog.py             # 从 CSV 或现有书签导入生成初始 catalog
├── requirements.txt                 # 生产依赖列表
├── requirements-dev.txt             # 开发额外依赖（测试、格式化、lint）
├── setup.py                         # setuptools 配置，支持 pip 安装
├── pyproject.toml                   # 项目元数据、black 和 pytest 配置
└── README.md                        # 本文件
```

## 贡献指南

1.  Fork 本仓库并创建您的功能分支。所有补丁必须基于 main 分支的最新 commit，并在提交前通过 `pre-commit` 钩子（运行 black、flake8 和 mypy）。请确保您的编辑器或 IDE 已配置为遵守 `.editorconfig` 中的缩进规则。

2.  新增或修改资源目录功能时，请先更新 `tests/unit/test_models.py` 和 `tests/integration/test_builder.py` 中的对应测试用例。任何新功能都必须包含正向和负向测试（例如无效 YAML、缺失必填字段、异常 URI 格式）。运行 `pytest tests/` 确保全部测试通过，且覆盖率不低于 92%。

3.  如果您的变更是针对健康检查探针（如添加新的协议支持或修改重定向策略），请在 `tests/integration/test_probes.py` 中使用 `pytest-mock` 模拟网络请求，避免对外部服务产生真实流量。提交前请手动运行 `python -m saishi_nexus check --config config/catalog.yaml` 以验证实际网络行为。

4.  文档更新与代码变更同等重要。如果您的 PR 添加了新命令行参数、修改了 JSON API 响应结构或更改了 YAML 模式，请同步更新 `docs/` 目录下的对应文档。用户指南中的示例命令必须经过实际执行验证。

5.  提交 commit 信息时，请遵循约定式提交规范：使用 `feat:`、`fix:`、`docs:`、`refactor:`、`test:` 等前缀，并在正文中清晰描述变更动机和影响范围。PR 标题应简洁概括变更内容，并在描述中引用相关 issue 编号（如适用）。

## 常见问题

**问：健康检查探针是否会影响被检测服务的性能？**
答：探针默认使用 HTTP HEAD 方法，仅获取响应头部，不下载响应体。HEAD 请求的资源消耗极小（等同于一次正常的 TLS 握手和 HTTP 往返）。对于不支持 HEAD 的端点，系统会回退到 GET 请求并设置 `Range: bytes=0-0` 头部，仅读取第一个字节。所有探针均受 `max_concurrent` 和 `per_host_delay` 全局设置限制，避免对同一域名造成突发流量。生产环境中，建议将探针间隔设置为不低于 5 分钟。

**问：如何将现有的浏览器书签或 Notion 数据库导入 Saishi Nexus 格式？**
答：项目提供 `scripts/seed_catalog.py` 辅助脚本。对于浏览器书签，请先将书签导出为 HTML 格式（大多数浏览器支持），然后运行 `python scripts/seed_catalog.py --from-bookmarks bookmarks.html --output config/catalog.yaml`。对于 Notion 或其他数据库，请导出为 CSV 文件，CSV 至少包含 `url`、`title`、`description` 三列，然后使用 `--from-csv` 参数。导入后请手动检查自动分类结果，并根据需要调整 tags 字段。

**问：生成的静态站点能否部署到 GitHub Pages 或 Cloudflare Pages？**
**答：完全可以。** `dist/` 目录是纯静态资产，不依赖任何后端服务。CI/CD 流程中，您可以在 GitHub Actions 中运行 `build` 命令，然后将 `dist/` 上传为 Pages 制品。JSON API 同样被包含在 `dist/api/` 中，因此站点完全自包含。对于需要动态健康状态更新的场景，可以设置一个定时触发的 GitHub Workflow 重新构建并提交新版本，这样每次状态变化都会反映在部署的站点上。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-07-06 00:37:02
