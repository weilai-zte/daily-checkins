# daily-checkins

日拱一卒打卡数据仓库。`data/checkins/` 下每条打卡一个 JSON 文件（文件名 `YYYY-MM-DDTHHMM.json`），
由 iPhone 快捷指令通过 GitHub Contents API 追加写入；网站日拱一卒页运行时读取展示。

字段：`day`（总天数）、`date`（打卡日期）、`raw`（打卡原文，站点端解析为四组条目与连续天数）。
