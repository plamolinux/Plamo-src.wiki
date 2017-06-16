# Memo for 7.0

単純にあったパッケージを作りなおすんでなく、必要不要を考えませんか?

* 00_base だけで最低限起動する環境にしたい。
* 02_devel まで入れたら最低限パッケージ作成ができる (00,01のパッケージは02まで入れたら基本はいけるように←あまり厳密ではないけど)
  * 06_ext/docbook.txz, 06_ext/perl_append.txz/perl_SGMLSpm を 02_devel へ
* 06_ext/docbook.txz/libxslt は 02_devel か 03_libs あたりへ

## お伺い

* /var/run -> /run にしませんか?
* rc スクリプトの更新 (一新したいところ)
* man の ja をどうするか考えないと。

## uid/gid
* unbound 用に unbound uid/gid = 88/88