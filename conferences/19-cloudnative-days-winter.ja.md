---
event: "CloudNative Days Winter 2026"
date: "2026-11-18 → 2026-11-19"
organizer: "CloudNative Days"
evidence_type: "Program and selected presenter slides"
primary_source: "https://cloudnativedays.jp/cndw2026"
evidence_cutoff: "2026-11-30"
last_verified: "2026-11-30"
language: "ja"
---

# CloudNative Days Winter 2026

[English](19-cloudnative-days-winter.md)

**資料の確認状況:** プログラム・登壇者公開スライド（一部）

## 内容と実務上の読みどころ

公式概要ではGKEとOpenTelemetryでのエージェント運用、SBOMの不足項目、出力だけに頼らないエージェント評価を扱う。録画は参加登録経由。

### 注目した3セッション（公式概要）

- **エージェント基盤:** GKEの実装例では、実行隔離・権限・通信・状態・可観測性を別々に設計し、OpenTelemetryで運用の状態を捉える。
- **SBOM:** 自動生成だけでは埋まらない項目を、ビルド情報、署名、判断が必要な情報に分けて管理する。
- **エージェント評価:** 最終回答だけでなく、どのツールをどの順に使ったか、模擬と本番の違い、更新後の劣化も見る。

実務では、成功の自己申告ではなくツールのログや成果物で検証する。上記は公開概要に基づき、録画での実演結果は確認していない。

### 確認した登壇者スライド（11月19日）

- [青木氏の資料](https://speakerdeck.com/hoyo/ai-governance-mcp-proxy-otel)（11月18日公開）は、監査用の元ログと日常分析向けに秘匿化したデータを分離し、SaaS操作を利用者の権限に結び付ける設計を紹介する。
- [三方氏の資料](https://speakerdeck.com/chmikata/20261119-cndw2026-artifactattestations)（11月17日公開）は、イメージのダイジェストとCIの来歴を結び付け、来歴の証明とは別にデプロイ時点で許可条件を適用する構成を紹介する。証明があるだけでテストの正しさまで保証されるわけではない。

[主催者のトーク一覧](https://event.cloudnativedays.jp/cndw2026/talks)には講演別の資料・録画情報がある。上記は公開スライドを確認したもので、録画を全編確認したものではない。

## 確認範囲

選定した一次資料に基づく要約。全講演を調査したものではなく、ベンダー発表の成果や性能を独立検証したものでもない。

## 公開資料

- [主催者・開催情報](https://cloudnativedays.jp/cndw2026)
- [一次資料・関連資料](https://cloudnativedays.jp/) (The organizer's abstracts cover agent operations with GKE and OpenTelemetry, SBOM tooling gaps, and agent evaluations that look beyond final outputs. Recordings are offered via registration; the abstracts are not measured outcomes.)
- [GKE / OpenTelemetry](https://cloudnativedays.jp/sessions/3252)
- [SBOM](https://cloudnativedays.jp/sessions/3182)
- [Agent evaluation](https://cloudnativedays.jp/sessions/3173)
