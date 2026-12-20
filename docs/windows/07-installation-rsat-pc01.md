# Installation des outils RSAT sur PC01

## Installation

On installe les outils RSAT sur [`PC01`, joint au domaine](03-joindre-le-domaine.md), depuis la session `LAB\administrator`. Dans les **Fonctionnalités facultatives** de Windows, on recherche `RSAT` et on sélectionne les outils **Active Directory Domain Services (AD DS)** et **Active Directory Lightweight Directory Services (AD LDS)**.

![Sélection des outils RSAT pour AD DS et AD LDS sur PC01](images/rsat-selection-ad-ds-pc01.png)

On lance l’installation de la fonctionnalité sélectionnée.

![Installation des outils RSAT pour Active Directory en cours sur PC01](images/rsat-installation-en-cours-pc01.png)

## Accès à la console Active Directory

Nous avons désormais accès au composant logiciel enfichable (*snap-in*) **Utilisateurs et ordinateurs Active Directory** (*Active Directory Users and Computers*) sur `PC01`, depuis la session `LAB\administrator`. La console affiche le domaine `lab.dom` et [l’arborescence des OU du lab](05-creation-groupes-et-ous.md#organisation-du-lab). Dans l’invite de commandes, `whoami` confirme le compte utilisé et `hostname` confirme que nous sommes sur `PC01`.

![Console Utilisateurs et ordinateurs Active Directory ouverte sur PC01 avec la session LAB administrator](images/rsat-console-aduc-pc01.png)
