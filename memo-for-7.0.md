# Memo for 7.0
* 00_base に必要?
  * dosfstools
  * eject
  * fbset
* 01_minimum に必要?
  * bvi
  * gc 何で使ってるのかな?
* 02_devel
  * libatomic_ops (←gcで必須だったので02に移動させた)
  * cloog 何で使ってるのかな?
* ed が lzip 形式とかでしか配布されてないので 01_minimum/lzip 追加 (01 でいいかどうかは考えないと)

* /var/run -> /run にしませんか?
* rc スクリプトの更新 (一新したいところ)