## webページ更新の流れ
---

### 準備(最初の一回だけ)  

まず、作業ディレクトリにリポジトリをクローンする（コピーして持ってくる）。
```
$ git clone https://github.com/username/username.github.io
```
そしてそのディレクトリに入る。
```
$ cd username.github.io
```

## ここからは、ファイルを書き換えるたびに実行する（変更をGitHubに保存する）。  

### インデックスにファイルを追加する。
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

### プッシュする(Gitのリモートリポジトリに変更を申請)。
```
$ git push (-u) origin master
```
一応ブランチの確認（自分はmasterブランチではなくmainブランチになってたので...）。
```
$ git branch
```