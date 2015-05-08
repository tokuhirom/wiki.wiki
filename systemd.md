Supported on
* Ubuntu 15.04+
* CentOS 7+

# Run plackup
```
[Unit]
Description=64p.org plack
After=network.target

[Service]
ExecStart=/opt/perl-5.18/bin/plackup -E deployment -p 6011 -s Starlet --max-workers=2 app.psgi
User=www-data
WorkingDirectory=/usr/local/webapp/64p.org/

[Install]
WantedBy=multi-user.target
```

# chkconfig on
```
sudo systemctl enable home_page
```

# Show logs
    sudo journalctl
