## webページ更新の流れ
---

### 準備
まず、作業ディレクトリにリポジトリをクローンする（コピーして持ってくる）。
```
$ git clone https://github.com/username/username.github.io
```
そしてそのディレクトリに入る。
```
$ cd username.github.io
```

### ローカルリポジトリにファイルを追加する。
```
$ git add --all
```
あるいは
```
$ git add [追加したいファイル名]
```

### ローカルリポジトリにファイルをコミットする（変更の登録）。
```
$ git commit -m "Initial commit"
```

### リモートリポジトリへプッシュする(Githubに変更を申請)。
```
$ git push (-u) origin master
```
一応ブランチの確認（自分はmasterブランチではなくmainブランチになってたので...）。
```
$ git branch
```