### Uninstall Docker
`sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras`   
```
sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd
```

#### Can't remove `/var/lib/docker`
```
sudo rm -rf /var/lib/docker
rm: cannot remove '/var/lib/docker': Device or resource busy
```
`cat /proc/mounts | grep docker`   
`sudo umount /var/lib/docker`