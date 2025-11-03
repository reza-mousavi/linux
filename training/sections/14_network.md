# Networks

Connected Computers, IP, IPV4, IPV6

NAT
Network access translation, where a network address is translated in another context by a router

## Network Classes

- **Class A:** (NHHH) :
    - first octet as network identifier
    - First bit of first oct is always zero
    - there are a maximum of 126 Class A networks available
    - 16.7 million unique hosts on its network.
    - From 1.0.0.0 to 127.255.255.255.
- **Class B:** (NNHH)
    - first two octets as network identifier
    - first two bits of the first octet are always set to binary 10,
    - so there are a maximum of 16,384 (14-bits) class b networks
    - can support a maximum of 65,536 unique hosts
    - The range of host addresses is from 128.0.0.0 to 191.255.255.255.
- **Class C:** (NNNH)
    - first three octets of the IP address as network identifier.
    - The first three bits of the first octet are set to binary 110,
    - so almost 2.1 million (21-bits) Class C networks are available.
    - These are most common for smaller networks which don't have many unique hosts.
- **Class D:** Multicast
- **Class C:** Unused for now


## Assigning IP address

- static
- dynamic, DHCP # Dynamic Host Configuration Protocol  which requires restart

## Name resolution

- DNS
- /etc/hosts
- hostname command
- loobpack # The special hostname localhost is associated with the IP address 127.0.0.1

## Network Configuration Files

Based on distro located either on 
- `cat /etc/network`
- `/etc/sysconfig/network`

## Transfer Protocols

There are different approaches to transfer files between systems:

- NFS # Client Server
- FTP # Client Server
  - SFTP
- SCP
- SSH

## NFS

Network file System
 
- server
- client

### Server

- `sudo systemctl start nfs` # start nfs daemon, nfs-server on REHL
- configure `/etc/exports`

### Client
- edit `/etc/fstabs`
 - `servername:/projects /mnt/nfs/projects nfs defaults 0 0`### Server

## Commands

- `ifconfig` — Show network interfaces
- `ip` — Show IP addrese of machine
  - `ip addr show` — Show IP addresses
  - `ip route show` — Show routing table
  - `ip route` — ?
- `ping host` — Test network connectivity
- `route -n` — Show routing table
- `traceroute host` — Trace network route
- `ethtool` — Query/set network interface parameters
- `netstat` — Show network connections
- `nmap host` — Scan open ports
- `tcpdump` — Capture network traffic
- `iptraf` — Monitor network traffic
- `mtr host` — Network diagnostic tool
- `dig host` — Query DNS
- `nslookup host` — Query DNS

## Get Content from Web

- `wget url` — Download files from web
- `curl url` — Transfer data from/to server
- `ftp` — File transfer protocol client
- `sftp` — Secure file transfer protocol client
- `ssh user@host` — Secure shell connection
- `scp file user@host:/path` — Secure copy files

