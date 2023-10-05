# Git Practice

Gitでのチーム開発の練習用リポジトリです。

`cheat-sheet.md`にヒントが書かれています。

参考文献: [Git Pull Requestベースの開発手順.](https://note.com/izuha0/n/nae466dbb3392)

## 練習1: マージリクエストの作成
マージリクエストを作成してみましょう。

1. このリポジトリをクローンする
2. `feature/<your-name>` (例 `feature/hirata`)という名前のブランチをmainから作成
3. READMEに一言を追記する。(日付 一言 名前)
4. コミットする。
5. GitLabにプッシュする。
6. `https://gitlab.com/digeon-inc/training/git-practice/-/merge_requests/1`の内容を確認する。
7. 6で確認した内容を参考にmainブランチに対してマージリクエストを作成する。
8. マージされたことを確認する。
9. ローカルリポジトリのブランチをmainに戻す
10. mainを最新にする。

## 練習2: 作業の巻取り
誰かの作業を引き継ぐことがしばしばあります。
その練習をしてみましょう。

1. リモートリポジトリから最新の履歴を取得
2. カレントブランチを作業対象のブランチ(`feature/take-on-practice`)に切り替える
3. take-on.mdを編集する
4. コミットを追加する。
5. GitLabにプッシュする。
6. `https://gitlab.com/digeon-inc/training/git-practice/-/merge_requests/18`にコミットが追加されていることを確認する。

## 練習3: コンフリクトの解消

枕草子の変更が衝突したというシチュエーションです。

1. リモートリポジトリから最新の履歴を取得
2. カレントブランチを`feature/add-autumn`にする
3. `feature/conflict-<your_name>`という名前で新しいブランチを作成し、カレントブランチを`feature/conflict-<your_name>`にする。
4. `git merge feature/add-summer`を実行し、別ブランチのコミットをカレントブランチに取り込む
5. コンフリクトを解消する
6. `feature/conflict-<your_name>`をGitLabにpushする
7. 社員にpushした旨を連絡する

## 一言

降順に記載してください。

```ssh
2023/10/05 よろしくお願いします。　酒井
2023/09/04 よろしくお願いします 坂下
2023/09/02 頑張ります 出村優空
2023/08/09 頑張ります 芝
2023/08/03 gitの練習です.　中山
2023/07/05 gitの練習です　稲垣
2023/06/26 gitの練習です　野坂
2023/06/09 gitの練習です　山崎-博之
2023/05/24 gitの練習です 小野
2023/05/23 gitの練習です　松井
2023/05/20 よろしくお願いします!　池島
2023/05/19 gitの練習です  壮汰
2023/05/16 よろしくお願いします🔥 平田
```
