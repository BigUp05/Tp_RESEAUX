# TP05 - Mise en place d'un serveur DNS avec BIND9

## Informations générales

- Matière : Services Réseaux Avancés
- Niveau : L3 GLSI A
- Année universitaire : 2026-2027

## Membres du groupe

- Étudiant 1 : Abdoulaye SARR
- Étudiant 2 :

### Objectif : Mettre en place un serveur DNS avec BIND9 qui fait autorité pour la zone glsi.local et sa zone inverse, configuré comme résolveur avec cache, et vérifier la résolution des noms depuis la VM et depuis un client Windows.

## Environnement de travail

Le TP est réalisé avec une machine virtuelle VirtualBox et la machine Windows qui l'héberge, reliées par le réseau privé hôte.

- VM serveur : Ubuntu 26.10 (hôte Bigup05U), carte enp0s9 sur le réseau privé hôte
- Serveur DNS : BIND9 9.20.24
- Client : Windows (PowerShell), adresse 192.168.56.1

Plan d'adressage :

- Réseau : 192.168.56.0/24
- Serveur DNS (ns1 et mail) : 192.168.56.105
- Client Windows (cl1) : 192.168.56.1
- Serveur web (www, alias web) : 192.168.56.50
- Zone directe : glsi.local
- Zone inverse : 56.168.192.in-addr.arpa
- Redirecteurs : 8.8.8.8 et 1.1.1.1

## 1. Vérification des adresses de la VM

Je regarde les adresses de la VM serveur. La carte enp0s9, en réseau privé hôte, a l'adresse 192.168.56.105. C'est l'adresse du serveur DNS. Le client Windows est sur le même réseau avec l'adresse 192.168.56.1.

```bash
ip -br a
```

![adresses de la VM](captures/verification_ip_vm.png)

## 2. Installation de BIND9

Je mets à jour la liste des paquets, puis j'installe bind9, bind9-utils et bind9-doc.

```bash
sudo apt update
sudo apt install bind9 bind9-utils bind9-doc -y
```

![mise à jour et début de l'installation](captures/installation_bind9.png)

![fin de l'installation](captures/fin_installation_bind9.png)

La version installée est 1:9.20.24-1ubuntu3.1.

## 3. Vérification du service

Je vérifie que le service named est actif et lancé au démarrage.

```bash
systemctl status named
```

![état du service named](captures/service_named.png)

Les messages « network unreachable » concernent des adresses IPv6 que la VM ne peut pas joindre. Ils ne gênent pas le fonctionnement.

Je regarde ensuite sur quels ports named écoute.

```bash
sudo ss -tlnp | grep :53
```

![ports d'écoute de named](captures/port_53_apres_installation.png)

Juste après l'installation, named écoute sur le port 53 de toutes les adresses de la VM (127.0.0.1, 192.168.10.1, 10.0.3.15 et 192.168.56.105). Je limite cela avec listen-on à l'étape suivante.

## 4. Options du serveur

Je sauvegarde d'abord les deux fichiers de configuration existants, puis je modifie named.conf.options.

```bash
cd /etc/bind
sudo cp named.conf.options named.conf.options.old
sudo cp named.conf.local named.conf.local.old
sudo nano named.conf.options
```

```
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.56.105; };
    allow-query { localhost; 192.168.56.0/24; };
    recursion yes;
    allow-recursion { localhost; 192.168.56.0/24; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    dnssec-validation auto;
};
```

![sauvegarde des fichiers](captures/sauvegarde_fichiers_config.png)

![fichier named.conf.options](captures/named_conf_options.png)

Le fichier contient :

- listen-on : le serveur écoute sur 127.0.0.1 et 192.168.56.105
- allow-query et allow-recursion : seuls la machine et le réseau 192.168.56.0/24 peuvent l'interroger et utiliser le cache
- forwarders : 8.8.8.8 et 1.1.1.1 pour les noms extérieurs

## 5. Déclaration des zones

Je déclare la zone directe glsi.local et la zone inverse 56.168.192.in-addr.arpa dans named.conf.local. Les deux sont de type master, c'est-à-dire que ce serveur est le serveur primaire.

```bash
sudo nano /etc/bind/named.conf.local
```

```
zone "glsi.local" {
    type master;
    file "/etc/bind/db.glsi";
};
zone "56.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192";
};
```

![fichier named.conf.local](captures/named_conf_local.png)

## 6. Zone directe

Le fichier modèle db.local n'existe pas sur cette version (voir les difficultés). Je crée donc db.glsi directement. Il contient l'enregistrement SOA, le serveur de noms ns1, les adresses de ns1, www, mail et cl1, l'alias web et l'enregistrement MX.

```bash
sudo nano /etc/bind/db.glsi
```

```
$TTL 604800
@   IN SOA ns1.glsi.local. abdoulaye.glsi.local. (
        1 ; Serial
        604800
        86400
        2419200
        604800 )
@    IN NS  ns1.glsi.local.
ns1  IN A   192.168.56.105
www  IN A   192.168.56.50
mail IN A   192.168.56.105
cl1  IN A   192.168.56.1
web  IN CNAME www
@    IN MX 10 mail.glsi.local.
```

![fichier de zone db.glsi](captures/db_glsi.png)

Je vérifie la zone avec named-checkzone. Elle est valide.

```bash
sudo named-checkzone glsi.local /etc/bind/db.glsi
```

![vérification de la zone directe](captures/checkzone_glsi.png)

## 7. Zone inverse

Je crée de la même façon db.192. Dans un enregistrement PTR, on écrit seulement le dernier octet de l'adresse : 105 pour ns1, 50 pour www et 1 pour cl1.

```bash
sudo nano /etc/bind/db.192
```

```
$TTL 604800
@   IN SOA ns1.glsi.local. abdoulaye.glsi.local. (
        1 ; Serial
        604800
        86400
        2419200
        604800 )
@    IN NS  ns1.glsi.local.
105  IN PTR ns1.glsi.local.
50   IN PTR www.glsi.local.
1    IN PTR cl1.glsi.local.
```

![fichier de zone inverse db.192](captures/db_192.png)

Je vérifie la zone inverse. Elle est valide.

```bash
sudo named-checkzone 56.168.192.in-addr.arpa /etc/bind/db.192
```

![vérification de la zone inverse](captures/checkzone_inverse.png)

## 8. Vérification de la configuration et redémarrage

named-checkconf ne signale aucune erreur. Je redémarre named et il est actif.

```bash
sudo named-checkconf
sudo systemctl restart named
systemctl status named
```

![redémarrage de named](captures/redemarrage_named.png)

## 9. Tests sur la VM

Je teste mon serveur avec dig, en l'interrogeant sur 127.0.0.1. Le drapeau aa dans les réponses prouve que mon serveur fait autorité pour la zone. L'avertissement sur .local, réservé au DNS multicast, est sans conséquence ici.

### 9.1 Enregistrement A

```bash
dig @127.0.0.1 www.glsi.local
```

www.glsi.local donne 192.168.56.50, avec le drapeau aa.

![dig www](captures/dig_www.png)

### 9.2 Alias CNAME

```bash
dig @127.0.0.1 web.glsi.local
```

web.glsi.local est un alias de www.glsi.local, qui donne 192.168.56.50.

![dig web](captures/dig_web_cname.png)

### 9.3 Serveur de messagerie MX

```bash
dig @127.0.0.1 glsi.local MX
```

Le serveur de messagerie est mail.glsi.local avec la priorité 10. Sa section additionnelle donne son adresse, 192.168.56.105.

![dig MX](captures/dig_mx.png)

### 9.4 Zone inverse PTR

```bash
dig @127.0.0.1 -x 192.168.56.105
```

L'adresse 192.168.56.105 donne ns1.glsi.local.

![dig PTR](captures/dig_ptr.png)

## 10. Test depuis le client Windows

Depuis PowerShell sur Windows, j'interroge le serveur 192.168.56.105.

```bash
nslookup www.glsi.local 192.168.56.105
nslookup 192.168.56.1 192.168.56.105
```

![résolution directe depuis Windows](captures/nslookup_www_windows.png)

![résolution inverse depuis Windows](captures/nslookup_ptr_windows.png)

Le serveur répond sur le réseau. Le nom www.glsi.local donne 192.168.56.50 et l'adresse 192.168.56.1 donne cl1.glsi.local.

## Difficultés rencontrées

- L'installation de bind9 échouait avec une erreur de dépendances : bind9 demandait bind9-libs en version 1:9.20.24-1ubuntu3, alors que le dépôt proposait la version ubuntu3.1. La liste des paquets n'était pas à jour. Un apt update a réglé le problème.
- Le paquet bind9utils n'existe pas sous ce nom sur Ubuntu 26.10 : il s'appelle bind9-utils. apt l'a remplacé automatiquement.
- Le fichier modèle db.local n'existe pas dans /etc/bind sur cette version, et la commande cp affichait « Aucun fichier ou répertoire de ce type ». J'ai créé db.glsi et db.192 directement avec nano, sans copier de modèle.
- La VM n'est pas en accès par pont. Je n'ai donc pas utilisé le réseau 192.168.1.0/24 de la box, mais le réseau privé hôte 192.168.56.0/24, où la VM et Windows se voient.
- L'adresse 192.168.56.105 de la VM est attribuée automatiquement. Je vérifie avec ip -br a qu'elle n'a pas changé avant de tester, car listen-on et les zones en dépendent.
- Les messages « network unreachable » en IPv6 et l'avertissement sur .local dans dig ne sont pas des erreurs : ils n'empêchent pas le serveur de répondre.

## Conclusion

Ce TP m'a permis de mettre en place un serveur DNS avec BIND9. Le serveur fait autorité pour la zone glsi.local et sa zone inverse, il répond à dig sur la VM avec le drapeau aa, et le client Windows obtient bien les résolutions directe et inverse. Les erreurs rencontrées m'ont appris à mettre à jour les paquets avant l'installation et à créer moi-même les fichiers de zone quand les modèles n'existent pas.
