# job_search

> ⚠️ **已归档**：招聘采集部分已合并到 [arachno-spider/zhaopin](https://github.com/arachno-spider/zhaopin)
> （拉勾 + 腾讯招聘，Scrapy 2.x 重写）。本仓库仅保留 2019 年的历史实现。


垂直领域（就业）数据采集 demo —— 拉勾（`lagou`）与腾讯招聘（`tencent`）两个 Scrapy 爬虫，
基于 scrapy-redis 分布式调度，数据写入 MongoDB。

> 说明：仓库名沿用了当年“搜索引擎”的设想，但**搜索/索引部分并未实现**，这里只有采集端。
> 目标站点（拉勾、腾讯招聘）均已改版，代码基于 Scrapy 1.4，仅作参考。

## 运行

```bash
pip install -r spider/requirement.txt
cd spider/job
scrapy crawl lagou      # 或 scrapy crawl tencent
```

需要本地 Redis（调度/去重）与 MongoDB（存储）。

## 配置

环境变量（不设则用默认值）：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `REDIS_HOST` | `127.0.0.1` | Redis 地址 |
| `MONGO_USER` | 空 | MongoDB 用户名 |
| `MONGO_PASSWORD` | 空 | MongoDB 密码 |
| `LAGOU_EMAIL` | 空 | 拉勾登录邮箱 |
| `LAGOU_PASSWORD` | 空 | 拉勾登录密码 |

MongoDB 地址、端口、库名在 `spider/job/job/settings.py` 中配置。
