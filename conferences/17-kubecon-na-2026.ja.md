---
event: "KubeCon + CloudNativeCon North America 2026"
date: "2026-11-09 to 2026-11-12"
location: "Salt Lake City, Utah, USA"
evidence_type: "Organizer schedule, post-event notice, and dated project announcement"
primary_source: "https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/"
evidence_cutoff: "2026-11-30"
last_verified: "2026-11-30"
language: "ja"
---

# KubeCon + CloudNativeCon North America 2026

[English](17-kubecon-na-2026.md)

## 確認した事実

主催者ページでは11月9日の併催イベントOpen Source SecurityConが終了済みで、サプライチェーン、IDとアクセス、安全な開発が対象テーマだったことを確認できる。これとは別に、CNCFは11月10日、NVIDIAがOpenShellをCNCFのSandboxプロジェクトとして寄贈したと発表した。発表ではエージェントの外側にある実行基盤でのポリシー適用と、ポリシー言語Cedarの採用方針に触れている。

## 実務上の示唆

プロンプトに制約を書くことと、ツール・秘密情報・外向き通信の権限を実行基盤で制御することは別。拒否されるべき操作をテストし、判定を監査ログに残す。ID、実行隔離、可観測性は個別に評価する。Sandbox採択を本番適合の根拠にはしない。

## 範囲と限界

SecurityConの範囲は主催者ページによるもので、全講演や録画の確認ではない。OpenShellは発表内容の要約であり、独立した安全性評価や導入推奨ではない。

## 公開一次資料

| 公開日 | 資料 |
|---|---|
| 明記なし | [開催日](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/)・[Open Source SecurityConの主催者ページ](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/co-located-events/open-source-securitycon/) |
| 2026-11-10 | [CNCFのOpenShell発表](https://www.cncf.io/blog/2026/11/10/welcoming-openshell-to-the-cncf-open-governance-to-secure-agentic-ai/) |
