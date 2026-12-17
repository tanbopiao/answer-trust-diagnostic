# Answer Trust Diagnostic Package

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
Run a health-check on your **AI assistant's answer verifiability** — locally,
read-only. Can the people who receive your assistant's answers verify them
before acting? **No secret values and no file contents ever leave your
machine.** The report contains only filenames, counts, booleans and
recommendations.


## Agent 一键接入

给智能体/Agent 用的最短路径：

```bash
# 1. 安装
git clone https://github.com/tanbopiao/answer-trust-diagnostic.git && cd answer-trust-diagnostic

# 3. 验证（从源码克隆本仓后）
# 见 README 快速开始
```

完整自装手册（环境确认 → 安装 → 接入方式 → 验证 → 常见问题）见 **[docs/agent-setup.md](docs/agent-setup.md)**；何时用哪个组件见根目录 `SKILL.md`。
## What it checks

- **Citation requirement** — does the system prompt ask the model to cite the
  source document/section for every answer?
- **Source metadata threading** — does the retrieval pipeline pass source
  metadata (document, section, version) alongside the retrieved text?
- **Abstention policy** — what does the assistant say when the knowledge base
  has no answer: an explicit "not found" or a confident guess?
- **Confidence gating** — is there a retrieval-score threshold before the
  model answers?

## Quick start (2 steps)

Requires Python 3.8+. **No dependencies** — standard library only.

1. Point it at the directory where your assistant's code and prompts live:

   ```bash
   python trust_diagnose.py /path/to/your/assistant
   ```

2. Open `trust_diag_reports/trust_diagnostic_report.md`.

## Fix verification: finding IDs and before/after comparison

Every finding carries a stable ID (e.g. `TRUST-NO-CITATION-PROMPT`,
`TRUST-SOURCE-NOT-PASSED`, `TRUST-NO-ABSTAIN`) and a rough self-fix effort
estimate in person-hours. After fixing, re-run with
`--compare trust_diag_reports/trust_diagnostic_report.json`: the report lists
**resolved**, **new**, **severity changes** and **persisting** findings. Use
"high N→0" as the acceptance criterion instead of a gut feeling.

## Sharing the report

Send `trust_diagnostic_report.md` (or the `.json` file) to
**195162494@qq.com** — individuals and companies welcome. We will return a
written assessment of what your setup needs and how we would fix it.

## License

MIT — see [LICENSE](LICENSE).

## MCP / Skill 封装

- **MCP**：`pip install mcp && python mcp_server.py`（stdio 传输），暴露只读体检工具；门面依赖 `mcp>=1.0`，诊断内核保持纯标准库。
- **Skill**：仓库根目录带 `SKILL.md`（Agent Skills 格式），可直接挂入支持技能的智能体。

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is answer-trust-diagnostic?**
Answer Trust Diagnostic Package (answer-trust-diagnostic) — Run a health-check on your AI assistant's answer verifiability — locally, read-only. Can the people who receive your ass. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
