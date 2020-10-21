![deepvm](http://deeplang.org/assets/images/deeplang-vm.png)

## Deepvm
Deepvm是Deeplang编程语言的轻量化虚机。Deeplang是面向物联网（IoT）领域的编程语言。由于物联网领域的芯片都是资源受限的，因此Deepvm的体积以及运行内存size都必须要小。Deeplang社区计划支持如下IoT芯片：
* 乐鑫的[ESP32](https://www.espressif.com/en/products/socs/esp32)
* 华为海思的HI3861
* 龙芯中科的[Loongson 1C0300B](http://www.loongson.cn/product/cpu/1/Loongson1C.html)

## Deepvm特性:
* 轻量化的REPL
* 轻量快速的内存管理
* 支持wasm文件直接执行
* ROM <= 100KB, RAM <= 50KB