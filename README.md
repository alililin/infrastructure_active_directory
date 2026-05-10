
# Mise en place d’une infrastructure Active Directory

## Présentation du projet
Ce projet a été réalisé dans le cadre d’une initiation à l’administration système et réseau sous Windows Server.

L’objectif principal était de mettre en place une infrastructure Active Directory complète permettant de gérer les utilisateurs, les groupes, les ressources et les politiques de sécurité dans un environnement simulé d’entreprise.

Le projet a également permis de comprendre les mécanismes de gestion centralisée des accès et l’organisation des systèmes d’information dans un réseau professionnel.



# Objectifs du projet

## Objectifs principaux
- Installer et configurer Active Directory
- Gérer les utilisateurs et groupes
- Mettre en place des politiques de sécurité
- Configurer les services DNS et DHCP
- Comprendre l’administration centralisée
- Simuler une infrastructure d’entreprise

## Objectifs techniques
- Déployer Windows Server
- Créer un domaine Active Directory
- Configurer les stratégies de groupe (GPO)
- Mettre en place des services réseau
- Administrer les accès utilisateurs



# Environnement de travail

## Virtualisation
Le projet a été réalisé dans un environnement virtualisé.

## Machines utilisées
- Windows Server
- machine cliente Windows
- réseau local simulé

## Outils utilisés
- Active Directory Users and Computers
- Group Policy Management
- DNS Manager
- DHCP Manager
- VirtualBox



# Architecture du projet

## Infrastructure simulée
- un contrôleur de domaine
- un poste client
- un réseau local
- un serveur DNS
- un serveur DHCP

## Objectif de l’architecture
L’infrastructure permettait de reproduire un environnement d’entreprise afin de centraliser la gestion des utilisateurs et des accès.



# Installation de Windows Server

## Étapes réalisées
- installation du système Windows Server
- configuration réseau
- attribution d’adresse IP
- configuration du nom de machine

## Préparation du serveur
- mise à jour système
- activation des rôles serveur
- configuration réseau



# Mise en place d’Active Directory

## Installation du rôle AD DS
Le rôle Active Directory Domain Services a été installé afin de transformer le serveur en contrôleur de domaine.

## Création du domaine
Un domaine local a été configuré afin de centraliser l’authentification des utilisateurs.

Exemple :
- entreprise.local



# Gestion des utilisateurs

## Création des comptes utilisateurs
Des comptes utilisateurs ont été créés afin de simuler les employés d’une entreprise.

## Informations configurées
- nom utilisateur
- login
- mot de passe
- groupe d’appartenance

## Objectif
Permettre une gestion centralisée des accès.



# Gestion des groupes

## Création des groupes
Des groupes ont été créés afin d’organiser les utilisateurs selon leurs rôles.

Exemples :
- administration
- RH
- informatique

## Utilité
- simplifier la gestion des droits
- sécuriser les accès
- appliquer des permissions



# Mise en place des GPO

## Présentation
Les GPO (Group Policy Objects) permettent d’appliquer des politiques de sécurité aux utilisateurs et ordinateurs.

## Politiques mises en place
- complexité des mots de passe
- verrouillage de session
- restrictions d’accès
- paramètres de sécurité

## Objectif
Renforcer la sécurité du système d’information.



# Configuration DNS

## Rôle du DNS
Le serveur DNS permet la résolution des noms dans le réseau.

## Configuration réalisée
- création de zones DNS
- ajout d’enregistrements
- intégration au domaine

## Objectif
Permettre aux machines de communiquer via des noms plutôt que des adresses IP.



# Configuration DHCP

## Rôle du DHCP
Le serveur DHCP permet d’attribuer automatiquement les adresses IP aux machines du réseau.

## Configuration réalisée
- création d’une plage d’adresses IP
- configuration de la passerelle
- configuration DNS

## Objectif
Automatiser la configuration réseau des postes clients.



# Intégration des postes clients

## Configuration
Les postes clients ont été intégrés au domaine Active Directory.

## Fonctionnement
Les utilisateurs pouvaient :
- se connecter au domaine
- accéder aux ressources
- appliquer les politiques de sécurité



# Sécurité et administration

## Gestion centralisée
L’infrastructure permettait :
- la centralisation des utilisateurs
- le contrôle des accès
- l’application des politiques sécurité

## Avantages
- meilleure organisation
- sécurité renforcée
- administration simplifiée



# Compétences développées

## Administration système
- Windows Server
- Active Directory
- gestion utilisateurs

## Réseaux
- DNS
- DHCP
- architecture réseau

## Sécurité
- gestion des accès
- GPO
- politiques sécurité



# Difficultés rencontrées
- configuration du domaine
- gestion des permissions
- configuration réseau
- résolution DNS



# Perspectives d’amélioration
- ajout d’un serveur de fichiers
- mise en place de sauvegardes
- intégration Linux
- supervision du domaine



# Conclusion
Ce projet m’a permis de comprendre le fonctionnement d’une infrastructure Active Directory et les mécanismes de gestion centralisée des utilisateurs et des accès dans un environnement d’entreprise.
