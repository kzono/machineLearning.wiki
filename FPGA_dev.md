FPGA で DeepLearning しようと思ったのは、Embedded Technology 2018 で中原先生の無料セミナーを聞いたのが大きなきっかけ。
今興味があるのは、サーバ側ではなく、エッジ側でのDeepLearningの利用。
サーバ側ではGPUを使ったDLが盛んにおこなわれている。が、GPUを使ったDLは、電力消費（と発熱）が大きい。
それに比べてFPGAは、低クロックで動き、電力に対する性能が高い。
 * [DSF2018講演スライド](https://www.slideshare.net/HirokiNakahara1/dsf2018)


組込み向けFPGAなライブラリとしては、
 * [LeapMind の Blue-oil](https://github.com/blue-oil/blueoil)
 * [Guiness](https://github.com/HirokiNakahara/GUINNESS)
 * Sony の nnabra

CPU向けライブラリとして
 * [sony の nnabla](https://nnabla.org/ja/)
 * [Google の Raspberry Pi 向け Tensorflow](https://www.tensorflow.org/install/)
がある。
# Xilinx Ultra96
 * [PetaLinux Build Guide for Ultra96](https://www.96boards.org/documentation/consumer/ultra96/build/peta-linux.md.html)
 * [PetaLinux ツール](https://japan.xilinx.com/products/design-tools/embedded-software/petalinux-sdk.html)
 * [PetaLinux - インストレーション ファイル - 2018.3 ](https://japan.xilinx.com/support/download/index.html/content/xilinx/ja/downloadNav/embedded-design-tools.html)
 * [Ultra96 BSP](https://japan.xilinx.com/member/forms/download/xef.html?filename=xilinx-ultra96-reva-v2018.3-final.bsp)
 * [PetaLinux Tools Documentation Reference Guide UG1144](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_2/ug1144-petalinux-tools-reference-guide.pdf)