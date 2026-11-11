# 数据资源来源存档与旧地址兼容

[项目首页](../README.md) · [主站数据资源](https://mmifusion.github.io/datasets.html) · [历史目录](CATALOG.md) · [贡献说明](CONTRIBUTING.md) · [版权与使用说明](COPYRIGHT.md)

完整数据资源页面已迁入主站。日常更新请修改 [MMIFusion.github.io/data/datasets.json](https://github.com/MMIFusion/MMIFusion.github.io/blob/main/data/datasets.json)，参阅 [主站维护说明](https://github.com/MMIFusion/MMIFusion.github.io/blob/main/docs/DATASETS.md)。本目录保留整合时的资料与原图，不再单独维护另一套前端。

## 目录结构

```text
docs/
├── README.md                 本目录说明
├── index.html                旧地址兼容入口，保留查询参数与条目深链接
├── CATALOG.md                整合时的数据资源目录存档
├── CONTRIBUTING.md           资源补充与勘误说明
├── COPYRIGHT.md              MIT 许可范围与第三方版权说明
├── data/datasets.json        整合时的数据存档
├── assets/                   原站样式、脚本、图标及原图，保留旧链接
├── scripts/                  历史内容处理工具
├── source/original.html      原始 HTML 存档
├── .nojekyll                 静态文件发布标记
└── .gitignore                本目录的忽略规则
```

GitHub Pages 继续从 `main` 分支的 `/docs` 发布。`index.html` 自动将访问者带到主站 `datasets.html`，保留 `#dataset=…` 和查询参数，并将旧 `#about` 映射到主站收录说明。无 JavaScript 时提供可点击的主站入口。

## 后续更新

新增资源、勘误、原图和界面改动统一提交到主站仓库。保留已有条目的 `id` 和全部作者信息。不要删除这里的原图或重用旧条目 ID，以免影响历史引用；旧仓库中的未处理反馈可继续作为来源，在主站完成对应修正。

## 历史工具与原稿

- `scripts/build_catalog.py`：读取 JSON 生成 Markdown 目录，仅依赖 Python 标准库。
- `scripts/import_source.py`：从 `source/original.html` 重新提取数据，需要 `beautifulsoup4`。会覆盖 JSON，不用于常规增量更新。
- `scripts/cache_images.py`：根据 JSON 中的原始图片 URL 下载图片，更新本地路径，保留下载字节，不裁剪或改色。需要网络。
- `source/original.html`：最初提供的完整 HTML，保留原文及文末推荐，用于核对和追溯；不会随 JSON 修改自动同步。

脚本通过自身路径定位 `docs/`，也可从其他工作目录调用。

正式 MIT 许可证位于仓库根目录 [LICENSE](../LICENSE)，其余网站与维护资料集中在本目录。
