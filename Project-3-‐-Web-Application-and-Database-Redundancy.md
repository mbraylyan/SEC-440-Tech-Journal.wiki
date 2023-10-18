### Overview

This project involved configuring a Galera Cluster, and setting up redundant databases and a php frontend to interact with them.


## How to Start

### Basic Config

* All 3 "u" boxes use ubuntu, so set them up with netplan and make sure they're setup in keepalived on the HAProxy servers. I **highly** recommend creating a snapshot here, as the actual configuration for Galera gave me some trouble.

### Galera

