# Born2BeRoot

Projet d'administration système Linux réalisé dans le cadre du cursus 42. L'objectif est de déployer, configurer et sécuriser un serveur minimaliste sans interface graphique.

## Ce qui a été mis en place

- **Système** : Installation de Debian sans interface graphique sous VirtualBox.
- **Stockage** : Partitionnement chiffré avec **LVM** (volumes logiques séparés pour `/`, `/home`, `/var`, `/srv`, `/tmp`, `/var/log` et `swap`).
- **Sécurité & Accès** :
  - Configuration **SSH** sur un port personnalisé (4242) et désactivation de la connexion directe en `root`.
  - Pare-feu **UFW** actif (seul le port SSH est ouvert).
  - Politique stricte de mots de passe (expiration, longueur, complexité) et configuration de `sudo` (journalisation des commandes, nombre d'essais limité).
  - **AppArmor** actif au démarrage.
- **Supervision** : Script bash (`monitoring.sh`) exécuté toutes les 10 minutes via `cron` pour diffuser les métriques système sur tous les terminaux actifs (CPU, RAM, disque, réseau, connexions SSH, etc.).

## Stack technique

- OS : Debian (stable)
- Virtualisation : VirtualBox
- Outils : LVM, UFW, SSH, AppArmor, Cron, Bash

## Utilisation

Le projet repose principalement sur la configuration de la machine virtuelle. Le script de supervision se trouve dans ce dépôt :

```bash
# Exécuter le script de monitoring manuellement
sudo ./monitoring.sh
