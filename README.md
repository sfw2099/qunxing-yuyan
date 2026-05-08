# 群星的寓言 — 崩坏：星穹铁道启示牌资源

![Cards](https://img.shields.io/badge/cards-14-blue)
![Source](https://img.shields.io/badge/source-崩坏星穹铁道WIKI-orange)

> 来自《崩坏：星穹铁道》1.6 版本网页活动「群星的寓言」的 14 张启示牌高清图像。

## 内容

| 项目 | 数量 |
|------|------|
| 启示牌 | 14 张 |
| 图像格式 | PNG（原始分辨率） |
| 数据格式 | JSON |

## 卡牌列表

| 角色 | 角色 |
|------|------|
| 镜流 | 托帕&账账 |
| 姬子 | 花火 |
| 真理医生 | 阮•梅 |
| 丹恒•饮月 | 三月七 |
| 布洛妮娅 | 罗刹 |
| 黑天鹅 | 卡芙卡 |
| 银枝 | 景元 |

## 文件结构

```
群星的寓言/
├── 群星的寓言.json    ← 全部卡牌数据 JSON
├── README.md         ← 本文件
└── images/
    ├── 镜流.png
    ├── 姬子.png
    ├── 真理医生.png
    ...
    └── 景元.png
```

## JSON 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `game` | string | 活动名称（群星的寓言） |
| `source` | string | 数据来源 URL |
| `total` | int | 卡牌总数（14） |
| `cards` | array | 卡牌列表 |
| cards[].`character` | string | 对应角色名称 |
| cards[].`image_path` | string | 图像文件相对路径 |

## 数据来源

- 图像来自 **崩坏星穹铁道WIKI_BWIKI_哔哩哔哩**
- 页面：[「群星的寓言」](https://wiki.biligame.com/sr/「群星的寓言」)
- 所有图像版权归 © 上海米哈游影铁科技有限公司 所有

## License

The data and code in this repository are provided for reference and research purposes only.
