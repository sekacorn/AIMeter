# AIMeter

<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**衡量 AI 的花费、产出，以及把算力和模型用量转化为成功结果的效率。**

> 本文是英文 [README](README.md) 的翻译摘要，内容以英文版为准。最后同步：2026-12-21。欢迎母语使用者改进译文。

Beta 版 · Apache-2.0 · Python 3.11–3.13 · 最新版本：[![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/)

## 概述

AIMeter 是一个与供应商无关、本地优先、可离线使用的 AI FinOps 与度量工具包，适用于模型、智能体、工具、检索系统、工作流和基础设施。令牌不等于结果：AIMeter 记录可移植的用量记录，并区分实测、提供商报告、用户提供、计算、分摊、估算和预测的数值。包名为 `aimeter-oss`（旧名 `openaimeter` 作为已弃用的兼容层保留）。

本项目是 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 生态的一部分，可独立使用。Linux of AI 是独立的开源项目，与 Linux 基金会没有任何隶属、认可或赞助关系。

## 功能

- 带版本的用量记录，覆盖模型、智能体、工具、检索、基础设施、结果、预算、定价和优化事件
- 使用 `Decimal` 精确计算提供商 API 用量、本地推理估算、分摊、预算、预测和节省
- 感知完整性的汇总：缺失的成本或结果保持为“未知”，不会变成完整的总额、预算结果或每次成功成本
- 每次成功结果的成本、提供商报告、结果报告、异常报告和 CSV 导出
- 本地 JSONL 与 SQLite 存储；版本化、注明来源的本地定价表
- 与 OpenTelemetry 兼容的字段映射辅助（W3C trace/span 字段）和参考 FOCUS 的导出辅助

## 安装

```bash
pip install aimeter-oss
```

## 快速开始

```bash
aimeter validate examples/provider_api/usage.json
aimeter ingest examples/provider_api/usage.json --database build/meter.db
aimeter summarize --database build/meter.db
aimeter report cost-per-success --database build/meter.db
```

## 局限与边界

- 计算出的成本不等于发票确认的成本；定价表可能过时，Beta 版只附带虚构的示例定价。
- 预测的节省不等于已实现的节省；API 调用成功不自动等于业务成功。
- AIMeter 只评估预算，不会自行执行预算。
- 不声称完全符合 OpenTelemetry 或 FOCUS；FOCUS 导出是实验性的。
- 1.0 之前 schema 和 API 可能变化。

## 安全

尚未发布任何安全公告。

报告漏洞：请在 Security 标签页使用 **Report a vulnerability**（GitHub 私密漏洞报告），不要提交公开 issue。详见 [SECURITY.md](SECURITY.md)。

## 完整文档（英文）

命令、配置、API 和全部局限说明请见英文 [README](README.md)。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
