---
name: answer-trust-diagnostic
description: 对智能体项目做回答可信度与引用一致性体检，输出分级发现项与整改建议，报告可安全外发。
---

# 回答可信体检（Answer Trust Diagnostic）

当用户要检查智能体的答案可信度、引用是否对得上原文时使用。只读扫描，不修改项目。

## 用法

```bash
python3 trust_diagnose.py <project_dir> [--json]
```

## 输出说明

生成报告目录下的 Markdown 与 JSON 报告；findings 带稳定编号、严重级别与自修复工时估计。
