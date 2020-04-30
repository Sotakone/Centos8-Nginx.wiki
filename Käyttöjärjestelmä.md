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

## NGINX

Install the nginx package with:

```
su -l
dnf install nginx
```

After the installation is finished, run the following commands to enable and start the server:
```
systemctl enable nginx
systemctl start nginx
```
This will make Nginx start at system boot.


