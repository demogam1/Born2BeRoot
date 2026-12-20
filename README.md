# Born2BeRoot

Projet d'administration système Linux réalisé dans le cadre du cursus 42. L'objectif est de déployer, partitionner et durcir un serveur **Debian** minimaliste (sans interface graphique) sous **VirtualBox**, et de mettre en place un script de supervision système.

## Configuration système & sécurité

- **Système :** Debian sans environnement graphique sous VirtualBox.
- **Stockage :** Partitionnement chiffré avec **LVM** (volumes logiques dédiés pour `/`, `/home`, `/var`, `/srv`, `/tmp`, `/var/log` et `swap`).
- **Accès & Réseau :**
  - Serveur **SSH** sur le port `4242` avec connexion directe `root` désactivée.
  - Pare-feu **UFW** actif (autorisant uniquement le port `4242`).
- **Durcissement :**
  - Politique stricte de mots de passe (expiration, longueur, complexité).
  - Configuration stricte de `sudo` (tentatives limitées, journalisation dédiée dans `/var/log/sudo/sudo.log`).
  - **AppArmor** activé au démarrage.

## Script de supervision (`monitoring.sh`)

Le script `monitoring.sh` collecte et affiche l'état du système :
- Architecture et noyau (`uname -a`)
- Nombre de CPU physiques (`nproc`) et virtuels (`/proc/cpuinfo`)
- Utilisation mémoire (`free -m`) et espace disque (`df -h`)
- Charge CPU (`mpstat`)
- Date et heure du dernier démarrage (`who -b`)
- État LVM (`lsblk`)
- Nombre de connexions TCP, utilisateurs connectés (`w`), IP/MAC (`ifconfig`)
- Nombre de commandes exécutées via `sudo` (`/var/log/sudo/sudo.log`)

## Stack technique

- **OS :** Debian
- **Virtualisation :** VirtualBox
- **Outils & Sécurité :** LVM, UFW, OpenSSH, AppArmor, Sudo, Cron, Bash (`sysstat`/`mpstat`, `net-tools`)

## Utilisation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/demogam1/Born2BeRoot.git
   cd Born2BeRoot
   ```

2. Exécuter le script manuellement :
   ```bash
   chmod +x monitoring.sh
   sudo ./monitoring.sh
   ```

3. Exemple de planification via `crontab` (toutes les 10 minutes, diffusion sur les terminaux avec `wall`) :
   ```cron
   */10 * * * * /usr/local/bin/monitoring.sh | wall
   ```
