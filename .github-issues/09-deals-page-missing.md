### 描述

缺少优惠交易页面。原始网站在 `/deals/` 路径下有一个产品优惠聚合页，展示各类电子产品的折扣信息。

### 复现步骤

1. 在导航菜单中点击 "More" > "Deals"
2. 或直接访问 `/deals/`
3. 观察页面内容

### 期望行为

优惠页面应展示：
- "Hottest deals right now" 标题
- 页面描述及 DealHunt 链接
- 分类筛选按钮：All、Audio & Sound、Computing、Batteries & Power、Video & Television、Other、Mobile Devices
- 产品卡片网格，每张卡片包含：
  - 产品图片
  - 折扣百分比徽章（如 "24% off"）
  - 当前价格和原价（带删除线）
  - 发现时间（如 "18h ago"）
  - 产品名称
  - 价格低位提示（如 "At 90-day low price"）
  - 零售商标签（如 "Amazon"）

### 实际行为

没有优惠页面的模板、路由或产品数据。
