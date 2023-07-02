# All-in-One-VPN
One script to install all VPN applications: PPTP, IPSec, L2TP, IKEv2, and OpenVPN.

And reallocate server IP and change DNS mapping automatically by AWS python API.

Tested with Ubuntu 16.04, and Ubuntu 20.04 on the below clouds:

AWS EC2, AWS Lightsail, DigitalOcean

## Install - VPN services
Prerequisites: VPN applications have not been installed on the server.

1. Download scripts folder to your server.
2. Switch to root user (sudo su) and cd to scripts folder.
3. sh ./installVpnAllIn1.sh

**Sample IKEv2 setup output:**
```
IKEv2 setup successful. Details for IKEv2 mode:

VPN server address: sanpingshui.com
VPN client name: peter

Client configuration is available at:
/root/peter.p12 (for Windows & Linux, and Android 11+)
/root/peter.sswan (for Android)
/root/peter.mobileconfig (for iOS & macOS)

Next steps: Configure IKEv2 clients. See:
https://vpnsetup.net/ikev2
```
## Install - AWS VPS robot
If you need to re-allocate server IP and change DNS mapping automatically by AWS python API (Using AWS lightsail and Route 53 services), follow below steps.

1. Download aws_vps_robot folder to your server.
2. Follow python_pkg_install_note.txt to install prerequisites: python3, virtualenv, aws cli, boto3, numpy.
2. Switch to root user and cd to aws_vps_robot/pybot folder to run it now, or schedule it on crontab.
3. python3 changeStaticIP.py

## Firewall Settings
* IPSec / L2TP / IKEv2: UDP 500, 4500, 1701 (seems optional)
* PPTP:                 TCP 1723
* OpenVPN:              As per installation
* Tinyproxy:            TCP 1979

### iptables settings
* IPSec / L2TP / IKEv2: Saved in `/etc/iptables.rules` and restored on bootup using script `/etc/network/if-pre-up.d/iptablesload`. 

Note: Neither `iptables-persistent` nor `netfilter-persistent` is used to manage persistent iptables in this case.
* Others:               Managed directly in /etc/rc.local for simplicity.

## VPN Client Configuration
IKEv2 (Recommended) / IPSec / L2TP: https://github.com/hwdsl2/setup-ipsec-vpn or https://sanpingshui.com/static/index_vpn.html.

PPTP: https://sanpingshui.com/static/index_vpn.html

OpenVPN: TBD

**Trouble Shooting**

Windows 10 - L2TP over IPSec:

If it fails, you may need to change Windows firewall settings. Please refer to this article.
https://www.magnumvpn.com/setup-windows-10-firewall-l2tp.html

## Restart services
PPTP:
```
service pptpd restart
```

IPSec, L2TP:
```
service ipsec restart
service xl2tpd restart
```

## Upgrade - VPN services
IPSEC / L2TP / IKEv2 (libreswan): Use [https://github.com/hwdsl2/setup-ipsec-vpn/tree/master/extras/vpnupgrade_ubuntu.sh](https://github.com/hwdsl2/setup-ipsec-vpn/blob/master/extras/vpnupgrade_ubuntu.sh)

## Uninstall - VPN services
Refer to scripts/readme_uninstall.txt

## User Management
* PPTP / IPSec / L2TP: run ./manageuser.sh.
* IKEv2: Use helper script (installed to /usr/bin/), check `ikev2.sh -h` for usage, e.g. list profile: `ikev2.sh --listclients`.

  Check [here](https://github.com/hwdsl2/setup-ipsec-vpn/blob/master/docs/ikev2-howto.md#update-ikev2-helper-script) for more details.
* OpenVPN: To create VPN client profiles, run ./openvpn/openvpn-install.sh.


## Credits / References
IPSec / L2TP / IKEv2:  https://github.com/hwdsl2/setup-ipsec-vpn

PPTP: https://github.com/viljoviitanen/setup-simple-pptp-vpn

OpenVPN: https://github.com/Nyr/openvpn-install

## License

<a href="http://creativecommons.org/licenses/by-sa/3.0/" target="_blank">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>  

