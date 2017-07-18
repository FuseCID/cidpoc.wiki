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
sudo wget -O /etc/openvpn/client/Amsterdam-AMS2-udp.ovpn https://redhat.service-now.com/sys_attachment.do?sys_id=7fa90bf413d47640daa77b304244b090
```

Connect

```
sudo openvpn --config /etc/openvpn/client/Amsterdam-AMS2-udp.ovpn
...
Tue Jul 18 05:44:27 2017 OpenVPN 2.4.3 x86_64-redhat-linux-gnu [Fedora EPEL patched] [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [MH/PKTINFO] [AEAD] built on Jun 21 2017
Tue Jul 18 05:44:27 2017 library versions: OpenSSL 1.0.1e-fips 11 Feb 2013, LZO 2.06
Enter Auth Username: tdiesler
Enter Auth Password: ******************
Tue Jul 18 05:44:42 2017 TCP/UDP: Preserving recently used remote address: [AF_INET]209.132.186.220:443
Tue Jul 18 05:44:42 2017 UDP link local: (not bound)
Tue Jul 18 05:44:42 2017 UDP link remote: [AF_INET]209.132.186.220:443
Tue Jul 18 05:44:42 2017 WARNING: 'link-mtu' is used inconsistently, local='link-mtu 1557', remote='link-mtu 1417'
Tue Jul 18 05:44:42 2017 WARNING: 'tun-mtu' is used inconsistently, local='tun-mtu 1500', remote='tun-mtu 1360'
Tue Jul 18 05:44:42 2017 [ovpn.redhat.com] Peer Connection Initiated with [AF_INET]209.132.186.220:443
Tue Jul 18 05:44:43 2017 Option 'explicit-exit-notify' in [PUSH-OPTIONS]:8 is ignored by previous <connection> blocks 
Tue Jul 18 05:44:43 2017 TUN/TAP device tun0 opened
Tue Jul 18 05:44:43 2017 do_ifconfig, tt->did_ifconfig_ipv6_setup=0
Tue Jul 18 05:44:43 2017 /sbin/ip link set dev tun0 up mtu 1500
Tue Jul 18 05:44:43 2017 /sbin/ip addr add dev tun0 10.36.118.33/22 broadcast 10.36.119.255
Tue Jul 18 05:44:49 2017 Initialization Sequence Completed
```