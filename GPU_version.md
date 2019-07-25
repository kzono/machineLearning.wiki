# nvinia-docker
普通に普通に docker を使うと、コンテナ内からホストOSが管理しているグラフィックカード（のGPU）を利用できない。
それを解決するために NVIDIA が提供しているのが [nvidia-docker](https://github.com/NVIDIA/nvidia-docker) というツール。
nvidia-docker2 というものもあり、これを使うと、通常の docker とシームレスに使えるらしい。
下記のURLを参考にして、Ubuntu 18.04LTS に docker + nvidia-docker2 な環境を構築した。
参考URL
 * [Ubuntu 18.04 に NVIDIA Docker 環境構築 (2018年秋)](https://qiita.com/hoto17296/items/80ba9c23416991757ab7)
 * [Ubuntu (GeForce)× Nvidia-docker2 で Keras(Tensorflow-gpu) の環境構築](https://qiita.com/zentaro/items/d23e4cfd339d7040b5d7)
 * [Dockerの使い方が散らばり過ぎているので一括でまとめた](https://www.mikunimaru.com/entry/Docker)
 * [コンテナを使ったGPUディープラーニング環境の構築](https://qiita.com/asasaki/items/e905f01e598554c5aed2#tensorflow%E3%82%B3%E3%83%B3%E3%83%86%E3%83%8A%E3%81%AE%E8%B5%B7%E5%8B%95)

2019/07/25
+ [【Darknet】リアルタイムオブジェクト認識 YOLOをTensorflowで試す](https://qiita.com/tttttt/items/a33bc8297c9a03b38c74)
+ [YOLO: Real-Time Object Detection](https://pjreddie.com/darknet/yolo/)
+ [GPU付きのTensorflowをUbuntu18.04に入れる](https://qiita.com/python_walker/items/d599aeeea673bf89b7cb)


## Tensorflow で MNIST なコンテナ
docker hub にあるコンテナを pull して、実行できることは確認できた。

# エッジ側で使えるDL用ライブラリ
CPU向けライブラリとして
 * [sony の nnabla](https://nnabla.org/ja/)
 * [Google の Raspberry Pi 向け Tensorflow](https://www.tensorflow.org/install/)
がある。