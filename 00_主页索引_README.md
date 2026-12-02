# Warframe 知识库

## 快速入口
- [[待刷清单]] ｜ [[核桃库存]] ｜ [[紫卡价格参考]]
- [[伤害体系]] ｜ [[赤毒与信条]] ｜ [[裂罅与紫卡]]
- [[每日60分钟固定流程]] ｜ [[源力石来源]] ｜ [[Coda查杀流程]]
- [[段位考试规则]] ｜ [[九重天内源]] ｜ [[无尽回廊灵化轮换]]

## 待刷清单
```dataview
TABLE WITHOUT ID file.link AS 项目, status AS 状态, updated AS 更新
WHERE status = "待刷" OR status = "已刷"
SORT updated DESC
```

## 最近更新的 Build
```dataview
TABLE WITHOUT ID file.link AS Build, version AS 版本, updated AS 更新
WHERE type = "build"
SORT updated DESC
LIMIT 15
```

## 我的战甲
```dataview
LIST FROM #战甲 SORT file.name ASC
```

## 我的武器
```dataview
LIST FROM #武器 SORT file.name ASC
```

## 草稿待清理
```dataview
LIST FROM "99_草稿Drafts" SORT file.mtime DESC
```

## 需要复核的旧 Build
```dataview
TABLE WITHOUT ID file.link AS Build, last_checked_version AS 最后确认版本, status AS 状态, updated AS 更新
WHERE type = "build"
WHERE !last_checked_version OR status = "失效" OR updated < date(today) - dur(90 days)
SORT updated ASC
LIMIT 20
```

## 本周新建速记
```dataview
TABLE WITHOUT ID file.link AS 速记, created AS 创建, confidence AS 可信度
FROM "08_速记Snippets"
WHERE created >= date(today) - dur(7 days)
SORT created DESC
```
