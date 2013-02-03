Vous voici sur la page d'accueil du Wiki : Mafreebox. Toute contribution en tout genre sera acceptée avec ma plus grande bénédiction. N'hésitez pas à cloner, github adore ca, ... moi aussi.

## Mais quezako:
Mafreebox est une implémentation PHP de l'API JSON permettant l'accès à l'interface d'administration de la Freebox. Cette interface est accessible depuis votre domicile à l'adresse : http://mafreebox.freebox.fr/ et permet de gérer les différents éléments de la Freebox V6, dite Freebox Révolution.

Cette Freebox est constituée de 2 boitiers :
- un boitier d'accès à Internet (ADSL ou fibre). Il contient un disque dur de 250Go,
- un boitier multimédia comprenant un lecteur blueray et une interface DVI.

## Documentation:
L'interface d'administration permet de gérer les fonctions suivantes réparties en modules, implémentant des fonctions JSON :
- **Account** : account basic http authentication account.unknown
- **DHCP** : Gestion du serveur DHCP,
- **Download** : Gestionnaire de téléchargement ftp/http/torrent. 
- **Ftp** : gestion du serveur FTP,
- **Fs** : Systeme de fichiers : Fonctions permettant de lister et de gérer les fichiers du NAS.
- **Fw** : Firewall : Fonctions permettant d'interagir avec le firewall.
- **Igd** : UPnP IGD : Fonctions permettant de configurer l'UPnP IGD (Internet Gateway Device).
- **IPv6** : Fonctions permettant de configurer IPv6
- **Lan** : Fonctions permettant de configurer le réseau LAN.
- **Lcd** : Afficheur Fonctions permettant de controler l'afficheur de la Freebox.
- **Phone** : Gestion de la ligne téléphonique analogique et de la base DECT.
- **Share** : Partage Windows : Fonctions permettant d'interagir avec la fonction de partage Windows de la Freebox.
- **Storage** : Systeme de stockage : Gestion du disque dur interne et des disques externe connectés au NAS.
- **System** : fonctions système de la Freebox,
- **User** : Utilisateurs : Permet de modifier les paramétres utilisateur du boîtier NAS.
- **WiFi** : Fonctions permettant de paramétrer le rÃ©seau sans-fil.

## Liens:
- [documentation](https://github.com/mqu/mafreebox/tree/master/doc/api) originale embarquée sur le firmware de la Freebox au format HTML. Cette documentation cachée a au fil des évolutions du firmware été supprimée. Il conviendra de la convertir et de l'intégrer à ce Wiki (ou un autre).

