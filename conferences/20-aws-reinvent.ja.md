---
event: "AWS re:Invent 2026"
date: "2026-11-30 → 2026-12-04"
organizer: "Amazon / AWS"
evidence_type: "Organizer preview and selected December product announcements"
primary_source: "https://aws.amazon.com/events/reinvent/faqs/"
evidence_cutoff: "2026-12-31"
last_verified: "2026-12-31 (JST)"
language: "ja"
---

# AWS re:Invent 2026

[English](20-aws-reinvent.md)

**資料の確認状況:** 公式発表（一部）・録画未視聴

## 内容と実務上の読みどころ

今年はre:Inforceがre:Inventに統合。11月29日の配信企画と本会期を区別。11月30日の事前情報に対して、12月の一次資料を追補する。

## 確認したセキュリティ関連発表

- 12月1日：AWSはContinuumのソフトウェア供給網（プレビュー）、脅威調査・事前許可済みの封じ込め（ゲート付きプレビュー）、エージェント発見（ゲート付きプレビュー）への拡張を発表。AWS Assuranceは一般提供と発表された。モデル出力をそのまま信頼せず、修正検証後にレビューへ回す設計も紹介。[AWS News Blog](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/)。
- 12月4日：AWSはエージェント・ワークロードID機能のプレビューを解説。ワークロード固有IDをIAMセッションへ含め、属性の証明を確認して短期資格情報を発行し、CloudTrailにIDを記録する。対応先はEKSと一部AgentCore環境で、AWS外への認証には短期JWTやX.509証明書を利用できる。[AWS Security Blog](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/)。

## 実務上の示唆（本リポジトリの考察）

共有の長期シークレットではなく個別のIDを用い、権限範囲・監査帰属・失効を確認する。自動封じ込めは事前許可され復旧可能な範囲に絞り、本番導入前にプレビューと一般提供を区別する。

## 確認範囲

2026年12月31日（JST）に日付付きAWS公式発表を確認。ベンダーによる発表・プレビュー情報であり、独立した実機検証、顧客成果、基調講演全体の確認ではない。録画は視聴していない。

## 公開資料

- [主催者・開催情報](https://aws.amazon.com/events/reinvent/faqs/)
- [一次資料・関連資料](https://aws.amazon.com/events/reinvent/livestream/)
- [re:Inforce integration](https://aws.amazon.com/events/reinforce)
- [Security, identity and governance guide (2026-11-21)](https://aws.amazon.com/jp/blogs/news/your-aws-security-identity-and-governance-guide-to-reinvent-2026/)
