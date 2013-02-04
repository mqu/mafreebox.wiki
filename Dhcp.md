**Module DHCP**: Permet la gestion de la fonction [DHCP](http://fr.wikipedia.org/wiki/DHCP) de la Freebox.

```
dhcp.status_get : Retourne l'état du serveur dhcp
dhcp.leases_get : Retourne la liste des baux DHCP courants. 
dhcp.sleases_get : liste des baux statiques
dhcp.config_get :: params : Retourne la configuration du serveur DHCP 
dhcp.config_set (params) : Modifie la configuration du serveur DHCP selon les parametres "params"
dhcp.slease_add (mac, ip, comment) : Ajoute un bail statique 
dhcp.slease_del (mac) : supprime un bail statique
```



| method | in | out | desc | comments |
|--------|----|-----|------|----------|
| dhcp.status_get | - |   | Retourne l'état du serveur dhcp | - |
| dhcp.leases_get | in | out | Retourne la liste des baux DHCP courants | comments |
| dhcp.sleases_get | in | out | liste des baux statiques | comments |
| dhcp.config_get | - | params | Retourne la configuration du serveur DHCP | comments |
| dhcp.config_set | params | - | Modifie la configuration du serveur DHCP selon les parametres "params" | comments |
| dhcp.slease_add | in | out | Ajoute un bail statique  | comments |
| dhcp.slease_del | in | out | supprime un bail statique | comments |




