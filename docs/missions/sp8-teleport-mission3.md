# SP8 — Mission 3 : enrôler des ressources dans Teleport

![Logo Ecocert](../assets/ecocertlogo.png){ width="150" }

> :mortar_board: **Formation** : BTS SIO 2ème année - Option SISR  
> :school: **Établissement** : Lycée Paul-Louis Courier, Tours  
> :calendar: **Date** : Décembre 2026

---
## 1. Objectif et environnement

Nous passons par le bastion existant pour accéder à un serveur Debian en SSH et à un serveur Windows en RDP, avec les comptes et les rôles définis en mission 2. Nous conservons l’accès console et les accès d’administration existants pendant les essais.

| Hôte              | Adresse           | Fonction                                                                        |
| ----------------- | ----------------- | ------------------------------------------------------------------------------- |
| `SRVTELEPORT`     | `172.16.53.50`    | Bastion et Windows Desktop Service ; Proxy `teleport.local.ecocert3.fr:443`     |
| `SRVANSIBLE`      | `172.16.53.10/24` | Cible SSH `ecocert_access=linux` ; compte local `etudiant`                      |
| `SRVWIN-TELEPORT` | `172.16.53.160`   | Cible RDP hors domaine `ecocert_access=windows` ; compte local `Administrateur` |

Le flux de l’agent SSH va de `SRVANSIBLE` au Proxy sur TCP 443. Pour le RDP, le Proxy joint le Windows Desktop Service sur la boucle locale du bastion (`127.0.0.1:3028`), puis le service joint Windows sur TCP 3389. Ne pas exposer TCP 3028 ni le port Auth TCP 3025 sur le réseau.[^réseau]

## 2. Enrôler `SRVANSIBLE` en SSH

### 2.1 Vérifier le DNS et la confiance TLS

Depuis `SRVANSIBLE`, vérifier que le nom du Proxy résout vers `172.16.53.50` :

```bash
getent ahostsv4 teleport.local.ecocert3.fr
```

Le certificat HTTPS du Proxy est auto-signé. Son SAN contient déjà `teleport.local.ecocert3.fr`, malgré le `CN=localhost`. Le premier démarrage de l’agent a échoué sur un fichier de jeton absent ; après dépôt du jeton, l’erreur suivante était `x509: certificate signed by unknown authority`. Conserver le certificat existant et établir la confiance sur Debian plutôt que démarrer avec `--insecure`.[^cert]

Sur `SRVTELEPORT`, exporter le certificat public depuis la console de confiance, relever son empreinte et le copier vers Debian :

```bash
openssl s_client -connect 127.0.0.1:443 \
  -servername teleport.local.ecocert3.fr </dev/null 2>/dev/null |
  openssl x509 -out ~/teleport-proxy.crt
openssl x509 -in ~/teleport-proxy.crt -noout -fingerprint -sha256
scp ~/teleport-proxy.crt etudiant@172.16.53.10:/home/etudiant/
```

Sur `SRVANSIBLE`, comparer l’empreinte à celle relevée sur la console du bastion. Si elle correspond, vérifier d’abord avec `--cacert`, puis ajouter le certificat au magasin de confiance et vérifier sans option de contournement :[^debian]

```bash
openssl x509 -in ~/teleport-proxy.crt -noout -fingerprint -sha256
curl -fsS --max-time 5 --cacert ~/teleport-proxy.crt \
  https://teleport.local.ecocert3.fr/webapi/ping
sudo install -m 0644 ~/teleport-proxy.crt \
  /usr/local/share/ca-certificates/ecocert-teleport-proxy.crt
sudo update-ca-certificates
curl -fsS --max-time 5 https://teleport.local.ecocert3.fr/webapi/ping
```

**Résultat observé :** réponse JSON sans `-k` ni `--cacert`. Aucun changement du certificat sur le Proxy.

### 2.2 Configurer l’agent

Installer Teleport 18.11.10 sur `SRVANSIBLE` depuis la distribution officielle et contrôler `teleport version`. Conserver OpenSSH et la configuration Ansible. Sur `SRVTELEPORT`, créer un jeton de type `node`, puis déposer uniquement sa valeur sur la cible dans `/root/sp8-join-linux.token` (fichier `root`, mode `0600`). Ne pas enregistrer le secret dans la fiche ni dans une capture.[^ssh]

```bash
# Sur SRVTELEPORT
(umask 077; sudo tctl tokens add --type=node --ttl=15m --format=text > ~/sp8-join-linux.token)
```

Sur `SRVANSIBLE`, pour une installation agent neuve, configurer et démarrer le service. Ne pas écraser un YAML existant sans le vérifier :[^ssh]

```bash
sudo teleport node configure \
  --labels=ecocert_access=linux \
  --proxy=teleport.local.ecocert3.fr:443 \
  --token=/root/sp8-join-linux.token \
  --output=file:///etc/teleport.yaml
sudo systemctl enable --now teleport
```

Si le service tournait déjà avant le changement de confiance, le redémarrer normalement. Sur `SRVTELEPORT`, vérifier que le nœud apparaît, puis associer le login (l’option remplace la liste du trait) :[^tctl]

```bash
sudo tctl nodes ls ecocert_access=linux
sudo tctl users update test-linux --set-logins=etudiant
```

### 2.3 Vérifier l’accès SSH

Depuis le portail, se connecter avec `test-linux`, ouvrir `SRVANSIBLE` avec le login `etudiant` et exécuter `whoami` et `ip a`. Lors du premier essai, le terminal web affichait `disconnected`. Une nouvelle tentative dans un autre navigateur a abouti ; la cause précise du premier échec n’a pas été isolée.

**Résultat observé :** le shell web affiche `etudiant@SRVANSIBLE`, `whoami` renvoie `etudiant` et `ens18` porte `172.16.53.10/24`.

![Session SSH fonctionnelle sur SRVANSIBLE](../assets/situations/sp8-teleport/mission-3-01-ssh-srvansible.png)

## 3. Enregistrer `SRVWIN-TELEPORT` et tester le RDP

### 3.1 Préparer Windows

Utiliser la VM Windows de test hors domaine, avec un accès console de secours. Activer le Bureau à distance. Depuis `SRVTELEPORT`, vérifier `nc -nvz -w 5 172.16.53.160 3389`. Le port a répondu lors du deuxième essai.

Depuis la console du bastion, exporter **la CA Windows de Teleport**, distincte du certificat HTTPS précédemment importé sur Debian :[^rdp]

```bash
curl -kfS --resolve teleport.local.ecocert3.fr:443:127.0.0.1 \
  'https://teleport.local.ecocert3.fr/webapi/auth/export?type=windows' \
  -o ~/teleport-windows.cer && sha256sum ~/teleport-windows.cer
```

Le `-k` est limité à cet export local vers `127.0.0.1`. Récupérer le fichier `.cer` depuis Windows par SCP si l’accès SSH existant le permet, puis vérifier son empreinte avant import :

```powershell
scp etudiant@172.16.53.50:/home/etudiant/teleport-windows.cer .
Get-FileHash .\teleport-windows.cer -Algorithm SHA256
```

Lancer le programme officiel **Teleport Windows Auth Setup** en administrateur (version utilisée : `18.11.15`), sélectionner le `.cer`, puis redémarrer Windows. Cet installateur modifie l’authentification RDP, notamment NLA : limiter ce parcours à la VM de test.[^rdp]

```powershell
reg.exe query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v "Authentication Packages"
```

**Résultat observé :** `teleport` est présent dans `Authentication Packages` après redémarrage.

![Module Teleport inscrit dans les modules d’authentification Windows](../assets/situations/sp8-teleport/mission-3-02-authentification-windows.png)

### 3.2 Ajouter le service Desktop au bastion

Depuis la console de `SRVTELEPORT`, sauvegarder la configuration avec `sudo cp -a /etc/teleport.yaml /etc/teleport.yaml.avant-rdp`, puis ajouter le bloc suivant à la racine du YAML. Ne pas remplacer les blocs Auth, Proxy et SSH existants : le service Desktop tourne **dans le même processus** sur le bastion, pas sur `SRVANSIBLE`.[^rdp][^réseau]

```yaml
windows_desktop_service:
  enabled: true
  listen_addr: 127.0.0.1:3028
  static_hosts:
    - name: SRVWIN-TELEPORT
      addr: "172.16.53.160:3389"
      ad: false
      labels:
        ecocert_access: windows
```

**Incident au démarrage :** sans `listen_addr`, Teleport quittait et `tctl` recevait un refus sur `127.0.0.1:3025`. L’ajout de l’écoute locale a permis au bastion de redémarrer et à la ressource d’apparaître.

**Incident à la connexion :** le Proxy tentait `SRVTELEPORT:3028`, mais ne résolvait pas le nom court. Sauvegarder `/etc/hosts`, puis ajouter `SRVTELEPORT` comme alias à l’entrée `127.0.0.1` sur le bastion. Conserver les autres alias et ne pas modifier la résolution du nom DNS complet.[^hosts]

```text
127.0.0.1 localhost SRVTELEPORT
```

Contrôler le nom court et l’écoute locale, puis vérifier l’enregistrement après démarrage :[^tctl]

```bash
getent ahostsv4 SRVTELEPORT
nc -nvz -w 5 127.0.0.1 3028
sudo tctl status
sudo tctl desktop ls --format=yaml
```

**Résultat observé :** résolution vers `127.0.0.1`, port 3028 ouvert localement et bureau `SRVWIN-TELEPORT` listé avec `ecocert_access: windows` et `non_ad: true`.

### 3.3 Vérifier l’accès RDP

Sur `SRVTELEPORT`, renseigner le compte Windows local pour le profil de test. Se reconnecter au portail avec `test-windows`, ouvrir **Resources → Desktops**, sélectionner `SRVWIN-TELEPORT` puis le login `Administrateur`.[^tctl][^rdp]

```bash
sudo tctl users update test-windows --set-windows-logins=Administrateur
```

**Résultat observé :** le bureau Windows s’ouvre. L’en-tête du portail indique `Administrateur on SRVWIN-TELEPORT`. Le navigateur affiche encore un avertissement HTTPS : la confiance ajoutée sur Debian ne prouve pas que le poste navigateur approuve le certificat.

![Bureau RDP SRVWIN-TELEPORT ouvert via Teleport](../assets/situations/sp8-teleport/mission-3-03-rdp-srvwin-teleport.png)

## 4. Bilan et limites

| Contrôle | Résultat |
|---|---|
| Accès SSH via Teleport | Validé sur `SRVANSIBLE` avec le login `etudiant` |
| Accès RDP via Teleport | Validé sur `SRVWIN-TELEPORT` avec le login local `Administrateur` |
| SSH Windows sans agent[^openssh] | Validé le 10 décembre en [mission 4](sp8-teleport-mission4.md). Le périmètre se limite aux serveurs Linux et Windows. |
| Profils et audit | [Recette des accès et relecture des trois sessions](sp8-teleport-mission4.md) |
| Horaires d’accès | Non mis en œuvre |

## 5. Retour arrière

- Sur `SRVTELEPORT`, si l’ajout RDP empêche le démarrage, restaurer `/etc/teleport.yaml.avant-rdp` puis redémarrer le service depuis la console. Ne pas modifier `/var/lib/teleport`. Pour annuler le changement de résolution locale, retirer uniquement l’alias ajouté dans `/etc/hosts`.
- Sur `SRVANSIBLE`, arrêter uniquement l’agent ajouté avec `sudo systemctl disable --now teleport`. Si la confiance n’est plus nécessaire, retirer `ecocert-teleport-proxy.crt` de `/usr/local/share/ca-certificates/` puis relancer `sudo update-ca-certificates`. Conserver OpenSSH.[^debian]
- Sur `SRVWIN-TELEPORT`, utiliser le programme officiel avec `uninstall`, redémarrer et vérifier l’état de NLA et des accès RDP à partir de la configuration initiale.[^rdp]

[^réseau]: [Teleport — Réseau et ports](https://goteleport.com/docs/reference/deployment/networking/).
[^cert]: [Teleport — Certificats auto-signés dans un environnement de test](https://goteleport.com/docs/installation/self-hosted/self-signed-certs/).
[^debian]: [Debian — update-ca-certificates](https://manpages.debian.org/update-ca-certificates).
[^ssh]: [Teleport — Enrôler un serveur SSH](https://goteleport.com/docs/enroll-resources/server-access/getting-started/).
[^tctl]: [Teleport — Référence tctl](https://goteleport.com/docs/reference/cli/tctl/).
[^rdp]: [Teleport — RDP avec des comptes Windows locaux](https://goteleport.com/docs/enroll-resources/desktop-access/getting-started/).
[^hosts]: [Debian — hosts(5)](https://manpages.debian.org/hosts.5).
[^openssh]: [Teleport — Prérequis OpenSSH sans agent](https://goteleport.com/docs/enroll-resources/server-access/openssh/openssh-agentless/).
