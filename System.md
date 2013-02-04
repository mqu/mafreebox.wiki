**Module System** :

Le module System permet d'obtenir des informations dites systèmes liées à la configuration matérielle de la Freebox : n° de série, adresse MAC, version du firmware, et cerise sur le gateau, de rebooter la Freebox.

```
- system.uptime_get() : retourne le temps écoulé depuis la mise en route de la freebox (en secondes)
- system.mac_address_get() : adresse MAC de la FB
- system.serial_get() : n° de série de la FB
- system.reboot ([timeout]) : Redémarre la freebox (timeout = temps d'attente en secondes)
- system.fw_release_get() : renvoie la version courante du firmware
```
