Install OpenVPN

```
sudo wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo rpm -ivh epel-release-latest-7.noarch.rpm
sudo yum-config-manager --enable epel
sudo yum install openvpn easy-rsa
```

Download the Configuration

[KB0005426: Set up the OpenVPN Connect app for the Red Hat VPN](https://redhat.service-now.com/rh_ess/kb_view.do?sysparm_article=KB0005426)

```
sudo wget -O Amsterdam-AMS2-udp.ovpn https://redhat.service-now.com/sys_attachment.do?sys_id=7fa90bf413d47640daa77b304244b090
```