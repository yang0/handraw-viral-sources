# 手绘风官方爆款信源扩展市场（handraw-viral-sources）

本仓库为 [handraw-client](https://github.com/yang0/handraw-client)「🔥 爆款 → 信源扩展库」的官方 Format 1 信源市场。

**收录原则**：全部信源均为**真实、在线、免 API Key、带原链接**的一手公开接口或官方 RSS，零静态假数据、零环境依赖。

## 官方信源清单（12 路实测可用）

| ID | 名称 | 驱动 | 模式 | 数据与特点 |
| --- | --- | --- | --- | --- |
| `bilibili-popular` | B站热门视频 | `http-json` | 信息流 | 实时热门视频、高清封面、时长、播放/点赞/收藏/评论 |
| `douyin-hot` | 抖音实时热榜 | `http-json` | 信息流 | 实时热点词、热度值、封面与搜索直达 |
| `zhihu-hot` | 知乎热榜 | `http-json` | 信息流 | 高讨论问题、热度、回答数、关注数与问题原链 |
| `weibo-hot` | 微博热搜 | `http-json` | 信息流 | 实时热搜榜、热度值、标签与热搜直达 |
| `baidu-hot` | 百度实时热搜 | `http-json` | 信息流 | 全网大众实时热点与搜索直达 |
| `juejin-hot` | 掘金热门文章 | `http-json` | 信息流 | 中文开发者与 AI 实战热门文章、浏览/点赞/收藏 |
| `cn-tech-rss` | 中文科技与商业 RSS | `rss` | 信息流 | 36氪 / 少数派 / IT之家 / 爱范儿 / 阮一峰博客 |
| `hn-search` | Hacker News 话题深挖 | `http-json` | 关键词检索 | 免 Key 检索海外科技与 AI 高赞讨论（带分数与评论数） |
| `github-search` | GitHub 热门开源检索 | `http-json` | 关键词检索 | 按关键词与 Star 数检索爆款开源项目 |
| `devto-top` | DEV.to 本周热门文章 | `http-json` | 信息流 | 海外高赞技术/AI 实战文，带封面与点赞/评论 |
| `ai-official-rss` | 海外一手 AI 官博 RSS | `rss` | 信息流 | OpenAI / Google DeepMind / Hugging Face / GitHub AI / Simon Willison |
| `ai-media-rss` | 海外 AI 媒体与新品榜 | `rss` | 信息流 | The Verge AI / TechCrunch AI / Product Hunt |

## 扩展开发规范

详见主仓库文档：[docs/viral-source-dev.md](https://github.com/yang0/handraw-client/blob/main/docs/viral-source-dev.md)。
