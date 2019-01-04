Welcome to the machineLearning wiki!
機械学習、DeepLearning について、勉強したことを記録するためにリポジトリを作成した。(2018/12/13)

# 開発環境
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