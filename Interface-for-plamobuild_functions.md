plamobuild_functions.sh に必要な Interface。7.0 用のものをベースに書いてます。

* **Must**な処理は make\_PlamoBuild.py で作成されるビルドスクリプト内で呼ばれるので定義が必須
* Should は plamobuild_functions 内部で呼ばれている、Plamo で伝統的に行っている処理 (ただ、同じ処理で plamobuild_functions 内の呼び出しを書き換えれば必ずしも必須でもなさそうだけど、やってる処理は行うのが望ましい)
* Optional は plamobuild_functions 内部で呼ばれている、パッケージメンテナが必要と思えば追加しといたほうが良いオプショナルな処理 (スクリプト内でやらなくても手動で別途やるべき)

## Must

### download_sources
* `url` で指定されたソースをダウンロードする
  * 単一のソースをダウンロードする (should)
  * 複数のソースがダウンロード出来ても良い  (optional)
  * ハッシュ・署名ファイルをダウンロードする (optional)
  * ハッシュ・署名ファイルのチェック (optional)
  * (ハッシュ・署名のチェックが成功した場合に) ソースアーカイブを展開する (should)

### check_root
* パッケージ作成時 (PlamoBuild package 実行時) に root 権限以外で実行している場合、su で root 権限で実行するかどうか質問し、Y なら `su -c $0 package` を実行する (must)

### install_tweak
* 必須のインターフェースではあるが、内容は任意
* インストール時の調整を行う
  * `/usr/share/info/dir` ファイルを消す (should)
  * info ファイルの gzip 圧縮 (optional)
  * バイナリ、ライブラリの strip (`strip_all` の呼び出し)(should)
  * /usr/share/locale 以下の ja 以外を削除する (optional)

### convert_links
* リンクの刈り取り (should)
  1. シンボリックリンクを削除
  2. リンクと同名の空ファイルを touch
  3. install/doinst.sh に 2 で作成した空ファイルを削除し、i で削除したリンクを復活させる処理を追加する
  * `/sbin, /bin, /usr/sbin, /usr/bin, /lib, /usr/lib, /lib64, /usr/lib64, $mandir/man?, $infodir` に対して (以下の `prune_symlinks`) を実行
* `makepkg` にも同じ処理があるので必須ではないが、ii の処理を入れることでパッケージのファイル一覧でリンクの存在が確認できるようになる

## Should
### strip_all
* plamobuild_functions.sh 内部から呼ばれているので定義した方が良い
* パッケージ作成ディレクトリ (`$P`) 以下のバイナリとライブラリの strip
  * ライブラリ (`$libdir` 以下にあるファイル) は `strip -pg`
  * 実行バイナリは `strip -p`

### prune_symlinks
* `convert_links` のリンクの刈り取り処理の実体 (must)

### gzip_one
* 指定したファイルを gzip 圧縮する (must)
* plamobuild_functions.sh 内部から呼ばれている
  * 内部で呼ばれているのを置き換えれば特に必須でもない (`gzip /path/to/file` で置き換えられると思う)

### gzip_dir
* 指定したディレクトリ以下を gzip 圧縮する (must)
* plamobuild_functions.sh 内部から呼ばれている
  * 内部で呼ばれているのを置き換えれば特に必須でもない (`gzip /path/to/*` で置き換えられると思う)

### install2
* 必要なディレクトリを作成し、ファイルをインストールする (must)
* plamobuild_functions.sh 内部から呼ばれている
  * 内部で呼ばれているのを置き換えれば特に必須でもない (`install -D -m644` で置き換えられると思う

## Optional
### verify_sig_auto
* `wget --spider` でソースと同じ場所のハッシュ・署名ファイルを探してダウンロードする (must)
* ハッシュ・署名の確認 (must)
* plamobuild_functions.sh 内部から呼ばれている 

### verify_specified_sig
* `verify` で指定したハッシュ・署名ファイルをダウンロードする (must)
* ハッシュ・署名の確認 (must)
* plamobuild_functions.sh 内部から呼ばれている 