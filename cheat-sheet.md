# git コマンド チートシート

## 操作系

```sh
# プロジェクトとすべてのバージョン履歴をダウンロード
git clone [url]

# 今いるブランチから新しいをブランチを作成する
git switch -c <new_branch>

# バージョン管理のためにファイルのスナップショットを作成する
git add [file]

# ファイルのスナップショットをバージョン履歴内に恒久的に記録する
git commit -m "[descriptive message]"

# リモートリポジトリへアップロードする
git push origin <branch_name>

# 最新のdevelopブランチのコミットを取り込む
git pull origin develop

# リモートリポジトリから最新の履歴を取得する
git fetch

# ブランチを切り替える
git switch <branch_name>

# 直前のコミットを修正する
git commit --amend
```

## 閲覧系
```sh
# コミット可能なすべての新規または変更のあるファイルを一覧で表示する
git status

# コミットログを確認する
git log

# まだステージされていないファイルの差分を表示する
git diff

# ステージングと最後のファイルバージョンとの差分を表示する
git diff --staged
```
