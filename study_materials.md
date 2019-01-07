# 教材
機械学習・DeepLearning を勉強するための教材を調べた。
東京大学松尾研究室が公開している教材が２種類あった。
 * [GCIデータサイエンティスト育成講座演習コンテンツ 公開ページ](https://weblab.t.u-tokyo.ac.jp/gci_contents/)
 * [Deep Learning基礎講座演習コンテンツ 公開ページ](https://weblab.t.u-tokyo.ac.jp/deep-learning%E5%9F%BA%E7%A4%8E%E8%AC%9B%E5%BA%A7%E6%BC%94%E7%BF%92%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84-%E5%85%AC%E9%96%8B%E3%83%9A%E3%83%BC%E3%82%B8/)

持っている書籍のサンプルコードも勉強に使える。
 1. [ゼロから作るDeep Learning ―Pythonで学ぶディープラーニングの理論と実装](https://www.amazon.co.jp/dp/4873117585/ref=asc_df_48731175852561457/)
    1. [書籍関連ソースコード](https://github.com/oreilly-japan/deep-learning-from-scratch/)
 1. [ゼロから作るDeep Learning ❷ ―自然言語処理編](https://www.amazon.co.jp/ゼロから作るDeep-Learning-―自然言語処理編-斎藤-康毅/dp/4873118360/)
    1. [書籍関連ソースコード](https://github.com/oreilly-japan/deep-learning-from-scratch-2/)
 1. [scikit-learnとTensorFlowによる実践機械学習](https://www.amazon.co.jp/scikit-learnとTensorFlowによる実践機械学習-Aurélien-Géron/dp/4873118344/)
    1. [書籍関連ソースコード](https://github.com/ageron/handson-ml/)
# 松尾研究室の DeepLearning 演習
## 自宅PCで演習する手順
### 起動の手順
停止していたコンテナを起動する。そのためにはコンテナID が必要なので、
```
$ docker ps -a
```
で、コンテナIDを表示させる。その後、
```
$ docker start （コンテナID）
```
とするとコンテナが起動する。次に、教材の Jupyter notebook を開く。そのためには、ウェブブラウザの URL に"localhost:8888" と入力する。その結果、Jupyter notebook のログイン画面になる。現状ではログインするのにトークンが必要。トークンは Jupyter notebook の起動時のログから確認できる。起動時のログを見るために、
```
$ docker exec -it （コンテナID） /bin/bash
```
で、コンテナ内の bash を起動する。そのターミナル画面で
```
$ jupyter notebook list
```
とすると、トークンが表示される。トークンの値の部分だけをコピーし、jupyter notebook ログイン画面のパスワード欄に貼り付け、ログインボタンを押すとログインできる。

コンテナの workspace ディレクトリがホストOSのディレクトリにマッピングされているので、jupyter notebook 内で workspace ディレクトリを開くと、そこに一連の教材が置いてある。対象の jypyter notebook をクリックすると、教材内容が表示される。
### 終了の手順
教材の jupyter notebook を保存(save)する。（自動保存機能が動いているっぽいので、途中までは保存されているはず）
教材右上の「logout」ボタンを押す。すると、その教材を終了するので、そのタブを閉じる。

最後に、jupyter notebook を起動した画面に戻り、「Quit」ボタンを押す。
そして、コンテナを停止させる。
```
$ docker stop （コンテナID）
```


## 各回での疑問点
方針として、まず一通り最後まですすめる。途中わからないところは2周めに解決するようにする。そのために、わからないところリストを作りながらすすめる。
## 第2回講義
1. numpy の配列：集約演算の axis
1. numpy の配列:行列積・テンソル積（matmul (dot), tensordot, einsum）
## 第3回演習
1. einsum(アインシュタインの縮約）
1. エディントンのイプシロン(レヴィ=チヴィタ記号)
## 第5回演習
1. Tensorboardの.show_graph(sess.graph) 
