---
id: LN-NNNN                       # 中英文两版同一个编号；文件名 articles/YYYY/MM/LN-NNNN-英文短名.zh.md
title: 一句话说清楚得到了什么          # 30 字以内
subtitle: 标题下面那行：在什么机器上、和谁比、关键的数  # 可选，70 字以内，比标题长
date: YYYY-MM-DD                  # 发布日期，和所在的 YYYY/MM 目录一致
updated: YYYY-MM-DD               # 最后一次改动的日期
type: 测量                        # 测量 / 对比评测 / 方法 / 复现 / 结论 / 推测
category: model-testing           # model-engineering（模型改造）/ model-testing（模型实测）
confidence: 已证实                # 已证实 / 初步 / 推测
topics: [Engine performance]    # 用英文，取值见 README
models: []
hardware: M3 Ultra 256 GB         # 只写芯片和内存；几台机器写成列表；只用云端接口时写 cloud
sources: []                       # 只放公开能打开的 https 链接
supersedes: []                    # 这篇顶替的旧文章
datasets: []                      # data/datasets.yml 里的题集编号
# cover: ../../../assets/LN-NNNN/cover.webp  # 可选：列表卡片的封面，16:9，图上不带标题字
# hero: ../../../assets/LN-NNNN/hero.webp    # 可选：文章页最上面的头图，可以带标题；不填就用 cover
# og: ../../../assets/LN-NNNN/og.png         # 可选：分享卡片，1200×630；不填就用 cover
lang: zh
summary: 一句话摘要
---

## 结论

- 不超过三条，每条带关键的数。

## 数据

| 场景 | 改前 | 改后 |
|---|---|---|
| 例子 | 0 | 0 |

数据文件放 `data/LN-NNNN/`，两种语言共用。配图放 `assets/LN-NNNN/`，正文里用相对路径引用（从这篇文章出发是 `../../../assets/LN-NNNN/文件名`），写成 Markdown 的图片语法；英文版要用不同的图时，文件名加 `-en` 后缀。表里的数字中英文两版要一模一样（检查会逐个核对）。

## 怎么测的

硬件、软件版本、模型、题集、跑了几遍、怎么算分。

## 怎么复现

读者照着能重跑的步骤：装什么、下什么、跑什么命令。

## 局限

次数、机器、没覆盖的情形。

## 变更记录

- YYYY-MM-DD：首发。
