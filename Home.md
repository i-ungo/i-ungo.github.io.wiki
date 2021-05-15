## webページ更新の流れ
---

### 準備
まず、自分のPCにリポジトリをクローンします（コピーして持ってくる）。
```
$ git clone https://github.com/username/username.github.io
```
そしてそのディレクトリに入ります。
```
$ cd username.github.io
```

### ローカルリポジトリにファイルを追加します。
```
$ git add --all
```

### ローカルリポジトリにファイルをコミットします（変更の登録）。
```
$ git commit -m "Initial commit"
```

### リモートリポジトリへプッシュします(Githubに変更を申請)。
```
$ git push -u origin master
```
一応ブランチの確認（自分はmasterブランチではなくmainブランチになってたので...）。
```
$ git branch
```