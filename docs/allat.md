# Reinstall Docker Engine
doesnt need to add setup docker apt repository for reinstall
## 1. Stop and disable Docker Services
avoiding locked files and mounts during removal
```bash
sudo systemctl disable --now docker.service docker.socket containerd.service
```

check the system it should be inactive
```bash
systemctl is-active docker docker.socket containerd
```
## 2. Purge the docker related engine
```bash
sudo apt purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras
sudo apt autoremove --purge
```

## 3. Delete Docker and containerd data directories
```bash
sudo rm -rf /var/lib/docker /var/lib/containerd
```

## 4. Remove configuration files, socket, and systemd drop-ins
```bash
sudo rm -rf /etc/docker /etc/systemd/system/docker.service.d
sudo rm -f /var/run/docker.sock
rm -rf ~/.docker
```

## 5. Install It
```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

verify does the docker runs
```bash
sudo systemctl status docker
```

## tips
using docker without sudo
1. Add the docker into group
```bash
sudo groupadd docker
```
2. Add the user
```bash
sudo gpasswd -a $changeintoyouruser docker
```
3. Restart the services
```bash
sudo systemctl restart docker.socket docker.service
reboot # if the sudo still needed reboot the system is required
```
