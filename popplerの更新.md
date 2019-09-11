# poppler の更新

影響出そうなもの

libpoppler-glib.so.8 に依存しているものが多く、このライブラリはバージョンが変わらないので大丈夫なものが多い。このライブラリが libpoppler.so.?? に依存している。

* ~~evince~~ （libpoppler-glib.so.8 に依存しているので大丈夫）
* ~~graphviz~~ （libpoppler-glib.so.8 に依存しているので大丈夫）
* inkscape
* ~~cups-filter~~
  * qpdf (cups-filterが要求するバージョンに上げる必要があるかも）
* texlive