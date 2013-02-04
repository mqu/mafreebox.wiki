**Module DHCP**: Permet la gestion de la fonction [DHCP](http://fr.wikipedia.org/wiki/DHCP) de la Freebox.

```
dhcp.status_get
dhcp.leases_get
dhcp.sleases_get
dhcp.config_get -> params
dhcp.config_set (params)
dhcp.slease_add (mac, ip, comment)
dhcp.slease_del (mac)
```