# Memo for 7.0

単純にあったパッケージを作りなおすんでなく、必要不要を考えませんか?

* 00_base だけで最低限起動する環境にしたい。
* 02_devel まで入れたら最低限パッケージ作成ができる

## 変更したり削除したり

* 00_base に必要?
  * dosfstools
  * eject
  * fbset
* 01_minimum に必要?
  * ~~bvi~~ 必要
  * ~~gc 何で使ってるのかな?~~ → w3m が使ってるらしい
  * gnupg_tls.txz ってイマイチわからない分類なので消滅させません? 一応以下のように移動させたけど深く考えてません。
    * libtasn1 は 01 直下へ
    * gnutls は 01_minimum/network.txz 以下へ
* 02_devel
  * libatomic_ops (←gcで必須だったので02に移動させた)
  * cloog 何で使ってるのかな? → 削除 (昔は gcc で isl 必要だった)
* ed が lzip 形式とかでしか配布されてないので 01_minimum/lzip 追加 (01 でいいかどうかは考えないと)

## お伺い

* /var/run -> /run にしませんか?
* rc スクリプトの更新 (一新したいところ)