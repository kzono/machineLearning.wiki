keras + tensorflow な docker コンテナを作成する。[keras 本家](https://github.com/keras-team/keras/tree/master/docker)にそのためのファイル一式が公開されているので、それを利用する。
```
$ git clone https://github.com/keras-team/keras
$ cd keras
$ make notebook
```
ビルドが終わると、jupyter notebook が起動し、実行中のログが起動した端末に表示される。その状態でウェブブラウザのURLに
```
localhost:8888
```
とすると、jupyter notebook のログイン画面が表示される。パスワードまたはトークンを入力しないとログインできない。
トークンの値は起動時のログに出力されているが、次の方法で確認できる。

まず、起動中のコンテナにログインし、bash を起動する。
```
$ docker exec -it （起動中のコンテナID） /bin/bash
```
次のコマンドで、jupyter notebook のトークンの値を確認できる。
```
$ jupyter notebook list
```
表示されたトークンの値の部分だけを、パスワードのフィールドに入力すると、ログインできる。