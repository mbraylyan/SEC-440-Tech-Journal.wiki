### Overview

This project involved configuring the first parts of the network for the class, including vyos01, vyos02, xubuntu-lan, xubuntu-wan, web01, and various other functions such as 2FA SSH onto web01 and VRRP between the two vyos machines.

## How to Start

The first priority is getting connectivity and DNS on all of the involved machines other than vyos02, which can be done alongside VRRP later on. Make sure to properly set up NAT, DNS forwarding, and other basic configurational stuff, such as changing default passwords and hostnames. 
The command for easily transferring vyos configurations is below.
<br>
<br>
`show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"`

## vyos01

### Interfaces and System/Network Information

```
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos01'
set system name-server '10.0.17.2'
set interfaces ethernet eth0 address '10.0.17.11/24'
set interfaces ethernet eth0 description 'SEC440-WAN'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'SEC440-LAN'
```
### Port and DNS Forwarding

```
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.2'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding system
```

### SSH and HTTP to web01

```
set nat destination rule 10 description 'HTTP->web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
set nat destination rule 11 description 'SSH->web01'
set nat destination rule 11 destination port '22'
set nat destination rule 11 inbound-interface 'eth0'
set nat destination rule 11 protocol 'tcp'
set nat destination rule 11 translation address '10.0.5.100'
set nat destination rule 11 translation port '22'
```

### VRRP Configurations

```
set high-availability vrrp group langroup address 10.0.5.1/24
set high-availability vrrp group langroup interface 'eth1'
set high-availability vrrp group langroup priority '200'
set high-availability vrrp group langroup vrid '10'
set high-availability vrrp group wangroup01 address 10.0.17.101/24
set high-availability vrrp group wangroup01 interface 'eth0'
set high-availability vrrp group wangroup01 priority '200'
set high-availability vrrp group wangroup01 vrid '151'
```
Make sure the priority for the primary server is higher, and that all other information matches between VRRP configurations. VRRP is tied to the interface, meaning that each interface needs its own configuration. There is a third interface on this system for the OPT network, but that was not required for this project's completion.

## vyos02

### Interfaces and System/Network Information

```
set service ssh listen-address '0.0.0.0'
set system host-name 'vyos02'
set system name-server '10.0.17.2
set interfaces ethernet eth0 address '10.0.17.71/24'
set interfaces ethernet eth0 description 'SEC440-WAN'
set interfaces ethernet eth1 address '10.0.5.3/24'
set interfaces ethernet eth1 description 'SEC440-LAN'
```
### Port and DNS Forwarding

```
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.3'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding system
```

### SSH and HTTP to web01

```
set nat destination rule 10 description 'HTTP->web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
set nat destination rule 10 translation port '80'
set nat destination rule 11 description 'SSH->web01'
set nat destination rule 11 destination port '22'
set nat destination rule 11 inbound-interface 'eth0'
set nat destination rule 11 protocol 'tcp'
set nat destination rule 11 translation address '10.0.5.100'
set nat destination rule 11 translation port '22'
```

### VRRP Configurations

```
set high-availability vrrp group langroup address 10.0.5.1/24
set high-availability vrrp group langroup interface 'eth1'
set high-availability vrrp group langroup priority '100'
set high-availability vrrp group langroup vrid '10'
set high-availability vrrp group wangroup01 address 10.0.17.101/24
set high-availability vrrp group wangroup01 interface 'eth0'
set high-availability vrrp group wangroup01 priority '100'
set high-availability vrrp group wangroup01 vrid '151'
```
You'll notice that the priority on this configuration is lower, vyos01 is the primary firewall and needs higher priority on VRRP.

## xubuntu-lan and xubuntu-wan

These systems are running Kali, and have a GUI for network configuration. For the most part, the configuration initially is standard but there are several important things to make note of listed below.
<br>
* Both systems are potentially valuable to set up Chrome Remote Desktop (CRD) on, though xubuntu-lan should be the primary machine for ssh-ing into the firewalls.
* After VRRP is set up, configurations need to be changed. The gateway IP should reflect the **Virtual IP** assigned through VRRP, while the DNS should reference all 3 potential IPs. This is the same case for web01. An example is below.

![image](https://github.com/mbraylyan/SEC-440-Tech-Journal/assets/71139353/c039dacc-61c3-4307-aa2d-0bc2f2d0aedf)

This is xubuntu-lan's configuration, `10.0.5.1` is the VRRP assigned **Virtual IP**, the DNS servers represent the IPs of each possible gateway: vyos01, vyos02 and the VRRP shared between both. 

## web01

web01 is running CentOS, and can be configured through `nmtui`. The complex parts of this configuration are the same in type to the xunbuntu systems, where settings need to be adjusted once VRRP is configured.

### HTTPD

```
sudo yum update httpd
sudo yum install httpd

sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

systemctl start httpd
systemctl status httpd
```
<br>
Create an `index.html` file in `var/www/html` to help identify the website. Make sure to restart httpd afterwards.

## 2FA with SSH through Google Authenticator

The first two steps of this [DigitalOcean Guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7) are the steps I followed. They'll be outlined below for convenience.

```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install google-authenticator
google-authenticator
```
Below are the configuration questions it asks during setup after running `google-authenticator`. 
   * time-based token authentication - y
   * update `./.google_authenticator` - y
   * login restriction for safety - y (y for safety, n for convenience)
   * extra working tokens - n
   * limit login attempts - y

Add the following line at the bottom of `/etc/pam.d/sshd`

`auth required pam_google_authenticator.so nullok`

Enable `ChallengeResponseAuthentication` in `/etc/ssh/sshd_config`

Restart sshd after editing these files.


### Reflections

Realistically speaking, this lab wasn't that difficult. I struggled with so much nonsense that was fundamental knowledge that I really shouldn't have struggled with. I skipped steps, like forgetting to actually enable httpd after installation, which cost me over 30 minutes trying to troubleshoot. VRRP is cool, and seems like something incredibly valuable, and 2FA was much easier to set up than I expected. Fun lab, would've been more enjoyable if my memory wasn't so bad.