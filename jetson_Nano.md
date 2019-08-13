# 購入したもの
* [Jetson Nano Developer Kit](http://akizukidenshi.com/catalog/g/gM-14393/)
* [NVIDIA Jetson Nano Complete Starter Kit](https://www.physical-computing.jp/product/1746)
* [Jetson Nano用アルミケース](https://www.switch-science.com/catalog/5753/)
* [microSDXCカード EVO Plus UHS-I U3 128GB](http://akizukidenshi.com/catalog/g/gS-14481/)
# 参考URL
* [NVIDIA JETSON NANO 開発者キットを動かすのに必要なもの](https://denor.jp/nvidia-jetson-nano-%e9%96%8b%e7%99%ba%e8%80%85%e3%82%ad%e3%83%83%e3%83%88%e3%82%92%e5%8b%95%e3%81%8b%e3%81%99%e3%81%ae%e3%81%ab%e5%bf%85%e8%a6%81%e3%81%aa%e3%82%82%e3%81%ae)
* [【JetCardを使えば一瞬】NVIDIA Jetson Nanoセットアップ [2019年7月版]](https://qiita.com/tomo_makes/items/859c4f8aa71d3209d591)
* [Jetson Nano関係のTIPSまとめ](https://qiita.com/karaage0703/items/b14c249aa33112669ee4)
# Getting Started
基本的には上記の参考URLの通りに進めればよい。
引っかかったのは以下の２点。
 + Sandisk micro SDXC カード EVO Plus へのイメージファイルの書き込み
 + USB-WiFiアダプタ archer T2U Nano
NVIDIA が提供している JetCard という SDカードイメージを使うと、Jetson nano で Ubuntu が動くらしい。

## JetCardのイメージファイル
[JetCard のイメージファイル　jetcard_v0p0p0.zip](https://drive.google.com/file/d/1wXD1CwtxiH5Mz4uSmIZ76fd78zDQltW_/view)
## SDカードのフォーマット
|規格|サイズ|フォーマット|
|---|---|---|
|SDHC|8GB-32GB|FAT32|
|SDXC|32GB-|exFAT|

ubuntu 18.04 はデフォルトでは exFAT に対応していない。exFAT を読み書きするには
```
$ sudo apt install exfat-fuse exfat-utils
```
を実行する。
## etcher
Ubuntu で SDカードにイメージファイルを書き込むツールとして、etcher を使った。
 - [etcher](https://www.balena.io/etcher/)
## USB-WiFiアダプタ archer T2U Nano
[AC600 ナノ 無線LAN子機 Archer T2U Nano](https://www.tp-link.com/jp/home-networking/adapter/archer-t2u-nano/)
このアダプタは、5GHz と 2.4GHz を使う IEE802.11ac に対応している。

Ubuntu で使えた実績があるようなので、アキバのヨドバシで購入。
 - [Jetson Nano で TP-LINK Archer T2U Nano を使う](https://qiita.com/daisuzu_/items/8d6913f3bda1b7434526)
 - [tp-link Archer T2U Nano AC600をLinuxで使う方法](https://yaplog.jp/shizuka2/archive/256)
 - [Raspberry PiでArcher T1U (5GHz USB無線LAN)をセットアップする方法【最速5分】](https://iot-plus.net/make/raspi/setup-5ghz-usb-wifi-archer-t1u/)

これを Ubuntu 18.04 LTS で使用するには、デバイスドライバをインストールする必要がある。
ソースコードをダウンロードしてビルドする。
## VNC
デフォルトだと、解像度が 640x480 とかなり低い。 /etc/X11/xorg.conf を修正すると変更できる。
 - [Jetson Nanoにリモートデスクトップ(VNC)環境を用意する](https://qiita.com/iwatake2222/items/a3bd8d0527dec431ef0f)
## darknet + YOLOv3
下記URLを参考に、無事にYOLOv3 を動かすことができた。
 - [【物体検出】vol.2 ：YOLOv3をNVIDIA Jetson Nanoで動かす](https://www.nakasha.co.jp/future/ai/vol2_yolov3nvidia_jetson_nano.html)
 - [FPGAの部屋 YOLOv2 をやってみた](http://marsee101.blog.fc2.com/blog-entry-4122.html)
 - [YOLOv2のリアルタイム物体検出をTensorFlowとPythonで実装する方法](https://ai-coordinator.jp/yolov2-tensorflow-python)
 - [YOLO: Real-Time Object Detection](https://pjreddie.com/darknet/yolo/)
 - [画像の認識 〜 Yolo](https://qiita.com/Kumapapa2012/items/dcbf34a04df5a6557a67)