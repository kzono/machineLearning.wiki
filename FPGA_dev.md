FPGA で DeepLearning しようと思ったのは、Embedded Technology 2018 で中原先生の無料セミナーを聞いたのが大きなきっかけ。
今興味があるのは、サーバ側ではなく、エッジ側でのDeepLearningの利用。
サーバ側ではGPUを使ったDLが盛んにおこなわれている。が、GPUを使ったDLは、電力消費（と発熱）が大きい。
それに比べてFPGAは、低クロックで動き、電力に対する性能が高い。
 * [DSF2018講演スライド](https://www.slideshare.net/HirokiNakahara1/dsf2018)


組込み向けFPGAなライブラリとしては、
 * [LeapMind の Blue-oil](https://github.com/blue-oil/blueoil)
 * [Guiness](https://github.com/HirokiNakahara/GUINNESS) * Sony の nnabra

CPU向けライブラリとして
 * [sony の nnabla](https://nnabla.org/ja/)
 * [Google の Raspberry Pi 向け Tensorflow](https://www.tensorflow.org/install/)
がある。