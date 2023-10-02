### Overview

This project involves configuring the OPT segment of our network, web02, and 2 HAProxy machines, both with `keepalived` setup.

## Order of Operations

1. vyos OPT network and VRRP
2. web02
3. HAProxy servers up and running
4. keepalived and HAProxy


## How to Start

### vyos01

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



### Reflections

