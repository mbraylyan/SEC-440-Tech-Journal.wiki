### Overview

This project involves configuring the OPT segment of our network, web02, and 2 HAProxy machines, both with `keepalived` setup.

## Order of Operations

1. vyos OPT network and VRRP
2. web02
3. HAProxy servers up and running
4. keepalived and HAProxy


## How to Start

### vyos01

* These are the final configs at the end of the lab. The NAT rules needed to be properly updated to point to the VRRP address of the HAProxy servers at the end.

```
set interfaces ethernet eth2 address '10.0.6.2/24'
set interfaces ethernet eth2 description 'SEC440-OPT'
set nat source rule 20 description 'NAT from OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
set service dns forwarding allow-from '10.0.6.0/24'
set high-availability vrrp group optgroup address 10.0.6.1/24
set high-availability vrrp group optgroup interface 'eth2'
set high-availability vrrp group optgroup priority '200'
set high-availability vrrp group optgroup vrid '20'
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding listen-address '10.0.6.2'
```

### vyos02

```
set interfaces ethernet eth2 address '10.0.6.3/24'
set interfaces ethernet eth2 description 'SEC440-OPT'
set nat source rule 20 description 'NAT from OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
set service dns forwarding allow-from '10.0.6.0/24'
set high-availability vrrp group optgroup address 10.0.6.1/24
set high-availability vrrp group optgroup interface 'eth2'
set high-availability vrrp group optgroup priority '100'
set high-availability vrrp group optgroup vrid '20'
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding listen-address '10.0.6.3'
```
### web02

* basic config (users, hostname)
* nmtui for IPs and DNS
* httpd for the website
* make sure the web02 website is distinct from the web01 website

### HAProxy

**ha1 Netplan**

![image](https://github.com/mbraylyan/SEC-440-Tech-Journal/assets/71139353/65fdf386-9f3e-494f-9d69-d1e02ff6e6aa)

**ha2 Netplan**

![image](https://github.com/mbraylyan/SEC-440-Tech-Journal/assets/71139353/2d94e717-4999-4a68-9023-00e7e98f2d6c)

This [guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-highly-available-haproxy-servers-with-keepalived-and-reserved-ips-on-ubuntu-14-04) is a good resource for configuring HAProxy. Both of my configuration files are located in the [code section](https://github.com/mbraylyan/SEC-440-Tech-Journal/blob/main/Vyos%20Configs/week5_1haproxy.cfg) of this repository.


### keepalived

This [guide](https://www.questioncomputer.com/how-to-install-and-lab-keepalived-on-ubuntu-20-04-and-rocky-linux-8-5/) is good for keepalived configs, the exact configs I used are available in the [code section](https://github.com/mbraylyan/SEC-440-Tech-Journal/blob/main/Vyos%20Configs/1keepalived.conf) of this repository. 
<br>
<br>
keepalived is basically just VRRP, so the configs are extremely similar, and make it easy to understand.


### Reflections
This lab wasn't too bad, there were a lot of good resources online, and most of the concepts were straightforwards.
