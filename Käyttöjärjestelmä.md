# Centos8 

Koneeseen asennettiin Centos 8.1.1911 x64

## Open VM Tools
Asennuksen jälkeen asennettiin Open VM Tools komennolla

```
su -l
dnf install open-vm-tools
```

## WebMin
WebMin asennettiin seuraavaksi komennoilla

Open your favorite text editor and create the repository file:
```
nano /etc/yum.repos.d/webmin.repo
```
Paste the following content into the file:
```
[Webmin]
name=Webmin Distribution Neutral
#baseurl=https://download.webmin.com/download/yum
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1
```
Import the Webmin GPG key using the following rpm command:
```
rpm --import http://www.webmin.com/jcameron-key.asc
```
Install the latest version of Webmin by typing:
```
dnf install webmin
```

## Firewall

Installed GUI into buildin-firewall.
```
dnf install firewall-config
```

| Protocol | Source | Target | Rule |
|---|---|---|---|
| tcp 80 | any | 192.168.196.131/32 | Permit |
| tcp 10000 | any | 192.168.196.131/32 | Permit |

## VSFTPD

Installed VSFTPD as an FTP-server

```
su -l
dnf install vsftpd
```
Start the vsftpd daemon and enable it to start at boot time automatically:
```
systemctl enable vsftpd --now
```
Verify the service status:
```
sudo systemctl status vsftpd
```
