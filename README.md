# Déploiement d'AWS Client VPN avec PKI EasyRSA pour l'accès sécurisé aux ressources privées AWS

## Présentation

<img width="1536" height="1024" alt="architecture-aws-client-vpn" src="https://github.com/user-attachments/assets/85c1182d-d0cf-4f0d-b7fc-5a38e470a062" />

Ce projet présente le déploiement d'une solution d'accès distant sécurisée basée sur AWS Client VPN et une infrastructure PKI EasyRSA.

L'objectif est de permettre à des utilisateurs distants d'accéder à des ressources hébergées dans un sous-réseau privé AWS tout en garantissant un niveau élevé de sécurité grâce à l'authentification par certificats.

Le projet couvre l'ensemble du cycle de déploiement :

- création de l'autorité de certification ;
- génération des certificats ;
- intégration avec AWS Certificate Manager ;
- création d'un endpoint AWS Client VPN ;
- association au réseau AWS ;
- configuration du routage ;
- connexion des utilisateurs ;
- validation par accès RDP à un serveur Windows.

---

## Objectifs

- Déployer une infrastructure VPN sécurisée dans AWS
- Mettre en œuvre une PKI basée sur EasyRSA
- Utiliser AWS Certificate Manager
- Isoler les ressources dans un subnet privé
- Permettre un accès distant sécurisé via AWS Client VPN
- Valider la connectivité par accès RDP

---

## Architecture

Le projet repose sur :

- AWS VPC
- Public Subnet
- Private Subnet
- AWS Client VPN Endpoint
- AWS Certificate Manager
- EC2 Debian Linux
- EC2 Windows Server

---

## Technologies utilisées

- AWS VPC
- AWS Client VPN
- AWS Certificate Manager
- Amazon EC2
- EasyRSA
- OpenVPN
- Windows Server
- Debian Linux
- RDP
- TLS
- PKI

---

## Compétences mises en œuvre

- Administration Réseau
- Architecture Cloud AWS
- Sécurisation des accès
- Gestion PKI
- Routage et sous-réseaux
- Administration Linux
- Administration Windows
- VPN SSL/TLS

---

## Déploiement

Voir le dossier `docs/` pour les étapes complètes du projet.

---

## Validation

- Attribution d'une adresse IP VPN
- Connexion VPN réussie
- Accès RDP au serveur Windows
- Isolation des ressources privées

---

## Résultats obtenus

- Infrastructure VPN opérationnelle
- Accès distant sécurisé
- Authentification par certificats
- Validation de connectivité réseau

---

## Public concerné

- Administrateurs Réseau
- Administrateurs Systèmes
- Ingénieurs Cloud
- Cloud Operations Engineers
- Architectes Cloud
- DevOps Engineers
- Ingénieurs Cybersécurité
- Étudiants en Réseaux et Cloud Computing

---

## Auteur

Projet orienté administration réseau, sécurité et Cloud AWS.
