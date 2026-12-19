# CZSC 开发与验收

围绕用户要改变的行为交付实现和可复现的验证。自主定位、修改和复测，直到满足验收标准。受阻时先完成独立部分，说明剩余缺口。

- 用 uv 管理环境。开发依赖可用 `uv sync --extra dev` 安装。格式和工具配置以 `pyproject.toml` 为准。
- 核心接口见 `czsc/core.py`。保持 Rust 优先和 Python 回退。涉及两种实现的改动，用相同输入核对默认路径和 `CZSC_USE_PYTHON` 强制路径，记录实际覆盖的后端。
- 信号沿用 `czsc/signals/` 的分类、版本化命名和[信号规范](https://s0cqcxuy3p.feishu.cn/wiki/wikcnCFLLTNGbr2THqo7KtWfBkd)。保持既有信号兼容，新增或修改的信号要有测试。
- 测试放在 `test/test_*.py`。模拟行情统一由 `czsc.mock` 生成，避免硬编码。可用 `generate_symbol_kines` 生成行情、`format_standard_kline` 转换为 RawBar、`BarGenerator` 合成周期。真实数据沿用 DataClient 和缓存机制。
- 用 `uv run pytest` 运行相关测试，按影响范围扩大回归。修复缺陷时验证原失败场景和相邻边界，报告结果和未覆盖项。
