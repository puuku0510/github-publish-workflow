---
description: スキルやファイルをGitHubリポジトリとして公開する。「GitHubにして」「GitHubで共有」等で使用。
---

# GitHub公開ワークフロー

## 前提
- gitがインストールされていること
- GitHubアカウントを持っていること

## 手順

### 1. GitHubアカウント情報の確認
- ユーザーにGitHubのユーザー名を聞く
- 初回のみ。一度聞いたらワークスペース内に記憶する

### 2. 公開対象の確認
- ユーザーにどのファイル/フォルダを公開するか確認する
- リポジトリ名を決める（英語、ハイフン区切り）

### 3. ステージングフォルダを作成
// turbo
```powershell
New-Item -ItemType Directory -Force "{ワークスペース}\github-repos\{リポ名}"
```

### 4. ファイルをコピー
// turbo
- 対象ファイルをステージングフォルダにコピー

### 5. README.md を作成
- リポジトリの説明用READMEを自動生成する
- 内容: 概要、主要機能、使い方、ライセンス（MIT）

### 6. git init & commit
// turbo
```powershell
cd "{ワークスペース}\github-repos\{リポ名}"
git init
git add .
git commit -m "feat: {日本語の説明}"
```

### 7. ユーザーにGitHubでリポジトリを作成してもらう
以下のメッセージをユーザーに伝える：

> ブラウザで https://github.com/new を開いて：
> 1. Repository name に `{リポ名}` と入力
> 2. Public を選ぶ
> 3. README等は全部チェックしない
> 4. 「Create repository」を押す
> できたら教えてください！

### 8. git push
// turbo
```powershell
cd "{ワークスペース}\github-repos\{リポ名}"
git remote add origin https://github.com/{ユーザー名}/{リポ名}.git
git branch -M main
git push -u origin main
```

### 9. 完了報告
ユーザーにリポジトリのURLを伝える：
`https://github.com/{ユーザー名}/{リポ名}`
