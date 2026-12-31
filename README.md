# Lab Infra Hybride AD/Entra ID

Ce laboratoire a pour objectif de revoir Windows Server en ajoutant les notions de la certification AZ-802 (dont Microsoft Azure). Il servira également de support pour pratiquer les notions des différents parcours d'apprentissage.

Du réseau sera également intégré pour revoir ce que j'ai fait en formation et acquérir de nouvelles compétences.

Je souhaite aussi approfondir certaines notions de Windows Server, notamment IIS et Microsoft Configuration Manager (SCCM). Dans un second lab, je prévois de découvrir le DevOps et d’expérimenter des workflows liés au ticketing et à la gestion des identités, par exemple pour automatiser la création des comptes à l’arrivée de nouveaux utilisateurs. [Approfondissements](docs/feuille-de-route/approfondissements.md)


## Technologies utilisées

- VMware Workstation
- pfSense
- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Windows 11
- Linux	

**Prévues :** GNS3, Microsoft Azure.


## Documentation — étapes réalisées

- [TOUTES les étapes réalisées dans le lab](docs/feuille-de-route/etapes-realisees.md)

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
   - [GPO — partie 2 : mappage automatique d’un lecteur réseau](docs/windows/06-2-mappage-lecteur-reseau-gpo.md)
   - [GPO — partie 3 : redirection du dossier Documents](docs/windows/06-3-redirection-dossier-gpo.md)
   - [GPO — partie 4 : déploiement d’OpenOffice](docs/windows/06-4-deploiement-application-gpo-openoffice.md)
   - [GPO — partie 5 : déploiement de Mozilla Firefox](docs/windows/06-5-deploiement-application-gpo-firefox.md)
7. [Installation des outils RSAT sur PC01](docs/windows/07-installation-rsat-pc01.md)
8. [Commandes PowerShell](docs/windows/08-commandes-powershell.md)
   - [Exercices PowerShell Active Directory — avec les notes](docs/windows/exercices/exercices-powershell-ad.md)
   - [Exercices PowerShell Active Directory — sans les notes](docs/windows/exercices/exercices-powershell-ad-sans-notes.md)
   - [Révision PowerShell Active Directory — 22 décembre 2026](docs/windows/exercices/exercices-powershell-ad-revision-22-12-2026.md)
   - Contrôle PowerShell du 30 décembre 2026 — [Recherche AD](docs/windows/exercices/controle-30-12-2026/exercice-01-recherche-ad.md) · [Administration des utilisateurs](docs/windows/exercices/controle-30-12-2026/exercice-02-administration-utilisateurs.md) · [Gestion des groupes](docs/windows/exercices/controle-30-12-2026/exercice-03-gestion-groupes.md)
9. [Prise de notes Active Directory](docs/windows/09-prise-de-notes-active-directory.md)
10. [Montage et initialisation du disque de données](docs/windows/10-montage-initialisation-disque.md)
11. [Configuration du serveur de fichiers](docs/windows/11-configuration-serveur-de-fichiers.md)

### Problèmes rencontrés

- [Diagnostic et résolution du problème de ping depuis DC01](docs/problemes-rencontres/ping-dc.md)
- [GPO de verrouillage absente de gpresult](docs/problemes-rencontres/gpo-verrouillage-express.md)
- [Dépannage de la GPO de redirection de dossier](docs/problemes-rencontres/gpo-redirection-dossier.md)


## Progression (pratique) de la formation. Les notes sont prises sur un autre support.

1. [AZ-802 Windows Server](docs/feuille-de-route/suivi-formation-az-802.md)
2. [AZ-802 Microsoft Azure](docs/feuille-de-route/suivi-formation-az-802.md#voir-microsoft-azure)
