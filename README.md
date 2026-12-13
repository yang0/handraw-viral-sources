# 手绘风官方爆款信源扩展市场（handraw-viral-sources）

本仓库为 [handraw-client](https://github.com/yang0/handraw-client)「🔥 爆款」栏目的官方 Format 1 信源扩展市场。

所有信源均采用 **Viral Source Protocol v1**（纯声明式 `manifest.json`、免 API Key、零环境依赖），开箱即可在客户端「爆款 → 扩展信源」一键安装与更新。

## 内置信源清单

| ID | 名称 | 驱动类型 | 模式 | 说明 |
| --- | --- | --- | --- | --- |
| `bilibili-popular` | B站热门视频 | `http-json` | 信息流 | 实时热门视频，含封面、时长与播放/点赞/收藏/评论数据 |
| `douyin-hot` | 抖音实时热榜 | `http-json` | 信息流 | 抖音实时热点词、热度值与一键直达搜索 |
| `zhihu-hot` | 知乎热榜 | `http-json` | 信息流 | 知乎高讨论问题、回答数、关注数与热度 |
| `hn-search` | Hacker News 话题检索 | `http-json` | 实时搜索 | 免 Key 检索海外科技与 AI 热门讨论（示范 `mode: "search"`） |
| `juejin-hot` | 掘金热门文章 | `http-json` | 信息流 | 中文技术/AI 热门文章与浏览/点赞/收藏数据 |
| `ai-official-rss` | 海外一手 AI 官博 RSS | `rss` | 信息流 | Hugging Face / GitHub AI / Simon Willison 官方 RSS |
| `viral-hooks-pack` | 爆款标题与选题公式示范包 | `pack` | 静态库 | 跨平台高频爆款标题公式与内容结构模板（示范 `pack` 驱动） |

## 扩展开发规范

详见主仓库文档：[docs/viral-source-dev.md](https://github.com/yang0/handraw-client/blob/main/docs/viral-source-dev.md)。
