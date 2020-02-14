# elogind 対応

## linux_pam

`system-session` ファイルをデフォルト（linux_pam をインストールしただけの状態）では次のような内容にする

```
# /etc/pam.d/system-session
session	required	pam_unix.so
```