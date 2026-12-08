---
title: "OpenHands Automations で GitHub PR の自動レビューを試す（下書き）"
emoji: "🤖"
type: "tech"
topics: ["github", "openhands", "automation", "codereview"]
published: false
---

# はじめに

この記事では、OpenHands Automations と Antigravity CLI を使って GitHub の Pull Request を自動レビューする仕組みを試したメモをまとめます。

## 仕組みの概要

ローカル環境の Agent Canvas では外部からの Webhook を受け取れないため、5 分ごとの Cron ポーリングで新しい PR を検知する構成にしています。

```bash
#!/bin/bash
# PR 一覧を取得する簡易サンプル
curl -s https://api.github.com/repos/$OWNER/$REPO/pulls   -H "Authorization: Bearer $GITHUB_TOKEN"
```

## まとめ

- ポーリング自体は Python スクリプトで完結するため、PR がない間はトークンを消費しません。
- 新規 PR が作成されたときだけレビュー用エージェントが起動します。
