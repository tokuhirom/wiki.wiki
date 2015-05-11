# install

```
yum install -y docker
systemctl start docker
systemctl enable docker
```

```
docker run -d -p 6667 -v $HOME/.znc:/znc-data jimeh/znc
```

# Popular options

```
docker run -d -p 6667 -v $HOME/.znc:/znc-data jimeh/znc

  -d, --detach=false         Run container in background and print container ID
  -p, --publish=[]           Publish a container's port(s) to the host
  -v, --volume=[]            Bind mount a volume
```

## `-p`

`-p 20030:20030` is okay.

# Fig
Fig is a tool for managing multiple contianers like Proclet
It links multiple containers by name.

# Login to the images.
```
docker exec -it <container> /bin/bash
```
