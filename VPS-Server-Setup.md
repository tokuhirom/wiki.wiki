# Allow ports on firewalld

    sudo firewall-cmd --zone=public --add-port=11111/tcp --permanent

# znc

See [[ZNC]

# sshd
See myfinder's entry: http://blog.myfinder.jp/2010/09/vpsssh.html

CentOS 7 enables SELinux by default. I should install semanage command. And allow port to the application.
```
yum install -y policycoreutils-python
semanage port -a -t ssh_port_t -p tcp 10022
firewall-cmd --add-port 10022/tcp --permanent
```

# nginx
http://stackoverflow.com/questions/23948527/13-permission-denied-while-connecting-to-upstreamnginx
Allow connection to upstream servers.

# TODO

* Run systemd under the systemd
* Run blogging system
* Install Java 8
* Install mvn