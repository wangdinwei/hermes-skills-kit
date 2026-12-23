# AI Application Engineering Notes

> 从 demo 走到生产，中间有 24 个坑。这是踩过之后逐条写下来的记录：AI 流水线怎么不崩、前端为什么不动、时间为什么差 8 小时。

写给谁：正在把 AI 功能塞进真实产品的人。每条都是**症状 → 根因 → 修法**，不是原理科普。

---

## 一、AI 流水线健壮性

模型不会稳定输出，流水线必须假设它随时会崩。

| 条目 | 症状 |
|---|---|
| [ai-json-response-resilience](ai-json-response-resilience) | 模型返回的 JSON 解析失败：多层兜底（标准解析 → 正则提取 → 自动修复 → 回问模型） |
| [ai-pipeline-json-parse-retry-fallback](ai-pipeline-json-parse-retry-fallback) | 结构化输出失败时的三级提示词降级，别第一次失败就整条流程作废 |
| [ai-pipeline-quality-fix-systematic](ai-pipeline-quality-fix-systematic) | 产出质量不稳时的系统化排查顺序，避免「改一个参数试一次」 |
| [ai-pipeline-rogue-data-defense](ai-pipeline-rogue-data-defense) | 脏数据 / 越界数据从上游冲进生产库时的防御与清理 |
| [ai-pipeline-subprocess-debug-checklist](ai-pipeline-subprocess-debug-checklist) | 子进程（ffmpeg 等）静默失败，日志里什么都没有 |
| [async-step-api-conversion](async-step-api-conversion) | 长耗时步骤同步执行 → 反代超时（502/524）。改成「立即返回 + 后台跑 + 轮询」 |

## 二、AI 内容生产的工程侧

模型能出内容，不等于能批量、稳定、可控地出内容。

| 条目 | 症状 |
|---|---|
| [ai-music-video-production](ai-music-video-production) | 一首歌做 MV 的全链路：分镜、出图、运镜、字幕卡点 |
| [ai-music-two-lane-production](ai-music-two-lane-production) | 人声与伴奏分两条腿生成再适配，解决「伴奏单薄、和人声打架」 |
| [ai-multi-recommendation-with-direction-rotation](ai-multi-recommendation-with-direction-rotation) | 一次性给多个方案时，方案之间开始重复、跑偏 |
| [ai-platform-engine-integration](ai-platform-engine-integration) | 把第三方 AI 平台当引擎接进自己的产品：鉴权、配额、失败重试、降级 |

## 三、前端陷阱（Flask / Jinja2 / Bootstrap / 原生 JS）

这些坑的共同点：**代码看起来没错，效果就是不对。**

| 条目 | 症状 |
|---|---|
| [bfcache-fixed-panel-bug](bfcache-fixed-panel-bug) | 返回/前进后固定定位面板莫名出现（浏览器 bfcache 还原 DOM） |
| [bootstrap-display-important-override-inline](bootstrap-display-important-override-inline) | JS 设了 `style.display='none'`，元素还在（框架的 `!important` 赢了内联） |
| [css-grid-flex-card-equal-height](css-grid-flex-card-equal-height) | Grid 里子元素是 flex 时，卡片高度不齐 |
| [aspect-ratio-height-percentage-not-working](aspect-ratio-height-percentage-not-working) | `aspect-ratio` 配 `height:100%` 不生效 |
| [ajax-inline-js-event-binding](ajax-inline-js-event-binding) | `innerHTML` 替换内容后，里面的事件全失效 |
| [consolidate-duplicate-event-handlers](consolidate-duplicate-event-handlers) | 同一个按钮有多套事件实现，只有部分页面生效 |
| [admin-json-editor-to-visual-list-editor](admin-json-editor-to-visual-list-editor) | 后台还在让人手写 JSON，改成可视化列表编辑 |
| [chinese-char-redirect-corruption](chinese-char-redirect-corruption) | `redirect()` 里带中文参数，落地后变成乱码 |

## 四、时间、状态与心跳

| 条目 | 症状 |
|---|---|
| [backend-time-format-avoid-js-timezone](backend-time-format-avoid-js-timezone) | 全站时间差 8 小时 / 时区反复出错。结论：服务端格式化好再下发 |
| [activity-heartbeat-polling-pattern](activity-heartbeat-polling-pattern) | 心跳 + 轮询的设计：什么时候算「还活着」、什么时候算「卡死」 |

## 五、AI 行业与工程方法

| 条目 | 内容 |
|---|---|
| [ai-agent-landscape-research](ai-agent-landscape-research) | 主流 AI Agent 产品的能力对比与工程手段拆解 |
| [ai-industry-intel](ai-industry-intel) | 判断一条 AI 新闻/工具是否值得投入的核查方法 |
| [ai-content-labeling-cn](ai-content-labeling-cn) | 国内平台（抖音/小红书/B站）AI 生成内容的合规标注要求 |
| [ai-engineer-self-evolution](ai-engineer-self-evolution) | 用 bug 记录驱动工程能力沉淀的方法（含本仓库的由来） |
| [adversarial-review-fix-loop](adversarial-review-fix-loop) | 多轮「独立复核员挑刺 → 修 → 复送」直到签收的硬门槛流程：不加分规则、并行修复、证据纪律 |

---

## 怎么读

每个目录是一份独立手册（`SKILL.md`，原本是写给 AI 助手的执行指令，格式对人同样可读）：

```
目录名/
├── SKILL.md          # 症状 / 触发条件 → 根因 → 修法 → 验收
└── references/       # 可选：参数表、对比数据、案例
```

**读法：先看开头的「症状」，对上了再往下读。** 这是排障手册，不是教程。

## 关于

作者：[Dingwei Wang (@wangdinwei)](https://github.com/wangdinwei)

做过的事：一套 65k 行 Python 的 AI 内容生产平台（11 步全流程、2484 个路由、32 张表、积分计费、微信支付、客服接管、多 worker 异步队列），以及十几个 AI Agent 实例的长期运维。这里记的都是自己踩出来的。

可承接：AI 应用开发、系统重构与排障、自动化交付。**远程 / 项目制**。

## License

MIT — see [LICENSE](LICENSE).

<sub>所有示例中不含任何密钥、内网地址或客户数据。</sub>
