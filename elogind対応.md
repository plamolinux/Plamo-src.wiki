# elogind 対応

* Issue
  - https://github.com/plamolinux/Plamo-src/issues/1278

## linux_pam

`system-session` ファイルをデフォルト（linux_pam をインストールしただけの状態）では次のような内容にする（最新のelogindブランチのlinux_pamは対応済み）

```
# /etc/pam.d/system-session
session	required	pam_unix.so
```

## dbus

循環で依存してるので、dbus 作成→elogind作成→dbus再作成する必要がある。

次を実行する（dbusのinitpkgで実行してる）

```
ln -sv /var/lib/dbus/machine-id /etc
```

## elogind

/etc/pam.d/system-session に次を追加（elogind の initpkg で追加してる）

```
session  required    pam_loginuid.so
session  optional    pam_elogind.so
```

/etc/pam.d/elogind-user ファイルの設置（パッケージに付属）