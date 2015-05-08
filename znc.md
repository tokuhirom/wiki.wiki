znc は､irc bouncer｡まあなんだかんだまだ繋いでいるので｡｡

ポートを全体に公開するのではなく、firewall の内側で実行して、autossh でトンネリングして localhost:7878 にアクセスする感じにする。

znc 普通に起動すればとりあえず使えるけど、今後を考えると、systemd 配下においてみたい。

```
ln -s `pwd`/etc/systemd/znc.service /etc/systemd/system/znc.service
systemctl enable znc
```
とかで｡設定ファイルの中身はこんなん｡znc ユーザーで動かすことにより znc 自体に脆弱性があっても､まあそれなりに安心｡

```
[Unit]
Description=ZNC, an advanced IRC bouncer
After=network.target

[Service]
ExecStart=/usr/bin/znc -f --datadir=/usr/local/server-conf/etc/znc/
User=znc

[Install]
WantedBy=multi-user.target
```