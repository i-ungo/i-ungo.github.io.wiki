## webページ更新の流れ
---

### 準備
まず、自分のPCにリポジトリをクローンする（コピーして持ってくる）。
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

### ローカルリポジトリにファイルをコミットします（変更の登録）。
```
$ git commit -m "Initial commit"
```

### リモートリポジトリへプッシュします(Githubに変更を申請)。
```
$ git push (-u) origin master
```
一応ブランチの確認（自分はmasterブランチではなくmainブランチになってたので...）。
```
$ git branch
```