# All-in-One-VPN
One script to install all VPN applications: PPTP, IPSec, L2TP and OpenVPN.

And re-allocate server IP and change DNS mapping automatically by AWS python API.

Tested with Ubuntu 16.04 LTS on below clouds:

AWS EC2, AWS Lightsail, DigitalOcean

## Installation
Prerequisites: VPN applications have not been installed on the server.

1. Download scripts folder to your server.
2. Switch to root user and cd to scripts folder.
3. sh ./installVpnAllIn1.sh

## Firewall Settings
* Common:       TCP 22 (ssh)
* IPSec / L2TP: UDP 500, 4500, 1701
* PPTP:         TCP 1723
* OpenVPN:      As per installation
* Tinyproxy:    TCP 1979

## VPN Client Configuration
PPTP / IPSec / L2TP: Please refer to www3.petersvpn.com.

OpenVPN: TBD

**Trouble Shooting**

Windows 10 - L2TP over IPSec:

If it fails, you may need to change windows firewall settings. Please refer to this article.
https://www.magnumvpn.com/setup-windows-10-firewall-l2tp.html

## References:
IPSec / L2TP:  https://github.com/hwdsl2/setup-ipsec-vpn

PPTP: https://github.com/viljoviitanen/setup-simple-pptp-vpn

OpenVPN: https://github.com/Nyr/openvpn-install

## License

<a href="http://creativecommons.org/licenses/by-sa/3.0/" target="_blank">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>  

