* Need `etc/resolv.conf` for resolving DNS
# Create links instead of mounts
CentOS7 symlinks /bin to /usr/bin. We should use symlink instead of mounting for these points.
# /etc/alternatives