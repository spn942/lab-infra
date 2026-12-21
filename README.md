# Lab Infra Hybride AD/Entra ID

Ce laboratoire a pour objectif de revoir Windows Server en ajoutant les notions de la certification AZ-802.

Du réseau sera également intégré pour revoir ce que j'ai fait en formation et acquérir de nouvelles compétences.

Dans un second temps, toujours en suivant les modules de préparation à cette certification, l'objectif sera de découvrir Azure, voire de l'administrer (AZ-104).

Enfin, bien plus tard, je souhaiterais découvrir et comprendre le DevOps, ou essayer de mettre en place certains workflows en lien avec les outils de ticketing / logiciels de gestion des identités, notamment pour la gestion des onboardings ou des tâches pouvant être automatisées.


## Technologies utilisées

- VMware Workstation
- pfSense
- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Windows 11
- Linux	

**Prévues :** GNS3, Microsoft Azure.

## Documentation

- [Feuille de route](docs/feuille-de-route/route.md)

### Réseau

1. [Plan d'adressage](docs/reseau/01-plan-adressage.md)
2. [Raisonnement du plan d'adressage](docs/reseau/02-raisonnement-plan-adressage.md)
3. [Configuration réseau VMware](docs/reseau/03-configuration-vmware.md)
4. [Installation et configuration de pfSense](docs/reseau/04-configuration-pfsense.md)

### Windows Server et Active Directory

1. [Installation et configuration de DC01](docs/windows/01-installation-dc01.md)
2. [Installation d'AD DS et promotion en contrôleur de domaine](docs/windows/02-installation-active-directory.md)
3. [Jonction d'un client au domaine](docs/windows/03-joindre-le-domaine.md)
4. [Installation et configuration du DHCP](docs/windows/04-installation-configuration-dhcp.md)
5. [Création des OU et des groupes Active Directory](docs/windows/05-creation-groupes-et-ous.md)
6. [Premiers réglages de stratégie de groupe (GPO)](docs/windows/06-configuration-gpo.md)
7. [Installation des outils RSAT sur PC01](docs/windows/07-installation-rsat-pc01.md)
8. [Commandes PowerShell](docs/windows/08-commandes-powershell.md)
   - [Exercices PowerShell Active Directory — avec les notes](docs/windows/exercices/exercices-powershell-ad.md)
   - [Exercices PowerShell Active Directory — sans les notes](docs/windows/exercices/exercices-powershell-ad-sans-notes.md)
9. [Prise de notes Active Directory](docs/windows/09-prise-de-notes-active-directory.md)
10. [Montage et initialisation du disque de données](docs/windows/10-montage-initialisation-disque.md)
11. [Configuration du serveur de fichiers](docs/windows/11-configuration-serveur-de-fichiers.md)

### Problèmes rencontrés

- [Diagnostic et résolution du problème de ping depuis DC01](docs/problemes-rencontres/ping-dc.md)
- [GPO de verrouillage absente de gpresult](docs/problemes-rencontres/gpo-verrouillage-express.md)

### Révisions

- [AZ-802 : déployer et gérer AD DS](docs/revisions/az-802/01-deploiement-et-gestion-ad-ds.md)
