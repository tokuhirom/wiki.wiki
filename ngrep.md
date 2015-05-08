# Install to CentOS 6

```
wget http://download.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
sudo rpm -ivh epel-release-6-8.noarch.rpm
sudo yum install --enablerepo=epel  -y ngrep
```

# Usage

## Show http

    ngrep -d any port 80 -W byline
