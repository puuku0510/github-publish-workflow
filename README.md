# 🚀 GitHub Publish Workflow

Antigravity用ワークフロー。「GitHubにして」と言うだけでスキルやファイルをGitHubリポジトリとして公開できる。

## 何ができるか

1. 公開対象のファイルを確認
2. README.mdを自動生成
3. gitリポジトリを初期化＆コミット
4. ブラウザでリポ作成（2クリック）
5. `git push` で自動アップロード

## インストール

このリポの `github-publish.md` を以下に配置：
```
.agent/workflows/github-publish.md
```

## 使い方

Antigravityに以下のように言うだけ：
- 「GitHubにして」
- 「GitHubで共有したい」
- 「/github-publish」

初回のみGitHubユーザー名を聞かれます。

## 前提条件

- Git がインストールされていること
- GitHubアカウントがあること

## ライセンス

MIT
