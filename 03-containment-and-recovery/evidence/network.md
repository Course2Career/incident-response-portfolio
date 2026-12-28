# Harbourside network: current design

```
                 Internet
                    |
             [ Edge firewall ]
                    |
   +----------------+-----------------------------+
   |            Head office LAN 10.20.0.0/16      |
   |  Office PCs (10.20.4.0/24)                   |
   |  Servers (10.20.10.0/24): file server        |
   |    hbl-fs01, TMS server, domain controller   |
   |  Backup server (10.20.10.50)                 |
   |  Customer portal web server (10.20.10.80)    |
   +----------------+-----------------------------+
                    |
          Site-to-site VPNs to the three depots
          (depot networks 10.21.0.0/16, 10.22.0.0/16, 10.23.0.0/16)
```

**Notes from the IT team**

- Office PCs, servers, the backup server and the customer portal are all on one flat network. Any device can reach any other device on any port.
- The customer portal web server is reachable from the internet through the edge firewall on port 443. It sits on the same network as the file server.
- Depot networks are linked to head office with no filtering. Depot handheld scanners can reach the head office servers.
- The backup server is joined to the domain. IT staff sign in to it with their normal domain admin accounts.
- Backups are copied each night to a cloud storage account. The account allows files to be deleted or overwritten.
- Remote desktop (RDP) is enabled on all servers for the IT team.
- There is no network access control. Any device plugged into a wall port gets an address.
