### 描述

缺少新闻分类页面。原始网站在 `/news/` 路径下有专门的新闻聚合页面，支持按话题筛选。

### 复现步骤

1. 在导航菜单中点击 "News"
2. 观察页面内容

### 期望行为

新闻页面应展示：
- "News" 大标题
- 话题筛选器（带圆形图标）：Audio、Computing、Gaming、General technology、Mobile、Smart home、Streaming and entertainment、Wearables and health
- 一篇精选新闻（大卡片格式）
- 新闻文章列表，每条包含：缩略图、标题、作者、发布时间（如 "32 minutes ago"）、评论数

同样缺少其他分类页面如 Opinions（`/opinions/`）、Reviews（`/reviews/`）、Best Products、Guides 等。

### 实际行为

没有任何分类页面的模板或路由。
