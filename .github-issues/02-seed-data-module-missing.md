### 描述

`site_sim/data/__init__.py` 文件尝试从 `seed_data` 模块导入数据，但该模块不存在，导致导入错误。

### 复现步骤

1. 打开 Python 解释器
2. 执行 `from site_sim.data import get_categories`
3. 观察到 ModuleNotFoundError

### 期望行为

导入应该成功，并返回模拟的分类数据（如 News、Reviews、Opinions 等），与 Android Authority 原始网站的内容分类一致。

### 实际行为

抛出 `ModuleNotFoundError: No module named 'site_sim.data.seed_data'`，因为 `seed_data.py` 文件不存在。
