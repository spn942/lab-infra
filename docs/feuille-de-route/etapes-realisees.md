# Étapes réalisées dans le lab

## 1. Préparer l’adressage

- [x] Découpage de `10.0.0.0/22` en quatre sous-réseaux `/24` de même taille.
- [x] Attribution d’un réseau à chaque usage : postes (`10.0.0.0/24`), serveurs (`10.0.1.0/24`), administration (`10.0.2.0/24`) et DMZ (`10.0.3.0/24`).
- [x] Choix de la première adresse utilisable de chaque sous-réseau comme passerelle pfSense.
- [x] Attribution de `10.0.1.10` à `DC01` et mise de côté de `10.0.1.2` à `10.0.1.9` dans le plan des serveurs. [Plan d’adressage](../reseau/01-plan-adressage.md) · [Calcul du découpage](../reseau/02-raisonnement-plan-adressage.md#réseau)

## 2. Configurer VMware et pfSense

- [x] Création des réseaux virtuels internes `VMnet2` à `VMnet5` pour les postes, les serveurs, l’administration et la DMZ.
- [x] Configuration des réseaux internes en *host-only*, avec le DHCP VMware et l’adaptateur virtuel de l’hôte désactivés.
- [x] Raccordement du WAN de la VM pfSense à `VMnet8` (NAT VMware) et de ses quatre autres cartes aux réseaux internes.
- [x] Installation de pfSense Community Edition et attribution des IP de passerelle aux interfaces `LAN`, `OPT1`, `OPT2` et `OPT3`. [Réseau VMware](../reseau/03-configuration-vmware.md) · [Interfaces pfSense](../reseau/04-configuration-pfsense.md#interfaces-et-adresses-dans-pfsense)

## 3. Installer DC01 et créer le domaine

- [x] Création de la VM serveur avec 2 vCPU, 4 Go de RAM et 60 Go de stockage, puis raccordement au réseau serveurs `VMnet3`.
- [x] Installation de Windows Server 2022 Standard Evaluation avec interface graphique.
- [x] Renommage en `DC01` et configuration de son IPv4 statique `10.0.1.10/24`, de sa passerelle `10.0.1.1` et de son DNS `10.0.1.10`. [Installation et configuration de DC01](../windows/01-installation-dc01.md)
- [x] Installation du rôle AD DS, création de la forêt et du domaine `lab.dom`, puis promotion de `DC01` en contrôleur de domaine.
- [x] Sélection des niveaux fonctionnels Windows Server 2016, conservation du rôle DNS et du catalogue global, et définition du mot de passe DSRM.
- [x] Vérification du nom NetBIOS et des prérequis, conservation des chemins par défaut pour la base AD et SYSVOL, puis redémarrage du serveur. [Installation et configuration d’Active Directory](../windows/02-installation-active-directory.md)

## 4. Connecter PC01 et joindre le domaine

- [x] Création de la VM Windows 11 Pro sur le réseau des postes. Configuration initiale de son IPv4, de la passerelle `10.0.0.1` et de `DC01` comme serveur DNS.
- [x] Test de la communication entre `PC01`, sa passerelle et `DC01`.
- [x] Diagnostic des pings sortants de `DC01` : vérification du pare-feu Windows, déplacement temporaire du client sur le réseau des serveurs et reproduction du blocage.
- [x] Ajout des règles d’autorisation sur `OPT1` et `OPT2`. La configuration documentée sur `OPT1` bloque aussi le trafic IPv4 vers le sous-réseau DMZ (`OPT3`). Après correction, `DC01` arrive à joindre sa passerelle et le client. [Règles pfSense](../reseau/04-configuration-pfsense.md#règles-de-pare-feu) · [Diagnostic du ping](../problemes-rencontres/ping-dc.md)
- [x] Vérification DNS avec `nslookup`, jonction de `PC01` à `lab.dom` et vérification de la présence du compte ordinateur dans Active Directory.
- [x] Création du compte `test.user` et ouverture de sa session sur `PC01`. Vérification de l’identité avec `whoami` et du serveur de connexion avec `echo %LOGONSERVER%`. [Jonction et tests du poste client](../windows/03-joindre-le-domaine.md)

## 5. Mettre les postes en DHCP

- [x] Installation du rôle Serveur DHCP sur `DC01` depuis le Gestionnaire de serveur.
- [x] Création de l’étendue IPv4 `10.0.0.10` à `10.0.0.254`, avec un masque `/24` et une liste d’exclusions vide.
- [x] Configuration des options DHCP : passerelle `10.0.0.1`, domaine `lab.dom` et serveur DNS `10.0.1.10`.
- [x] Activation du relais DHCP sur pfSense pour transmettre les requêtes de l’interface `LAN` à `DC01` sur le réseau serveurs.
- [x] Passage de `PC01` en adressage automatique. Vérification du bail `10.0.0.10` dans la console DHCP de `DC01`. [Rôle, options, relais et bail DHCP](../windows/04-installation-configuration-dhcp.md)

## 6. Organiser les OU et les groupes

- [x] Création en PowerShell d’une OU `exemple` et d’un groupe de sécurité local de domaine `test_agdlp` pour le premier essai.
- [x] Organisation de l’OU `LAB` par service (`FINANCE`, `IT`, `MARKETING`, `RH)), avec des OU distinctes pour les utilisateurs et les ordinateurs.
- [x] Création dans l’OU `GROUPS` des groupes globaux `GG_…` et des groupes locaux de domaine `DL_…_RW` associés aux services.
- [x] Mise en pratique d’AGDLP avec l’imbrication de `GG_RH` dans `DL_RH_RW`, puis vérification dans l’onglet **Member Of**. [Création et organisation des objets AD](../windows/05-creation-groupes-et-ous.md)

## 7. Configurer, vérifier et dépanner les GPO

- [x] Réglage de la longueur minimale à 12 caractères et activation de la complexité dans **Default Domain Controllers Policy**. La capture montre les valeurs saisies dans cette GPO. [Réglages de mot de passe](../windows/06-configuration-gpo.md#longueur-et-complexité-des-mots-de-passe)
- [x] Activation de l’interdiction d’accès au Panneau de configuration et aux Paramètres dans `MKT_interdiction_CPL`, puis liaison à l’OU `MKT_users`.
- [x] Test de `control` depuis le compte Marketing sur `PC01` et vérification de la GPO utilisateur appliquée avec `gpresult`. [GPO utilisateur](../windows/06-configuration-gpo.md#accès-au-panneau-de-configuration)
- [x] Configuration d’un verrouillage après 120 secondes d’inactivité dans `verrouillage_express`. Déplacement de `PC01` dans `MKT_computers` et liaison de la GPO à cette OU.
- [x] Diagnostic de la GPO ordinateur absente de `gpresult` : contrôle de la valeur dans SYSVOL et lecture des versions ordinateur, initialement à `0 / 0`.
- [x] Nouvel enregistrement du délai dans l’éditeur (121, puis 120 secondes). Vérification des versions AD et SYSVOL à `2 / 2` et de l’apparition de la GPO dans `gpresult /scope computer /r` après actualisation. [GPO ordinateur](../windows/06-configuration-gpo.md#verrouillage-après-inactivité) · [Diagnostic et correction](../problemes-rencontres/gpo-verrouillage-express.md)

## 8. Administrer Active Directory depuis PC01

- [x] Installation des outils **RSAT AD DS et AD LDS** dans les fonctionnalités facultatives de `PC01`, depuis la session d’administration du domaine.
- [x] Ouverture de la console **Utilisateurs et ordinateurs Active Directory** depuis le client et vérification de l’accès à l’arborescence de `lab.dom`.
- [x] Vérification du compte utilisé et de la machine avec `whoami` et `hostname`. [Installation et test de RSAT](../windows/07-installation-rsat-pc01.md)

## 9. Préparer le disque de données

- [x] Ajout d’un disque virtuel à la VM `DC01` depuis VMware.
- [x] Sélection du disque dans DiskPart, conversion en GPT et création d’une partition principale.
- [x] Formatage rapide en NTFS et attribution de la lettre de volume `Z:`. [Montage et initialisation du disque](../windows/10-montage-initialisation-disque.md)

## 10. Partager les dossiers et tester les droits d’accès

- [x] Création de `Z:\PARTAGE` comme dossier à partager, puis des quatre sous-dossiers `FINANCE`, `IT`, `MARKETING` et `RH`.
- [x] Mise en place du partage SMB `\\DC01\PARTAGE` et attribution de **Lecture** et **Modification** au groupe **Utilisateurs authentifiés** au niveau du partage.
- [x] Réglage de l’autorisation NTFS des utilisateurs authentifiés sur la racine uniquement, pour leur permettre de voir la liste des dossiers.
- [x] Attribution de permissions NTFS par service aux groupes locaux de domaine. La capture de `FINANCE` montre **Lecture et exécution** pour `DL_FIN_RW`. [Création du partage et permissions SMB/NTFS](../windows/11-configuration-serveur-de-fichiers.md#gestion-des-permissions-smb-et-ntfs)
- [x] Ouverture du partage depuis `PC01`. Vérification de l’appartenance du compte de test à `GG_MKT` et des droits effectifs : le compte Marketing voit les quatre dossiers, peut ouvrir `MARKETING` et reçoit un refus sur les trois autres.
- [x] Mappage manuel du partage comme lecteur réseau et ajout du même partage comme emplacement réseau dans l’Explorateur. [Tests depuis PC01 et mappage](../windows/11-configuration-serveur-de-fichiers.md#accès-au-partage-depuis-pc01)

## 11. Pratiquer l’administration AD en PowerShell

### Exercices avec les notes

1. [x] Création de l’OU `LOGISTIQUE` sous `LAB`, de ses deux OU enfants et vérification de leurs DN. Correction du nom de `LOG_comptuers` en `LOG_computers`.
2. [x] Création d’un groupe global `GG_LOG` et d’un groupe local de domaine, imbrication selon AGDLP, puis mise à jour du nom et du `sAMAccountName` du groupe local de domaine en `DL_LOG_RW`.
3. [x] Création et activation du compte `charlie.clark` dans `LOG_users`, saisie masquée de son mot de passe, ajout à `GG_LOG` et vérification de son appartenance.
4. [x] Recherche dans l’arborescence `LOGISTIQUE` et filtrage des objets dont le nom commence par `DL_`. [Exercices avec les notes](../windows/exercices/exercices-powershell-ad.md)

### Exercices sans les notes

5. [x] Création de l’OU `ACHATS` et de ses deux OU enfants. Vérification des enfants directs avec `OneLevel`, après rappel sur `-SearchBase`, puis affichage des utilisateurs et des groupes par nom.
6. [x] Vérification des groupes d’`alice.anderson`, ajout à `GG_FIN`, puis contrôle des appartenances et des membres de `GG_FIN`.
7. [x] Désactivation de `charlie.clark` avec `Set-ADUser`, réinitialisation de son mot de passe avec `Set-ADAccountPassword`, puis réactivation avec `Set-ADUser`.
8. [x] Recherche dans toute l’arborescence `LAB` avec `Subtree`, affichage des objets directement dans `Users` avec leur classe et filtrage des groupes par suffixe en affichant `Name` et `SamAccountName`. [Exercices sans les notes](../windows/exercices/exercices-powershell-ad-sans-notes.md)

- [x] Révision le lendemain : recherche et filtrage, imbrication des groupes Achats et administration du compte Alice Anderson. [Révision du 22 décembre 2026](../windows/exercices/exercices-powershell-ad-revision-22-12-2026.md)

[Commandes PowerShell utilisées dans le lab](../windows/08-commandes-powershell.md) · [Suivi de la formation AZ-802](suivi-formation-az-802.md)

## 12. Mapper automatiquement un lecteur réseau par GPO

- [x] Liaison de la GPO à l’OU RH_users, mappage de PARTAGE sur P: et validation dans la session de Frank Foster. [Mappage automatique par GPO](../windows/06-2-mappage-lecteur-reseau-gpo.md)
