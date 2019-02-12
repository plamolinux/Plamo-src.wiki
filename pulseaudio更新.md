# pulseaudio の更新

基本、バージョン依存しないケースが多いが、たまに `libpulsecommon-${VERSION}.so` を参照しているライブラリやコマンドがある。

* spice_gtk
* vnc_gtk
* mpg123
* libao
* libmatemixer
* alsa_plugins
* libcanberra
* mate_settings_daemon