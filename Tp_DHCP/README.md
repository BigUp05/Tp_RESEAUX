# TP04 - Mise en place d'un serveur DHCP avec ISC Kea et stockage des baux dans MariaDB

## Informations générales

- Matière : Services Réseaux Avancés
- Niveau : L3 GLSI A
- Année universitaire : 2026-2027

## Membres du groupe

- Étudiant 1 : Abdoulaye SARR
- Étudiant 2 :

### Objectif : Mettre en place un serveur DHCP avec Kea, enregistrer les baux dans une base MariaDB et vérifier qu'une machine cliente reçoit bien son adresse (cycle DORA et réservation par adresse MAC).

## Environnement de travail

Le TP est réalisé avec deux machines virtuelles VirtualBox reliées par un réseau interne « intnet ».

- VM serveur : Ubuntu 26.10 (hôte Bigup05U), carte enp0s3 sur le réseau interne
- Serveur DHCP : Kea DHCPv4 3.0.4
- Base de données : MariaDB 11.8.9
- VM cliente : hôte Bigup05, adresse MAC 08:00:27:fd:b0:94

Plan d'adressage :

- Sous-réseau : 192.168.10.0/24
- Adresse du serveur et passerelle : 192.168.10.1
- Plage dynamique : 192.168.10.100 à 192.168.10.200
- Adresse réservée au client : 192.168.10.50 (hors de la plage)
- Serveurs DNS distribués : 1.1.1.1 et 8.8.8.8
- Nom de domaine : glsi.local
- Durée de bail : 3600 secondes

## 1. Installation des paquets

J'installe le serveur Kea, l'outil d'administration kea-admin et MariaDB, puis je vérifie la version de Kea et l'état de MariaDB.

![installation des paquets](captures/install_paquets.png)

## 2. Création de la base de données et de l'utilisateur

Je crée la base kea et l'utilisateur kea. J'active aussi le paramètre log_bin_trust_function_creators, car le script d'initialisation de Kea crée des fonctions que MariaDB refuse sinon.

![création de la base kea](captures/creation_base_kea.png)

## 3. Création des tables de Kea

L'outil kea-admin crée toutes les tables dans la base. La version du schéma affichée est 30.0.

![initialisation du schéma](captures/initialisation_schema.png)

## 4. MariaDB à l'écoute

Le TP demande de modifier le fichier de configuration de MariaDB pour qu'il écoute sur toutes les interfaces. Sur Ubuntu 26.10, le fichier indiqué n'existe pas. MariaDB écoute sur 127.0.0.1, port 3306. Comme Kea et MariaDB sont sur la même machine et que Kea se connecte à 127.0.0.1, ça suffit pour la suite du TP.

## 5. Configuration de Kea

Je sauvegarde l'ancien fichier de configuration, puis j'écris le nouveau dans /etc/kea/kea-dhcp4.conf. Il contient :

- l'interface d'écoute enp0s3
- la base MySQL pour les baux
- le sous-réseau avec sa plage d'adresses
- les options envoyées aux clients : passerelle, DNS et domaine
- la réservation de 192.168.10.50 pour l'adresse MAC du client

![création du fichier de configuration](captures/creation_fichier_config.png)

Cette capture montre la première version du fichier. J'ai ajouté ensuite la bibliothèque du backend MySQL (voir la partie 8). Le fichier final est en annexe.

## 6. Droits du fichier de configuration

Le fichier contient le mot de passe de la base. Je le réserve à root et au groupe _kea.

![droits du fichier](captures/droits_fichier_config.png)

## 7. Vérification de la configuration

Kea vérifie lui-même le fichier sans lancer le service. Il n'y a aucune erreur : le sous-réseau 192.168.10.0/24 est chargé et Kea écoute sur enp0s3.

![vérification de la configuration](captures/verification_config.png)

## 8. Démarrage de Kea

Le démarrage a demandé deux corrections.

### 8.1 Backend MySQL à charger

Au premier démarrage, Kea s'arrête avec l'erreur « not compiled with support for lease database type: mysql ». Avec Kea 3.0, le backend MySQL est une bibliothèque qu'il faut déclarer dans la configuration. J'ai ajouté libdhcp_mysql.so.

### 8.2 Authentification à MariaDB

Kea s'arrête ensuite avec l'erreur « Authentication plugin 'mysql_native_password' cannot be loaded ». Le client MySQL 9 utilisé par Kea n'a plus ce plugin, alors que mon utilisateur kea l'utilisait. J'ai activé le plugin auth_mysql_sha2 dans MariaDB et recréé l'utilisateur kea avec le plugin caching_sha2_password.

![utilisateur kea avec caching_sha2_password](captures/utilisateur_caching_sha2.png)

Après cette correction, le plugin est actif, l'utilisateur kea accède aux tables et Kea démarre.

![démarrage de Kea](captures/demarrage_kea.png)

## 9. Test depuis la VM cliente

Sur la VM cliente, la carte enp0s3 est sur le même réseau interne et configurée en DHCP. Elle reçoit l'adresse 192.168.10.50, qui est l'adresse réservée à sa MAC et non une adresse de la plage.

![adresse obtenue par le client](captures/client_adresse_obtenue.png)

Les options reçues correspondent à la configuration : passerelle 192.168.10.1, DNS 1.1.1.1 et 8.8.8.8, domaine glsi.local, bail de 3600 secondes.

![options DHCP reçues](captures/client_options_dhcp.png)

Je relance la demande : le client retombe sur la même adresse, donc la réservation fonctionne bien.

![nouvelle demande](captures/client_nouvelle_demande.png)

## 10. Cycle DORA

La VM serveur n'a pas d'interface graphique. Je capture donc les échanges avec tcpdump pendant la demande du client.

![capture tcpdump](captures/dora_tcpdump.png)

On retrouve les quatre étapes :

- Discover : le client (0.0.0.0) cherche un serveur DHCP en broadcast
- Offer : le serveur 192.168.10.1 propose 192.168.10.50
- Request : le client accepte l'offre
- ACK : le serveur confirme et le bail commence

tcpdump affiche seulement le type BOOTP, « Request » pour le client et « Reply » pour le serveur. On reconnaît bien les deux paires Discover/Offer puis Request/ACK.

## 11. Vérification des baux dans MariaDB

Je consulte la table lease4. Elle contient le bail de 192.168.10.50 pour la MAC 08:00:27:fd:b0:94 et l'hôte bigup05. Les baux sont donc bien enregistrés dans MariaDB.

![baux dans la table lease4](captures/baux_lease4.png)

## Difficultés rencontrées

- Le fichier de configuration de MariaDB indiqué dans le TP n'existe pas sur Ubuntu 26.10 : MariaDB reste à l'écoute sur 127.0.0.1, ce qui suffit.
- Le client envoyait des demandes sans recevoir de réponse : Kea n'était pas démarré à cause des erreurs ci-dessous.
- La carte enp0s3 du serveur n'avait pas d'adresse fixe : je lui ai donné 192.168.10.1/24.
- Kea ne trouvait pas le backend MySQL : avec Kea 3.0, il faut charger la bibliothèque libdhcp_mysql.so.
- Kea ne pouvait pas s'authentifier à MariaDB : plugin mysql_native_password absent du client MySQL 9, remplacé par caching_sha2_password.
- La création de l'utilisateur avec le mot clé BY a donné une erreur de syntaxe : MariaDB demande IDENTIFIED VIA ... USING PASSWORD pour ce plugin.
- Le programme dhclient n'existe pas sur la VM cliente : j'ai utilisé NetworkManager pour faire la demande DHCP.

## Conclusion

Ce TP m'a permis de mettre en place un serveur DHCP avec Kea. Le serveur distribue des adresses sur le sous-réseau 192.168.10.0/24, le client reçoit toujours l'adresse 192.168.10.50 réservée à sa MAC, le cycle DORA est visible avec tcpdump et les baux sont stockés dans MariaDB. Les erreurs rencontrées avec Kea 3.0 sur Ubuntu 26.10 m'ont appris à lire les journaux de Kea pour trouver la cause d'un échec de démarrage.

## Annexe : configuration finale de /etc/kea/kea-dhcp4.conf

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "enp0s3" ] },
    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },
    "hooks-libraries": [
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql.so" },
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
    ],
    "lease-database": {
      "type": "mysql", "name": "kea", "user": "kea",
      "password": "passe123", "host": "127.0.0.1", "port": 3306
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [ {
      "id": 1,
      "subnet": "192.168.10.0/24",
      "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
      "option-data": [
        { "name": "routers", "data": "192.168.10.1" },
        { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
        { "name": "domain-name", "data": "glsi.local" }
      ],
      "reservations": [
        { "hw-address": "08:00:27:fd:b0:94", "ip-address": "192.168.10.50" }
      ]
    } ]
  }
}
```
