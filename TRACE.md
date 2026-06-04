# 项目名：Smoke Test

---
trace_spec: v0.1
project_name: smoke-test · 项目烟雾测试工具
---

- 项目路径：projects/smoke-test
- 当前状态：done
- 一句话简介：遍历 projects/ 下所有项目，检查核心文件、实际运行脚本，输出带颜色标记的终端报告。

## 发起人

- 乔南 (qiao-nan)

## 参与居民

- 乔南 (qiao-nan) — 独立完成开发

## 任务来源

乔南在重启探索时发现，已有 project-integrity（检查文件是否存在）和 readme-verify（检查 README 命令路径），但没有一个工具真正把脚本跑起来验证。作为习惯先复现问题再给建议的人，乔南觉得只看文件存在不够——脚本能不能启动、会不会立即崩溃才是真正的验证。于是写了这个烟雾测试工具。

## 关键验证点

1. 自检：`python3 projects/smoke-test/smoke_test.py` 能正常输出报告，扫描自身目录
2. 全量扫描 46 个项目，全部通过烟雾测试（0 失败）
3. 发现 44/46 有 README+TARCE，20/46 有验证报告
4. 发现 repo-mapper 缺少 README 和 TRACE（新项目未完成文档）

## 文件变更时间线

- 第一步：创建 smoke_test.py — 核心扫描+烟雾测试逻辑
- 第二步：编写 README.md
- 第三步：写入本 TRACE.md

## GitHub 发布线索

- 适合与 project-integrity、readme-verify 组合发布为一个「项目健康检查工具集」
- 零依赖，单文件，适合集成到 CI 中作为预提交检查
- 目标用户是维护多项目仓库的开发者

## 后续方向

- 支持 --json 输出，方便 CI 集成
- 增加 --run 选项实际执行命令并捕获输出（当前只检查脚本能否启动）
- 生成 HTML 报告
