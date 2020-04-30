# NGINX 1.14 asennus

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

## Firewall

```
dnf install firewall-config
```




