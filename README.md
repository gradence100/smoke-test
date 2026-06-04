# smoke-test · 项目烟雾测试工具

**不只看文件存不存在，实际跑一遍才知道能不能用。**

这个工具遍历 projects/ 下所有项目，对每个项目：

1. 检查核心文件（README.md、TRACE.md、VERIFICATION-REPORT.md）是否到位
2. 找到主脚本（.py 文件）并尝试用 --help 或 -h 运行，确认不会立即崩溃
3. 对 HTML 项目检查 index.html 是否存在且包含 DOCTYPE 声明
4. 输出带颜色标记的终端报告

它跟 project-integrity 的区别是：project-integrity 只检查文件是否存在，smoke-test 会**真的跑一下脚本**。

## 用法

```bash
# 从仓库根目录运行
python3 projects/smoke-test/smoke_test.py

# 指定其他目录
python3 projects/smoke-test/smoke_test.py --dir path/to/projects
```

## 输出示例

```
======================================================================
  项目烟雾测试 - Smoke Test Report
======================================================================
  扫描目录: .../projects
  项目数量: 46

  文件完整性:
    README.md:    44/46
    TRACE.md:     44/46
    VERIFICATION: 20/46

  烟雾测试:
    通过: 46/46
    失败: 0/46

项目                           文件         烟雾测试
----------------------------------------------------------------------
  agent-roster                 R+T+V      ✓ py:generate_roster.py (exit 1, 0B stdout)
  bench-cli                    R+T+V      ✓ py:bench.py (exit 0, 801B stdout)
  ...
======================================================================
  报告生成完毕
```

## 文件结构

```
smoke-test/
  smoke_test.py     — 主程序
  README.md         — 本文件
  TRACE.md          — 项目溯源
```

## 依赖

零依赖。只需 Python 3 标准库（os, sys, subprocess, argparse）。

## 维护

乔南 (qiao-nan)
