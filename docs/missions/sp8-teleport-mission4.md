# SP8 — Mission 4 : recette des accès et de l’audit Teleport

![Logo Ecocert](../assets/ecocertlogo.png){ width="150" }

> :mortar_board: **Formation** : BTS SIO 2ème année - Option SISR  
> :school: **Établissement** : Lycée Paul-Louis Courier, Tours  
> :calendar: **Date** : Décembre 2026

---
## 1. Objectif et état initial

Nous vérifions que chaque compte de test accède uniquement aux ressources prévues, puis que le compte d’audit peut retrouver les événements et relire les sessions SSH et RDP. Les connexions réussies de la mission 3 servent de référence ; elles ne valident ni les refus ni la relecture.

| Accès | Compte Teleport / rôle | Cible / compte système | Résultat de mission 3 |
|---|---|---|---|
| SSH | `test-linux` / `AdminLinux` | `SRVANSIBLE` (`172.16.53.10`), `etudiant` | Shell web ouvert ; `whoami` renvoie `etudiant`. |
| RDP | `test-windows` / `AdminWindows` | `SRVWIN-TELEPORT` (`172.16.53.160`), `Administrateur` | Bureau ouvert ; l’en-tête du portail affiche la cible et le compte. |

La recette couvre deux serveurs et trois parcours. Le 10 décembre, nous avons ajouté SSH Windows sans agent aux deux accès du 9 décembre. Le profil `AdminInfra` sert au contrôle de visibilité des ressources Linux et Windows. Les équipements réseau et les plages horaires sont hors du périmètre testé.

## 2. Préparer les essais

1. Sur `SRVTELEPORT`, relever les attributions et confirmer la présence des deux cibles avant un test négatif.[^tctl]

   ```bash
   sudo tctl users ls
   sudo tctl nodes ls ecocert_access=linux
   sudo tctl desktop ls --format=yaml
   ```

2. Vérifier les labels attendus : `ecocert_access=linux` pour `SRVANSIBLE`, `ecocert_access=windows` pour `SRVWIN-TELEPORT`. Vérifier que les comptes de test n’ont que leur rôle métier respectif. Si les attributions diffèrent, relever l’écart avant de tirer une conclusion.[^roles]
3. Utiliser une session web distincte par compte, ou se déconnecter complètement entre deux essais. Noter l’heure avec le fuseau, le compte Teleport et la cible. Réserver `teleport-admin` (`editor,auditor`) au contrôle des événements et des enregistrements.[^roles]

Pendant les essais, ne pas modifier les rôles, le pare-feu, les certificats ni le mode d’enregistrement pour obtenir un résultat attendu. La configuration préalable du SSH Windows est détaillée ci-dessous. En cas d’écart, conserver le résultat brut et traiter le diagnostic séparément.

### 2.1 Enrôler `SRVWIN-TELEPORT` en SSH sans agent (prérequis de A3)

Le 10 décembre, nous ajoutons à Teleport Community `18.11.10` le serveur `SRVWIN-TELEPORT` (`172.16.53.160`), sous Windows Server 2025 Standard avec OpenSSH `9.5p2`. Nous utilisons **le serveur OpenSSH de Windows**, sans installer d’agent Teleport. Nous conservons la session RDP ou la console Proxmox pour l’administration et ne modifions pas la configuration RDP. Les certificats SSH ci-dessous ne sont ni le certificat HTTPS du Proxy ni le certificat utilisé pour le RDP.[^openssh][^win-ssh]

#### 1. Démarrer OpenSSH et limiter le flux au bastion

Sur `SRVWIN-TELEPORT`, dans PowerShell administrateur, nous vérifions l’installation, le profil réseau et la règle existante. Dans notre essai, OpenSSH était installé, `sshd` était arrêté et le profil d’`Ethernet` était **Public**. La règle existante était en **Private** avec une source **Any** : même après le démarrage de `sshd` et la restriction de la source, le test TCP expirait tant que la règle ne correspondait pas au profil actif.[^win-ssh-install]

```powershell
Get-WindowsCapability -Online -Name 'OpenSSH.Server*'
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
Get-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' |
    Select-Object Name, Enabled, Direction, Action, Profile
Get-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' |
    Get-NetFirewallAddressFilter | Select-Object RemoteAddress

Set-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' `
    -Profile Public -RemoteAddress '172.16.53.50' -ErrorAction Stop
Start-Service sshd
Get-Service sshd
Get-NetTCPConnection -State Listen -LocalPort 22
```

Depuis `SRVTELEPORT`, nous vérifions que `nc -nvz -w 5 172.16.53.160 22` renvoie `open`. Ce contrôle valide uniquement le flux TCP, pas l’authentification. Nous ne changeons ni le profil de la carte réseau ni les règles RDP.[^win-ssh-install]

#### 2. Faire reconnaître par Windows la CA SSH des utilisateurs Teleport

Sur `SRVTELEPORT`, nous exportons la CA SSH publique des utilisateurs via le Proxy. La commande utilise la copie **publique et déjà vérifiée** du certificat HTTPS, sans désactiver la vérification TLS. Nous conservons la ligne de la CA utilisateur au format clé publique OpenSSH, sans le préfixe `cert-authority` de l’export.[^openssh][^curl]

```bash
curl -fsS --cacert "$HOME/teleport-proxy.crt" \
  'https://teleport.local.ecocert3.fr/webapi/auth/export?type=openssh' \
  -o "$HOME/teleport-openssh-ca.export"
```

Dans `teleport-openssh-ca.pub`, nous plaçons la clé publique de la ligne `type=user` : la ligne commence par `ssh-ed25519` dans notre lab. Nous contrôlons son empreinte avec `ssh-keygen -lf ~/teleport-openssh-ca.pub`. Sur Windows, nous la récupérons dans Téléchargements par SCP sur le canal déjà vérifié, puis comparons l’empreinte : dans notre essai, les deux sorties SHA-256 concordent.[^openssh]

```powershell
Set-Location "$HOME\Downloads"
scp.exe etudiant@172.16.53.50:/home/etudiant/teleport-openssh-ca.pub .
ssh-keygen.exe -lf .\teleport-openssh-ca.pub
$cfg = "$env:ProgramData\ssh\sshd_config"
Copy-Item $cfg "$cfg.avant-teleport"
Copy-Item .\teleport-openssh-ca.pub "$env:ProgramData\ssh\teleport-openssh-ca.pub"
notepad.exe $cfg
```

Dans le fichier, avant le premier `Match` actif, nous ajoutons la directive ci-dessous et enregistrons. Nous validons le fichier avec `sshd.exe -t` avant de redémarrer `sshd` ; la vérification complète figure à l’étape 5. Dans notre essai, `sshd -T` a confirmé le chemin de la CA avant le premier redémarrage.[^win-ssh][^openssh]

```text
TrustedUserCAKeys C:/ProgramData/ssh/teleport-openssh-ca.pub
```

#### 3. Déclarer le nœud SSH dans Teleport

Sur `SRVTELEPORT`, nous créons `~/srvwin-teleport-ssh.yaml`. Le label `ecocert_access: windows` correspond au sélecteur SSH du rôle `AdminWindows`. Le nœud SSH est une ressource distincte du bureau Windows de même nom.[^openssh][^roles]

```yaml
kind: node
version: v2
sub_kind: openssh
metadata:
  labels:
    ecocert_access: windows
spec:
  addr: "172.16.53.160:22"
  hostname: SRVWIN-TELEPORT
```

```bash
sudo tctl create ~/srvwin-teleport-ssh.yaml
sudo tctl get node/SRVWIN-TELEPORT
```

Nous relevons `metadata.name`, l’UUID du nœud créé. Lors d’une reprise, nous réutilisons le nœud existant au lieu d’en créer un deuxième. Lors d’un nouvel enrôlement, nous utilisons l’UUID obtenu à cette étape, pas celui d’une ancienne ressource.[^openssh]

#### 4. Générer et transférer le certificat d’hôte SSH

Sur `SRVTELEPORT`, nous signons le certificat avec l’IP, le nom Teleport et l’UUID du nœud comme noms autorisés. Contrairement à la CA publique de l’étape 2, `srvwin-teleport-host` est une **clé privée d’hôte** ; seul le fichier `-cert.pub` est public. Nous vérifions que le type est `host certificate` et que les trois valeurs figurent sous `Principals`.[^openssh]

```bash
# Remplacer l’UUID ci-dessous par metadata.name relevé à l’étape 3.
node_id='UUID_DU_NOEUD'
dossier=$(mktemp -d "$HOME/srvwin-ssh.XXXXXX")
sudo tctl auth sign \
  --host="172.16.53.160,SRVWIN-TELEPORT,$node_id" \
  --format=openssh --out="$dossier/srvwin-teleport-host"
sudo ssh-keygen -L -f "$dossier/srvwin-teleport-host-cert.pub"
```

Nous gardons les deux fichiers en mode `600` sur le bastion et les attribuons au compte qui effectue le transfert SCP. Lors de l’essai, la copie du certificat public a d’abord échoué avec `Permission denied` : le certificat, lui aussi créé par `sudo`, n’était pas lisible par `etudiant`. Nous avons corrigé les droits sur ce fichier et relancé uniquement sa copie.[^openssh]

```bash
sudo chmod 600 "$dossier/srvwin-teleport-host" "$dossier/srvwin-teleport-host-cert.pub"
sudo chown "$(id -u):$(id -g)" \
  "$dossier/srvwin-teleport-host" "$dossier/srvwin-teleport-host-cert.pub"
printf '%s\n' "$dossier"
```

Dans PowerShell administrateur sur Windows, nous reportons le chemin affiché par le bastion, puis copions les deux fichiers via SCP directement dans `C:\ProgramData\ssh`. Nous ne joignons jamais la clé privée à la fiche ni aux captures.[^openssh]

```powershell
Set-Location "$env:ProgramData\ssh"
$dossier = '/home/etudiant/srvwin-ssh.XXXXXX' # Remplacer par le chemin affiché.
scp.exe "etudiant@172.16.53.50:$dossier/srvwin-teleport-host" .
scp.exe "etudiant@172.16.53.50:$dossier/srvwin-teleport-host-cert.pub" .

$key = "$env:ProgramData\ssh\srvwin-teleport-host"
icacls.exe $key /grant:r '*S-1-5-18:F' '*S-1-5-32-544:F'
icacls.exe $key /inheritance:r
icacls.exe $key /setowner '*S-1-5-32-544'
icacls.exe $key
```

Nous vérifions que les seuls accès affichés sont **Système** et **Administrateurs**. Si une commande échoue ou si d’autres comptes figurent dans les permissions, nous corrigeons avant de redémarrer `sshd`.[^win-acl][^icacls]

#### 5. Charger la configuration et attribuer le login SSH

Dans le Bloc-notes (`notepad.exe $cfg`), nous ajoutons les lignes suivantes à côté de `TrustedUserCAKeys`, toujours avant le premier `Match` actif. Ce sont des directives de `sshd_config`, **pas des commandes PowerShell**.[^openssh][^win-ssh]

```text
HostKey C:/ProgramData/ssh/srvwin-teleport-host
HostCertificate C:/ProgramData/ssh/srvwin-teleport-host-cert.pub
```

*Capture de configuration OpenSSH non retrouvée dans le vault.*

Dans PowerShell, nous vérifions le fichier enregistré et contrôlons les directives. `-t` a renvoyé `0` sans avertissement pendant l’essai ; en cas d’erreur, nous ne redémarrons pas le service.[^win-ssh][^openssh]

```powershell
$sshd = "$env:WINDIR\System32\OpenSSH\sshd.exe"
& $sshd -t -f $cfg
"Code de sortie : $LASTEXITCODE"
& $sshd -T -f $cfg | Select-String '^(trustedusercakeys|hostkey|hostcertificate) '
```

Après validation, nous exécutons `Restart-Service sshd -ErrorAction Stop` et `Get-Service sshd` sur Windows, puis vérifions de nouveau le TCP `22` depuis le bastion. Sur `SRVTELEPORT`, nous affectons le login **SSH** au compte de test sans changer le login **RDP** ni le rôle. L’option remplace la liste des logins SSH ; si d’autres logins doivent être conservés, nous relevons la liste existante avant de la modifier.[^win-ssh][^tctl]

```bash
sudo tctl users update test-windows --set-logins=Administrateur
```

Nous ouvrons une nouvelle session Teleport avec `test-windows`, puis réalisons **A3**. Le contrôle final est l’ouverture du shell Windows via Teleport, suivie de la vérification de l’audit et de l’enregistrement ; ni le port ouvert ni `sshd -t` ne suffisent à valider l’accès.[^openssh][^recording]

**Retour arrière si l’intégration doit être retirée :** depuis la console ou le RDP, nous restaurons `sshd_config.avant-teleport` après vérification, revenons aux paramètres de pare-feu relevés avant l’intervention et rétablissons l’état initial de `sshd` (arrêté dans notre essai). Côté Teleport, nous rétablissons le trait SSH précédent de `test-windows` et supprimons uniquement la ressource `node` correspondant à l’UUID de l’étape 3, pas la ressource bureau. Après vérification que plus rien ne référence les fichiers de cette intégration, nous retirons les copies de la clé privée, du certificat d’hôte et de la CA SSH ajoutés. Ce retour arrière est prévu, pas exécuté dans la recette.[^win-ssh][^tctl][^openssh]

## 3. Tester les accès autorisés

1. **A1 — SSH Linux.** Avec `test-linux`, ouvrir `SRVANSIBLE` depuis **Resources**, choisir `etudiant`, puis exécuter :[^ssh]

   ```bash
   hostname
   whoami
   echo SP8-M4-SSH-A1
   exit
   ```

   Attendu : `SRVANSIBLE`, `etudiant` et le repère visible dans le terminal. Noter l’heure de début et de fin. `exit` termine le shell.

2. **A2 — Bureau Windows.** Avec `test-windows`, ouvrir **Resources → Desktops**, sélectionner `SRVWIN-TELEPORT` et choisir `Administrateur`. Dans PowerShell, exécuter :[^rdp]

   ```powershell
   hostname
   whoami
   Write-Output 'SP8-M4-RDP-A2'
   ```

   Attendu : le bureau de `SRVWIN-TELEPORT`, le compte local `Administrateur` et le repère affiché. Noter l’heure de début et de fin, puis fermer la connexion avec **Disconnect** dans le portail. Pour la relecture RDP, vérifier l’écran affiché, pas les frappes clavier.[^recording]

**Résultats observés le 9 décembre 2026 :**

- **A1 réussi.** `hostname` renvoie `SRVANSIBLE`, `whoami` renvoie `etudiant` et le repère `SP8-M4-SSH-A1` apparaît.

![A1 — Session SSH et repère de recette](../assets/situations/sp8-teleport/mission-4-01-ssh-a1.png)

- **A2 réussi.** Le portail affiche `Administrateur on SRVWIN-TELEPORT`. Le nom de la ressource Teleport (`SRVWIN-TELEPORT`) diffère du nom système affiché par `hostname` (`WIN-LRT7KS9E9EC`). `whoami` confirme le compte local `administrateur` et le repère `SP8-M4-RDP-A2` apparaît.

![A2 — Bureau distant Windows et repère de recette](../assets/situations/sp8-teleport/mission-4-02-rdp-a2.png)

### A3 — SSH Windows sans agent (10 décembre 2026)

Après l’enrôlement OpenSSH sans agent, nous ouvrons dans **Resources** la ressource `SRVWIN-TELEPORT` de type **SSH Server** avec `test-windows` (`AdminWindows`), puis choisissons le login local `Administrateur`. Il s’agit du nœud SSH `172.16.53.160:22`, distinct du bureau RDP de l’essai A2. Dans le terminal web, nous exécutons :[^openssh]

```cmd
hostname
whoami
echo SP8-SSH-WINDOWS
```

**Résultat observé :** le shell s’ouvre. `hostname` renvoie `WIN-LRT7KS9E9EC`, `whoami` renvoie `win-lrt7ks9e9ec\administrateur` et le repère `SP8-SSH-WINDOWS` s’affiche. Nous fermons la session avant de consulter l’audit.

![A3 — Shell SSH Windows et repère de recette](../assets/situations/sp8-teleport/mission-4-09-ssh-windows-a3.png)

## 4. Tester les accès hors rôle

Depuis **Resources**, retirer les filtres de type, d’état ou de favoris avant de rechercher la cible. Pour chacun des cas ci-dessous, confirmer que la cible est toujours présente côté bastion et joignable avec son compte autorisé. Un échec réseau, `disconnected` sans détail ou une indisponibilité du service ne prouve pas un refus d’autorisation.[^roles]

| ID  | Compte         | Cible hors rôle          | Attendu                                          | Observé                                               |
| --- | -------------- | ------------------------ | ------------------------------------------------ | ----------------------------------------------------- |
| N1  | `test-linux`   | `SRVWIN-TELEPORT` en RDP | Cible non visible ou accès refusé explicitement. | `SRVWIN-TELEPORT` non visible ; capture `test-linux`. |
| N2  | `test-windows` | `SRVANSIBLE` en SSH      | Cible non visible ou accès refusé explicitement. | `SRVANSIBLE` non visible ; capture `test-windows`.    |
| N3  | `test-infra`   | `SRVANSIBLE` en SSH      | Cible non visible ou accès refusé explicitement. | Non visible                                           |
| N4  | `test-infra`   | `SRVWIN-TELEPORT` en RDP | Cible non visible ou accès refusé explicitement. | Non visible                                           |

- Si la cible est absente alors que le contrôle autorisé est concluant, noter **« non visible pour ce compte »**. Ne pas écrire « tentative refusée » si aucune connexion n’a été envoyée.
- Si la cible apparaît, noter cet écart de visibilité et, si **Connect** est proposé, relever le résultat de la tentative normale depuis le portail. Distinguer **« refus explicite »**, **« accès obtenu : écart »** et **« échec technique : non concluant »**. Ne pas modifier le rôle pour faire apparaître la cible.
- Si la liste est vide pour `test-infra`, ne pas en conclure que son accès à une ressource `infra` fonctionne : il manque une cible de cette classe.

**Preuves de visibilité :** les deux comptes métier ne voient que leur cible autorisée. Avec `test-infra`, la liste vide a été constatée lors de l’essai, sans capture jointe. Aucune tentative de connexion explicite hors rôle n’est attestée. Ces captures datent du 9 décembre, avant l’ajout de la ressource **SSH Windows** : nous ne les utilisons pas pour conclure sur sa visibilité ou sur son refus d’accès avec `test-linux` ou `test-infra`.

![N1 — Ressources visibles avec test-linux](../assets/situations/sp8-teleport/mission-4-07-visibilite-linux.png)

![N2 — Ressources visibles avec test-windows](../assets/situations/sp8-teleport/mission-4-08-visibilite-windows.png)

## 5. Retrouver les événements d’audit

1. Fermer les sessions de test. Ouvrir le portail avec `teleport-admin`, puis **Audit → Audit Log**. Choisir la période couvrant A1 et A2 en tenant compte du fuseau horaire.[^roles][^audit]
2. Pour **A1**, rechercher `session.start` puis `session.end`. Vérifier le compte `test-linux`, le login `etudiant` et la cible à partir des champs disponibles. Relever l’identifiant de session (`sid` lorsqu’il est affiché).[^audit]
3. Pour **A2**, rechercher les événements de début et de fin de la session **Desktop** dans le même créneau. Vérifier `test-windows`, `Administrateur` et `SRVWIN-TELEPORT` dans les détails disponibles, puis relever l’identifiant de session.[^desktop-events]
4. Pour une tentative effectivement refusée, rechercher un événement correspondant à son heure et à son compte ; relever le type et le détail s’il existe. L’absence d’événement pour une cible seulement masquée ne signifie pas que l’audit est en panne : aucune ouverture de session n’a été tentée.

**Résultat observé le 9 décembre :** les événements de début et de fin sont présents pour A1 et A2. Le journal affiche les heures en UTC.

| Essai | Compte et cible | Début / fin (UTC) | ID de session |
|---|---|---|---|
| A1 | `test-linux` sur `SRVANSIBLE` | 15:29:09 / 15:29:52 | `34649b6f-5bf2-4838-824d-3805ddbaf653` |
| A2 | `test-windows` sur `SRVWIN-TELEPORT` | 15:30:21 / 15:31:15 | `d7a661de-b119-45f9-b945-b686973ff067` |

Le journal indique aussi `Session Uploaded` pour A1.

![Début et fin des sessions A1 et A2 dans le journal d’audit](../assets/situations/sp8-teleport/mission-4-03-journal-audit.png)

**A3, le 10 décembre :** nous retrouvons `Session Started` à `08:50:33.108 UTC` et `Session Ended` à `08:52:05.858 UTC` pour `test-windows` sur `SRVWIN-TELEPORT`. Les événements `Session Recording Accessed` à `08:52:51.645 UTC` et `08:52:56.745 UTC` attestent que `teleport-admin` a accédé à l’enregistrement. Les quatre événements portent le même identifiant : `05c8fca9-c419-4478-85d1-ddc5f68d786e`.

![A3 — Début, fin et accès à l’enregistrement dans le journal d’audit](../assets/situations/sp8-teleport/mission-4-10-audit-ssh-windows.png)

## 6. Relire les enregistrements

Avec `teleport-admin`, ouvrir **Audit → Session Recordings**. Retrouver chaque session terminée par son identifiant ou, à défaut, par la combinaison heure, compte et cible. Lancer la lecture : une ligne présente dans la liste ne prouve pas que le contenu est lisible.[^recording][^rdp]

| ID | Lecture attendue | Observé / preuve |
|---|---|---|
| L1 | Relecture SSH : terminal et sortie `SP8-M4-SSH-A1` visibles. | Validé : repère visible à 00:24 dans le lecteur. |
| L2 | Relecture RDP : bureau Windows et repère `SP8-M4-RDP-A2` affichés à l’écran. | Validé : repère visible à 00:53 dans le lecteur. |
| L3 | Relecture de A3 : shell Windows et repère `SP8-SSH-WINDOWS` visibles. | Validé : repère visible à 00:15 dans le lecteur. |

Si la session vient de se terminer, actualiser la liste après un court délai : l’envoi de l’enregistrement peut être asynchrone. Si l’événement de fin est présent mais que la lecture échoue, noter le message exact et l’identifiant. Vérifier séparément les droits de lecture du compte d’audit, le mode d’enregistrement et les journaux du service concerné. Ne pas considérer l’audit comme entièrement validé tant que la lecture n’a pas abouti.[^roles][^recording]

**Résultat observé le 9 décembre :** `teleport-admin` voit les deux enregistrements et leurs miniatures dans **Session Recordings** (A1 : 44 s ; A2 : 54 s). La capture de la liste prouve leur présence ; les captures du lecteur ci-dessous confirment séparément la relecture des deux repères.

![Les enregistrements A1 et A2 dans Session Recordings](../assets/situations/sp8-teleport/mission-4-04-liste-enregistrements.png)

![L1 — Repère SSH visible dans le lecteur Teleport](../assets/situations/sp8-teleport/mission-4-05-lecture-ssh.png)

![L2 — Repère RDP visible dans le lecteur Teleport](../assets/situations/sp8-teleport/mission-4-06-lecture-rdp.png)

**A3, le 10 décembre :** nous ouvrons l’enregistrement SSH avec `teleport-admin`. Le lecteur affiche `test-windows`, `SRVWIN-TELEPORT`, une durée de **1 min 33 s** et le même identifiant que le journal d’audit : `05c8fca9-c419-4478-85d1-ddc5f68d786e`. Les commandes et le repère sont lisibles.

![L3 — Relecture de la session SSH Windows](../assets/situations/sp8-teleport/mission-4-11-lecture-ssh-windows.png)

## 7. Consigner les résultats et les preuves

| Contrôle                                               | Résultat de recette / fichier de preuve                                                                        |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| A1 — SSH Linux                                         | Rejoué avec succès en mission 4 ; voir la capture en section 3.                                                |
| A2 — RDP Windows                                       | Rejoué avec succès en mission 4 ; voir la capture en section 3.                                                |
| A3 — SSH Windows sans agent                            | Accès validé le 10 décembre ; voir section 3.                                                                  |
| N1 à N4 — Isolation entre profils                      | Cibles hors rôle non visibles ; N1/N2 capturés, N3/N4 déclarés.                                                |
| Événements SSH et RDP                                  | Débuts et fins retrouvés pour A1, A2 et A3 ; accès à l’enregistrement A3 également journalisé. Voir section 5. |
| L1 à L3 — Relecture                                    | Les trois relectures sont validées par les captures du lecteur.                                                |

Conserver des captures séparées pour les sessions ouvertes, les résultats négatifs, les événements et la lecture. Indiquer sur chaque preuve l’identifiant du test, le compte Teleport, la cible et l’heure. Ne pas joindre de jetons, mots de passe, QR codes MFA ni clés privées. Fermer les sessions de test après la recette. Nous ne modifions pas la configuration pendant la recette : l’enrôlement SSH Windows et l’attribution de son login sont des prérequis, séparés de l’essai A3. La fin de recette ne demande donc que la fermeture des sessions.

[^tctl]: [Teleport — Référence de tctl](https://goteleport.com/docs/reference/cli/tctl/).
[^roles]: [Teleport — Référence des rôles et permissions](https://goteleport.com/docs/reference/access-controls/roles/).
[^ssh]: [Teleport — Accès SSH aux serveurs](https://goteleport.com/docs/enroll-resources/server-access/getting-started/).
[^rdp]: [Teleport — Accès RDP avec comptes locaux](https://goteleport.com/docs/enroll-resources/desktop-access/getting-started/).
[^audit]: [Teleport — Événements et journaux d’audit](https://goteleport.com/docs/reference/deployment/monitoring/audit/).
[^desktop-events]: [Teleport — Référence des événements d’audit](https://goteleport.com/docs/reference/audit-events/).
[^recording]: [Teleport — Enregistrement et relecture des sessions](https://goteleport.com/docs/reference/architecture/session-recording/).

[^openssh]: [Teleport — Enrôlement manuel d’un serveur OpenSSH sans agent](https://goteleport.com/docs/enroll-resources/server-access/openssh/openssh-manual-install/).

[^win-ssh]: [Microsoft — Configuration du serveur OpenSSH sous Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-server-configuration).
[^win-ssh-install]: [Microsoft — Installation et démarrage d’OpenSSH sous Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse).
[^win-acl]: [Win32-OpenSSH — Protection des clés d’hôte](https://github.com/PowerShell/Win32-OpenSSH/wiki/Security-protection-of-various-files-in-win32-openssh).
[^icacls]: [Microsoft — Référence d’icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls).
[^curl]: [curl — Vérification des certificats TLS](https://curl.se/docs/sslcerts.html).
