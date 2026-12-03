# TP03 - Configuration et Utilisation de VNC et NoVNC
## Informations générales

- Matière : Services Réseaux Avancés
- Niveau : L3 GLSI A
- Année universitaire : 2026-2027

## Membres du groupe

- Étudiant 1 :Abdoulaye SARR
- Étudiant 2 :

### Objectif: Configurer un serveur VNC sur une machine Linux pour permettre une prise de
contrôle distante sécurisée et efficace.

## I_ VNC

## Partie 1 : Installation et Configuration du Serveur VNC
Mon système est déjà à jour et j'avais déjà installer VNC et l'environnement graphique
###  Mise à jour de la machine et Installation du Serveur VNC 
#### 1_ Mise à jour
![update](captures/mise_a_jour.png)

#### 2_ installation du serveur VNC
![downloading VNC](captures/installation_de_vnc.png)

#### 3_Installer l'environnement graphique XFCE
![downloading xfce4](captures/installation_de_xfce4.png)

#### 4_Initialiser le serveur VNC
![initialisation du serveur VNC](captures/initialiser_vncserver.png)

#### 5_Arrêter temporairement le serveur
![arret du serveur](captures/arret_vnc.png)

#### 6_Configurer le fichier xstartup
Ce fichier indique à VNC quel environnement graphique démarrer lors d'une connexion.
on remplace l'ancienne contenu par
on rend le fichier exécutable
![configuration](captures/config_fich_xstartup2.png)
![configuration](captures/config_fich_xstartup.png)
![](captures/rendre_executable.png)

#### 7_Redémarrer le serveur VNC
![](captures/redemarrer_vnc.png)

## Partie 2 : Connexion depuis Windows avec RealVNC Viewer
#### 1_Récupérer l'adresse IP d'Ubuntu
![](captures/ipU.png)

#### 2_Vérifier la communication entre Windows et Ubuntu
![](captures/teste_connect.png)

#### 3_Installation RealVNC Viewer
![](captures/installation_realvnc.png)

#### 4_Configurer la connexion
![](captures/connect.png)

## Partie 3 : Sécuriser VNC avec un tunnel SSH

### 1_Activation de SSH
![][captures/active_ssh.png)
###2_Créer le tunnel depuis Windows
![](captures/connect_ssh.png)

### 3_Se connecter avec RealVNC via SSH
![](captures/vnc_ssh.png)

Malheureusement cette fois ça n'a pas marché

![](captures/error_vnc_ssh.png)



## II_ Mise en Place d’un Accès noVNC pour le Contrôle à Distance via un Navigateur Web

## Partie 4 : Installation et configuration de noVNC

### 1_Installation de Git
![install_git]()

### 2_Téléchargement de noVNC
![clonage_novnc](captures_novnc/install_git.png)

### 3_Accéder au répertoire noVNC
![acces_repertoire_novnc](captures_novnc/acces_repertoire_novnc.png)

### 4_Installer Websockify
![install_websockify](captures_novnc/install_websockify.png)

### 5_Configuration du serveur VNC pour noVNC

#### 5.1 Démarrer une session VNC
![demarrage_session](captures_novnc/demarrage_session.png)

#### 5.2 Configurer xstartup
![config_xstartup](captures_novnc/config_xstartup.png)

### 6_Lancer noVNC et configurer le service Web

#### 6.1 Lancer noVNC
![lancement_novnc serveur](captures_novnc/lancement_novnc_serveur.png)

#### 6.2 Accéder à noVNC depuis Windows
![connectU_novnc](captures_novnc/connectU_novnc.png)
![connect_succ](captures_novnc/connect_succ.png)

### 7_Sécuriser noVNC avec un tunnel SSH

####7.1 Vérifier que noVNC fonctionne

![](captures_novnc/Capture_d_écran_2026-12-03_214851.png)

####7.2 Créer le tunnel SSH depuis Windows et Accéder à noVNC via le tunnel

![](captures_novnc/Capture_d_écran_2026-12-03_214728.png)

#### 7.3 Accéder à noVNC via le tunnel

![](captures_novnc/Capture_d_écran_2026-12-03_214534.png)

![](captures_novnc/Capture_d_écran_2026-12-03_214543.png)

![](captures_novnc/Capture_d_écran_2026-12-03_214600.png)
