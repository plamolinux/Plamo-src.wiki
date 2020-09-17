# ICUの更新
icuを更新するとライブラリバージョンが変わるため、依存パッケージを大量に更新する必要があり、なかなか更新できなかった。一度、更新したらどの程度の依存パッケージを更新しないといけないかを調べようと思って始めた試み。

1. icu
1. boost
1. nghttp2 （boostに依存）
1. harfbuzz
1. freetype （harfbuzz のビルド後に再度 freetype をビルドする必要あり）
1. graphite2 （freetype, graphite2, harfbuzz はお互い依存してるので必要な順序で再ビルド必要な可能性あり）
1. libical
1. js52
1. node
1. libvisio
1. libcdr
1. qt5
1. texlive
1. postfix
1. dovecot
1. php
1. samba

あとは
1. firefox
1. thunderbird
