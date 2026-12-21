# AIMeter

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**AI にかかるコスト、生み出す成果、そして計算資源とモデル利用を成功した成果に変える効率を測定します。**

> この文書は英語版 [README](README.md) の翻訳による要約です。内容は英語版が優先されます。最終同期日：2026-12-21。ネイティブ話者による改善を歓迎します。

Beta · Apache-2.0 · Python 3.11〜3.13 · 最新版：[![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/)

## 概要

AIMeter は、モデル、エージェント、ツール、検索システム、ワークフロー、インフラ向けの、ベンダー中立でローカルファースト、オフラインでも使える AI FinOps・計測ツールキットです。トークンは成果ではありません。AIMeter はポータブルな利用記録を保存し、実測値、プロバイダ報告値、利用者の入力値、計算値、配賦値、推定値、予測値を区別します。パッケージ名は `aimeter-oss` です（旧名 `openaimeter` は非推奨の互換レイヤーとして残っています）。

このプロジェクトは [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) エコシステムの一部で、単独でも利用できます。Linux of AI は独立したオープンソースプロジェクトであり、Linux Foundation との提携・承認・後援の関係はありません。

## 機能

- モデル、エージェント、ツール、検索、インフラ、成果、予算、価格、最適化のイベントを表すバージョン付きの利用記録
- `Decimal` による正確なコスト計算：プロバイダ API 利用、ローカル推論の推定、配賦、予算、予測、削減額
- 完全性を意識した集計：コストや成果が欠けていれば「不明」のままで、完全な合計、予算判定、成功あたりコストにはなりません
- 成功した成果あたりのコスト、プロバイダ別レポート、成果レポート、異常検知レポート、CSV エクスポート
- ローカルの JSONL と SQLite ストレージ。出典を明記したバージョン付きのローカル価格表
- OpenTelemetry 互換のフィールド対応付け（W3C の trace/span フィールド）と、FOCUS を参考にしたエクスポート

## インストール

```bash
pip install aimeter-oss
```

## クイックスタート

```bash
aimeter validate examples/provider_api/usage.json
aimeter ingest examples/provider_api/usage.json --database build/meter.db
aimeter summarize --database build/meter.db
aimeter report cost-per-success --database build/meter.db
```

## 制限事項

- 計算されたコストは請求書で確認されたコストではありません。価格表は古くなることがあり、Beta 版には架空のサンプル価格しか含まれません。
- 予測した削減額は実現した削減額ではなく、API の成功は自動的にビジネス上の成功を意味しません。
- AIMeter は予算を評価するだけで、自ら強制はしません。
- OpenTelemetry や FOCUS への完全な準拠はうたっていません。FOCUS エクスポートは実験的です。
- 1.0 までにスキーマと API が変わる可能性があります。

## セキュリティ

公開済みのセキュリティアドバイザリはありません。

脆弱性は Security タブの **Report a vulnerability**（GitHub の非公開脆弱性報告）からご報告ください。公開 issue は使わないでください。詳しくは [SECURITY.md](SECURITY.md) をご覧ください。

## 完全なドキュメント（英語）

コマンド、設定、API、制限事項の全体は英語版 [README](README.md) をご覧ください。

## ライセンス

[Apache License 2.0](LICENSE) で提供されています。
