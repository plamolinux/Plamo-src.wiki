# glibc 2.26 → 2.28 更新時の注意メモ

* NIS,NIS+ が 2.27 で削除される（のかな?）
  * nsswitch.conf の更新
* glibc に含まれていた libtirpc 関連のヘッダやコマンドが含まれなくなる
  * [rpcsvc-proto](http://linuxfromscratch.org/blfs/view/svn/basicnet/rpcsvc-proto.html) が必要