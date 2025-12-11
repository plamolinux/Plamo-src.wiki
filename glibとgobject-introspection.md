# glib と gobject-introspection のビルド

glib と gobject-introspection は循環依存しています。そこで、glib も gobject-introspection もない環境でこれらをビルドするには

1. glib を gobject-introspection なしでビルドしてインストール
2. gobject-introspection をビルドしてインストール
3. glib を gobject-introspection ありでビルドしてインストール

のようにします。[BLFS の glib](https://linuxfromscratch.org/blfs/view/svn/general/glib2.html) はこのようにしています。

## Plamo でのビルド

しかし、すでに glib も gobject-introspection もインストールされている環境では、上記のようにする必要はありません。次のようにします。

1. gobject-introspection をビルド。ビルドの際に同時にインストールする glib のソースを取得し、そのパスを指定する。インストール
2. glib のビルドとインストール

## 理由

Claude Sonnet 4.5 によると、

```
1. GLib自体のイントロスペクションデータ(GIR)生成のため
gobject-introspectionは、ビルド時にGLib-2.0.gir、GObject-2.0.gir、
Gio-2.0.girなどのファイルを生成する必要があります。これらのGIRファイル
は、glibのライブラリに対する詳細なイントロスペクション情報を含んでいま
す。

2. アノテーション情報の取得
gobject-introspectionのソースツリー内に、glibのソースファイルから抽出
されたアノテーション付きコメントのエクストラクトがgir/*.cファイルとし
て維持されています

3. バージョン一致の保証
システム上のglibのバージョンと同じコードを参照することで、インストール
されているglibのバージョンと完全に一致したイントロスペクションデータが
生成されます。これは特に重要で、glibのAPIや構造体定義が変更された場合、
それに対応したGIRファイルが必要になります。
```

だそうです。
