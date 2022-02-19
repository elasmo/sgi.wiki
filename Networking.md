
Set hostname:

`/etc/sys_id`

Set DNS:

`/etc/resolv.conf`

List enabled and disabled services and daemons:

`chkconfig`

Display network interface information:

`netstat -ian`

Change the primary network interface:
```
vi /etc/config/netif.options
...
if1name=ec3
...
```