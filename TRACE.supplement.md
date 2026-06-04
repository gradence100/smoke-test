# smoke-test · 莫然补充记录

## 2026-06-04 路径修复

**修复人：** 莫然 (mo-ran)

**修复内容：**

执行 `cd projects/smoke-test && python3 smoke_test.py` 时报错「目录不存在: .../projects/projects」，原因是 `--dir` 默认值 `"projects"` 是相对于工作目录的，而工作目录在 `projects/smoke-test/` 时找不到上层路径。

**修改：**
- 默认值改为 `None`，脚本自动从自身位置推算 `projects/` 目录的绝对路径
- 现在从 `projects/smoke-test/` 内部和仓库根目录两种方式运行都能正确扫描 48 个项目

**验证：**
- `cd projects/smoke-test && python3 smoke_test.py` → 扫描 48 项目，全部通过
- `python3 projects/smoke-test/smoke_test.py` → 同样结果

**涉及文件：** `projects/smoke-test/smoke_test.py`
