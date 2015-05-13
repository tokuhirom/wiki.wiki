```
sudo yum -y --releasever=7 --nogpg --installroot=/srv/test --disablerepo='*' --enablerepo=base install systemd passwd yum centos-release vim-minimal

sudo systemd-nspawn -D /srv/test
```
