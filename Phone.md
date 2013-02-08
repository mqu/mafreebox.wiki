**Module Phone (Téléphonie)** : 

Contrôle de la ligne téléphonique analogique et de la base DECT.


**Methodes:**
```
phone.status : Récupère l'état du matériel et de la ligne téléphonique. 
phone.fxs_ring(bool) : fait sonner le téléphone rattaché à la Freebox,
phone.dect_paging(active) : Active la recherche (sonnerie) de satellites DECT. 
phone.dect_registration_set(active) : Active ou désactive l'association de la base DECT de la freebox. 
phone.dect_params_set(params) : Modifie les réglages d'enregistrement dect DECT 
phone.dect_delete(id) : Supprime les associations de tous les satellites de la base DECT de la freebox. 
```
**Méthode supplémentaire** :
- Phone::logs() : extraction de l'historique des appels reçus et passés.

valeur retournée :

```
array:
 - calls(array : log-record) : liste des appels passés.
 - received(array : log-record) : liste des appels reçus
```
avec :

log-record:
- date : string : date et heure
- name : phone number or name
- number : phone-number
- duration : durée ou appel manqué
