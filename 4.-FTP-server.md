# Very Secure FileTransferProtocol daemon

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
