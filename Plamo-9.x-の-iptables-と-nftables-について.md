# iptables から nftables への移行について

Plamo Linux 9.x では、パケットフィルタリングの標準が iptables から nftables になりました。iptables パッケージの起動スクリプトはなくなり、起動時に `/etc/sysconfig/iptables` と `/etc/sysconfig/ip6tables` は読み込まれません。`iptables` や `ip6tables` コマンドは、引き続き使えます。

これまでの設定は自動では変換されません。以下の手順で変換してください。

起動スクリプトは nftables パッケージ (`03_libs`) に入っています。`00_base` と `01_minimum` だけをインストールした環境では、nftables と、nftables が必要とする jansson (`03_libs`) を追加でインストールしてください。

## 変換の手順

作業は root で行います。

> **注意:** リモートから作業する場合は、設定を誤ると接続できなくなることがあります。コンソールを使えるようにしておいてください。

### 1. 変換する

IPv6 の設定 (`ip6tables`) がなければ、最後の行は不要です。

```sh
cd /etc/sysconfig
iptables-restore-translate  -f iptables  >  /root/nftables.new
ip6tables-restore-translate -f ip6tables >> /root/nftables.new
```

### 2. テーブル名を変える

変換後のテーブル名は `ip filter` や `ip nat` などになります。これは `iptables` コマンドが使うテーブルと同じ名前です。自分では `iptables` を使わなくても、Docker や fail2ban などが内部で使うことがあり、同じ名前のままだと、`stop` や `save` の際にそれらのルールも一緒に削除・保存されてしまいます。混ざらないように、名前を変えておきます。

次の例では、先頭に `my_` を付けます。

```sh
sed -i -E 's/^(add (table|chain|rule) ip6?) (filter|nat|mangle|raw|security)( |$)/\1 my_\3\4/' /root/nftables.new
```

`iptables` コマンドを使うプログラムがまったくない環境では、この手順は省略できます。

### 3. 変換できなかったルールを確認する

変換できなかったルールは、エラーにならず `#` で始まるコメントになります。そのままでは無視されるので、必ず確認してください。

```sh
grep '^# -t' /root/nftables.new
```

何か表示されたら、nftables の書き方に直すか、不要なら削除します。たとえば iptables の `recent` モジュールは変換できません。

### 4. 構文を確認して、設定ファイルにする

```sh
nft -c -f /root/nftables.new
install -m 600 /root/nftables.new /etc/sysconfig/nftables
```

### 5. 読み込んで、結果を確認する

`iptables` コマンドで設定したルールが残っていると、両方が適用されます。Plamo 9.x に移行して再起動した後であれば、残っていません。

```sh
/etc/rc.d/init.d/nftables start
/etc/rc.d/init.d/nftables status
```

次回からは、起動時に自動的に読み込まれます。

## 起動スクリプトの使い方

```
/etc/rc.d/init.d/nftables {start|stop|restart|clear|lock|status|save}
```

| サブコマンド | 動作 |
|---|---|
| `start`, `restart` | `/etc/sysconfig/nftables` を読み込む。すでに読み込んでいれば置き換える。設定に誤りがあれば、何も変更しない |
| `stop`, `clear` | `start` で作ったテーブルを削除する |
| `lock` | `lo` 以外の通信をすべて遮断する。`start` か `stop` で解除する |
| `status` | 現在のルールをすべて表示する (IPv4, IPv6 とも) |
| `save` | `start` で作ったテーブルの現在の内容を保存する。元のファイルは `/etc/sysconfig/nftables.old` に残る |

iptables の起動スクリプトとは、次の点が異なります。

- `stop` や `save` の対象は、`start` で作ったテーブルだけです。libvirt や incus など、ほかのプログラムが作ったルールには影響しません。
- `nft` コマンドで新しく作ったテーブルは、`save` では保存されません。`/etc/sysconfig/nftables` に書いてください。
- 設定ファイルに `flush ruleset` と書くと、ほかのプログラムのルールも消えます。書かないでください。

新しく設定を作る場合は、`/usr/share/doc/nftables-1.0.9/nftables.sample` を参考にしてください。
