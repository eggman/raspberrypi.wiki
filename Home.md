
QEMU raspi3 model support hardware.

* Generic Timer 使ってみた
* UART0 (PL011) 使ってみた
* UART1 (AUX) 使ってみた
* RNG
* mailbox 使ってみた CPU-CPUはまだ
* dma
* gpio 使ってみた
* sdhci 使ってみた
* sdhost 使ってみた

メモリマップ案

0x00000-0x01FFF 　予約 spin-tableで使うかも
0x02000-0x03000  例外ベクタテーブル
0x10000-0x1FFFF  コア0スタック
0x20000-0x2FFFF  コア1スタック
0x30000-0x3FFFF  コア2スタック
0x40000-0x4FFFF  コア3スタック
0x50000-0x80000  予約
0x80000-??       コード
後ろの方           HEAP

