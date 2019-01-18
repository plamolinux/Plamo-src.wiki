# glibc 2.26 → 2.28 更新時の注意メモ

* ~~NIS,NIS+ が 2.27 で削除される（のかな?）~~
  * ~~nsswitch.conf の更新~~
  * Plamo は関係なかった（もともとNISの設定書いてない）
* glibc に含まれていた libtirpc 関連のヘッダやコマンドが含まれなくなる
  * [rpcsvc-proto](http://linuxfromscratch.org/blfs/view/svn/basicnet/rpcsvc-proto.html) が必要
* ld.so.conf に直接書くのでなく、/etc/ld.so.conf.d/ 以下のファイルに書く
  * libreOffice
  * texlive
* libidn2 を作る（glibc が国際化ドメイン使うときに使う。実行時の依存性らしい）