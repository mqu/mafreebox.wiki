Vous voici sur la page d'accueil du Wiki : Mafreebox. Toute contribution en tout genre sera acceptée avec ma plus grande bénédiction. N'hésitez pas à cloner, github adore ça, ... moi aussi.

## Mais quezako:
Mafreebox est une implémentation PHP et Ruby de l'API JSON permettant l'accès à l'interface d'administration de la Freebox. Cette interface est accessible depuis votre domicile à l'adresse : <http://mafreebox.freebox.fr/> et permet de gérer les différents éléments de la Freebox V6, dite Freebox Révolution.

Il est aussi possible de rendre cette interface visible depuis l'Internet, ce qui vous permettra de télé-administrer ou superviser votre Freebox depuis l'extérieur (machine virtuelle, cloud, ...). Généralement, l'interface sera visible avec votre adresse IP externe : http://<votre adresse IP>/

Les fonctions de téléchargement sont régulièrement utilisées pour compenser le manque de débit des lignes ADSL qui sont particulièrement assymétrique : débit très faible en upload (remontée d'information). L'idée consiste a démarrer les transferts volumineux en pleine nuit, ce qui n'encombre pas la bande passante pendant la journée. Hormis l’asynchronisme du téléchargement, cette méthode ne présente que des avantages.

L'API repose principalement sur le standard [JSON](http://fr.wikipedia.org/wiki/JavaScript_Object_Notation) et facilite le développement et l’interfaçage avec les langages de développement. Cette API peut changer au gré des évolutions du firmware de la Freebox avec la menace que certaines évolutions brisent la compatibilité des logiciels existants. Mais jusqu'à maintenant il n'y a eu que peu d'évolutions bloquantes. Nous ne pourrons garantir une pérennité que dans la mesure du possible. Dans le domaine du logiciel libre, nul n'est tenu à l'impossible.

Cette Freebox est constituée de 2 boitiers :
- un boitier d'accès à Internet (ADSL ou fibre). Il contient un disque dur de 250Go,
- un boitier multimédia comprenant un lecteur blueray et une interface DVI.

## Documentation:
L'interface d'administration permet de gérer les fonctions suivantes réparties en modules, implémentant des fonctions JSON :
- **Account** : account basic http authentication account.unknown
- **Conn** : informations et gestion de la connexion Internet,
- **[[DHCP]]** : Gestion du serveur DHCP,
- **[[Download]]** : Gestionnaire de téléchargement ftp/http/torrent. 
- **[[Ftp]]** : gestion du serveur FTP,
- **Fs** : Systeme de fichiers : Fonctions permettant de lister et de gérer les fichiers du NAS.
- **Fw** : Firewall : Fonctions permettant d'interagir avec le firewall.
- **Igd** : UPnP IGD : Fonctions permettant de configurer l'UPnP IGD (Internet Gateway Device).
- **IPv6** : Fonctions permettant de configurer IPv6
- **Lan** : Fonctions permettant de configurer le réseau LAN.
- **Lcd** : Afficheur Fonctions permettant de controler l'afficheur de la Freebox.
- **[[Phone]]** : Gestion de la ligne téléphonique analogique et de la base DECT.
- **Share** : Partage Windows : Fonctions permettant d'interagir avec la fonction de partage Windows de la Freebox.
- **Storage** : Systeme de stockage : Gestion du disque dur interne et des disques externe connectés au NAS.
- **[[System]]** : fonctions système de la Freebox,
- **User** : Utilisateurs : Permet de modifier les paramétres utilisateur du boîtier NAS.
- **WiFi** : Fonctions permettant de paramétrer le réseau sans-fil.

Modules supplémentaires :
- **RRD** : extraction des graphes RRD (connexion ADSL, signal/bruit, download)
- **FsUnix** : commandes Unix-like (mv, rm, cp, mirror, save).

Organisation du code :
- la classe Mafreebox assure les services de base : login, execution des requêtes JSON,
- les différentes sous-classes, par délégation implémentent les différents services.

## Actualité :
- janvier 2013 : suite à la découverte d'une [faille](http://korben.info/une-faille-dans-la-freebox-v6.html) de sécurité de type CSRF, un nouvel attribut doit être transmis dans le header de certaines requêtes. Il s'agit de l'attribut : _X-FBX-CSRF-Token_. Cet attribut est géré par cette bibliothèque.

## Liens:
- [documentation](https://github.com/mqu/mafreebox/tree/master/doc/api) originale embarquée sur le firmware de la Freebox au format HTML. Cette documentation cachée a au fil des évolutions du firmware été supprimée. Il conviendra de la convertir et de l'intégrer à ce Wiki (ou un autre).
- la même [documentation](http://37.59.126.61/marc/github/mafreebox/doc/api/) sur un serveur Web permettant de lire plus simplement les pages au format HTML,
- [documentation originale](http://www.freebox-v6.fr/wiki/index.php?title=API) concernant l'API Freebox.
- l'API de la gestion de la [télécommande](http://dev.freebox.fr/sdk/) [blog](http://dev.freebox.fr/blog/?p=790) sur le même sujet, la même chose en [shell](http://ng.babeuk.net/index.php/2010/09/19/6-pilotez-votre-freebox-hd-avec-votre-shell) (bash)
- autres API de la Freebox : http://www.freenews.fr/spip.php?article8202
- [Transmission](http://www.transmissionbt.com/) est un client [Bittorent](http://fr.wikipedia.org/wiki/BitTorrent_%28protocole%29) permettant d'effectuer des téléchargement en P2P. La version actuelle est la 2.12. Une API [Json](http://www.siteduzero.com/forum/sujet/freebox-server-v6-transmission-remote-gui-desactiver-dht-26413) et [une autre](http://www.freebox-v6.fr/wiki/index.php?title=T%C3%A9l%C3%A9charger_des_fichiers_avec_la_SeedBox#Configurer_finement_la_SeedBox_gr.C3.A2ce_au_RPC) permet de gérer via requêtes RPC, le client Transmission. Une documentation [complète](https://trac.transmissionbt.com/wiki/rpc) est disponible sur le site de Transmission. Des implémentations existent dans différents langages dont php, [ruby](https://bugsplat.info/2010-11-27-using-the-transmission-rpc-interface-to-organize-torrents.html).
- petit [script](https://github.com/sputnick-dev/freebox_wifi_on-off) permettant d'activer le wifi de la freebox (perl + php).
- scripts Python : https://github.com/cart0uche/pyfree ; fonctionnel en V2

### autre liens :
- l'api [SOAP](http://www.ovh.com/soapi/) du prestataire OVH, sans doute un modèle du genre.

## TODO:

Ruby :
- voir si l'API [mechanize](https://github.com/sparklemotion/mechanize) ne serait pas plus efficiente.
