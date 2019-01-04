機械学習、DeepLearning について、勉強したことを記録するためにリポジトリを作成した。(2018/12/13)

# 開発環境
DeepLearningの開発環境として、3通りある。
 1. CPUを使って積和演算する
 1. GPUを使って積和演算する
 1. FPGA を使って積和演算する

処理速度的には CPU << GPU,FPGA らしい。GPUとFPGA ではどちらが速いか、ケースバイケースらしい。これを実際に比較してみたい。

## [FPGA版](FPGA_ver)
ARMコアを内蔵し、Linux が普通に使える FPGA ボード [Avnet Ultra96](https://www.avnet.com/shop/japan/products/avnet-engineering-services/aes-ultra96-g-3074457345636060700/) を使用する。
 * AVNET [Ultra96開発ボードでXilinx Zynq UltraScale+ MPSoCを手軽に評価](https://www.avnet.com/wps/portal/japan/products/product-highlights/ultra96/)
 * [はじめてのUltra96　　FPGAのはじめかた(2018～2021年版)](https://qiita.com/basaro_k/items/357670af9c7d1b2e4eaf)
 * [はじめてのUltra96 必要なもの](https://qiita.com/basaro_k/items/e5654a0061883afea889)

## [GPU版](GPU_version)
機械学習用にPCを組み立てた。(2019/01/01)
 
 | 部品名       | メーカーと型番              |
 |:-----------:|:--------------------------:|
 | CPU         | AMD Ryzen threadripper 2050 |
 | motherboard | ASRock Taich X399           |
 | memmory     | Crusial DDR4 2666 8GB x 4枚 |
 | Graphicboard| NVIDIA RTX2080              |
 | strage      | SUMSONG M.2 SSD 860 EVO 1TB |
 | strage      | HGST HDD 4TB                |
 | 電源        | Seasonic 1000               |
 | ケース      |                             |

# DeepLearning 用のフレームワーク

DeepLearning にはいろいろなフレームワークがあるらしい。
* [Tensorflow](https://www.tensorflow.org/)
* [Keras](https://keras.io/ja/)
* [pytorch](https://pytorch.org/)
* [chainer](https://chainer.org/)

Keras は Tensorflow や chainer などのラッパーとして機能するらしい。
まずは、一番人気の Tensorflow + Keras な環境を構築する。
このときの注意点として、関連するツールのバージョンがある。特定のバージョンの組み合わせでないと動かない、という制約がある。
そこで、docker を使うことにする。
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

## Tensorflow で MNIST なコンテナ
docker hub にあるコンテナを pull して、実行できることは確認できた。

# 参考書籍
手元にある参考書籍は以下の3冊。現時点(2019/01/04)で、一通り読んだのは最初の1冊のみ。
 1. [ゼロから作るDeep Learning ―Pythonで学ぶディープラーニングの理論と実装](https://www.amazon.co.jp/dp/4873117585/ref=asc_df_48731175852561457/)
    1. [書籍関連ソースコード](https://github.com/oreilly-japan/deep-learning-from-scratch/)
 1. [ゼロから作るDeep Learning ❷ ―自然言語処理編](https://www.amazon.co.jp/ゼロから作るDeep-Learning-―自然言語処理編-斎藤-康毅/dp/4873118360/)
    1. [書籍関連ソースコード](https://github.com/oreilly-japan/deep-learning-from-scratch-2/)
 1. [scikit-learnとTensorFlowによる実践機械学習](https://www.amazon.co.jp/scikit-learnとTensorFlowによる実践機械学習-Aurélien-Géron/dp/4873118344/)
    1. [書籍関連ソースコード](https://github.com/ageron/handson-ml/)

