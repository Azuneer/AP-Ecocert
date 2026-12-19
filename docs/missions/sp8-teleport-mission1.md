# SP8 — Mission 1 : déployer le bastion Teleport et adapter le filtrage Stormshield

![Logo Ecocert](../assets/ecocertlogo.png){ width="150" }

> :bust_in_silhouette: **Fiche rédigée par** : GADONNAUD Ewen  
> :mortar_board: **Formation** : BTS SIO 2ème année - Option SISR  
> :school: **Établissement** : Lycée Paul-Louis Courier, Tours  
> :calendar: **Date** : Novembre 2026

--- 
## 1. Objectif et périmètre

Déployer les services **Auth** et **Proxy** de Teleport dans une VM et rendre l’interface web accessible depuis le poste d’administration, à travers les règles de filtrage adaptées.

Le service Auth gère notamment l’autorité de certification du cluster et l’authentification. Le Proxy constitue le point d’entrée des utilisateurs et des agents. Les deux peuvent être regroupés sur une même machine pour une maquette. Ce choix ne constitue pas une architecture de production hautement disponible.[^1]

Cette fiche ne couvre pas les comptes et les rôles RBAC (mission 2), l’enrôlement des cibles (mission 3), ni la recette complète des sessions (mission 4).

### Choix retenus pour la maquette

- Une VM Linux hébergeant Auth et Proxy.
- Debian 13 proposé comme système ; la documentation d’installation indique Debian 9 et versions ultérieures dans sa matrice de prise en charge.[^2]
- Teleport Community Edition, branche 18.x. Les pages consultées donnent **18.11.10** dans leurs exemples d’installation ; ce numéro n’est pas présenté ici comme une garantie de dernière version disponible.[^1]
- TLS Routing sur TCP 443 pour les connexions au Proxy.[^3]
- Certificat HTTPS auto-signé généré par Teleport : **uniquement pour cette maquette isolée**, pas pour la production.[^4]

**Il n’est pas demandé de construire une PKI interne.** Ne pas confondre le certificat HTTPS présenté par le Proxy avec les certificats d’accès que l’Auth Service gère pour les ressources du cluster.[^1][^4]

## 2. Paramètres retenus pour le bastion

La maquette utilise le VLAN 53 pour les serveurs. La résolution du nom du bastion a été contrôlée depuis le réseau local.

| Paramètre                           | Valeur retenue                                                                     |
| ----------------------------------- | ---------------------------------------------------------------------------------- |
| Nom de la VM                        | `SRVTELEPORT` — proposition                                                        |
| Adresse IP du bastion | `172.16.53.50` |
| Préfixe / masque                    | `/24` — `255.255.255.0`                                                            |
| Réseau                              | `172.16.53.0/24`                                                                   |
| VLAN                                | `53` — Serveurs                                                                    |
| Bridge Proxmox                      | `Projet C`                                                                         |
| Passerelle | `172.16.53.253` (plan d’adressage du VLAN 53) |
| Serveur DNS                         | Adresse du DNS interne hébergeant ou résolvant `local.ecocert3.fr` : `172.16.53.1` |
| Domaine existant                    | `local.ecocert3.fr`                                                                |
| FQDN du bastion                     | `teleport.local.ecocert3.fr`                                                       |
| Version Teleport installée          | À relever après installation                                                       |
| Version Stormshield SNS             | V.4.8.15                                                                           |
| Numéro / nom de la politique active | À relever                                                                          |

Le nom retenu dans les commandes et le YAML est `teleport.local.ecocert3.fr`. Ne pas changer le nom du cluster au hasard après son initialisation : la référence précise que modifier `cluster_name` n’a pas d’effet sur un cluster déjà créé.[^5]

## 3. Prérequis et préparation

### 3.1 Préparer la VM

Dans Proxmox, créer une VM et installer Debian 13. Proposition de dimensionnement pour l’AP :

| Ressource | Proposition |
| --- | --- |
| Processeur | 2 vCPU |
| Mémoire | 4 Go |
| Disque | 40 Go |
| Carte réseau | Une interface raccordée au VLAN 53 — Serveurs |

Ces valeurs sont un choix de maquette, pas les ressources constatées ni un dimensionnement de production. Le guide Teleport indique qu’un essai peut démarrer avec 2 vCPU et 1 Go de RAM ; l’espace nécessaire augmentera notamment avec les données et les enregistrements conservés.[^1]

Avant de modifier le réseau ou le firewall, conserver l’accès à la console Proxmox. Prévoir un compte système autorisé à utiliser `sudo`, ou exécuter les commandes en root en retirant `sudo`.

Configurer l’interface de la VM avec **172.16.53.50/24**, dans le **VLAN 53 — Serveurs**, avec la méthode réseau déjà utilisée dans la maquette. La passerelle proposée est **172.16.53.253**, sous réserve qu’elle soit toujours celle du VLAN. Utiliser le **DNS interne qui résout `local.ecocert3.fr` (172.16.53.1)**

Sur la VM, relever :

```bash
cat /etc/os-release
ip -br address
ip route
timedatectl status
```

### 3.2 Préparer le nom DNS

Créer ou vérifier l’enregistrement DNS suivant dans la zone `local.ecocert3.fr` :

| Type | Nom dans la zone | Nom complet                  | Adresse        |
| ---- | ---------------- | ---------------------------- | -------------- |
| A    | `teleport`       | `teleport.local.ecocert3.fr` | `172.16.53.50` |

Le nom devra être résolu depuis le poste d’administration et, plus tard, depuis les machines exécutant les agents Teleport. La documentation recommande de disposer d’un nom de domaine pour le Proxy.[^1]

Pour un essai provisoire uniquement, une entrée dans le fichier `hosts` peut remplacer l’enregistrement DNS sur **chaque poste concerné**. Cette entrée ne configure pas le DNS du réseau.

Ligne à utiliser si le fichier `hosts` sert de solution provisoire :

```text
172.16.53.50    teleport.local.ecocert3.fr
```

Depuis une machine Linux, vérifier :

```bash
getent hosts teleport.local.ecocert3.fr
```

**Résultat attendu :** `teleport.local.ecocert3.fr` renvoie **172.16.53.50**. Le wildcard DNS des accès aux applications web n’est pas mis en place ici : cette mission se limite au socle Auth/Proxy. Le guide général le prévoit pour les sous-domaines d’applications publiées.[^1]

![3.2 Préparer le nom DNS](../assets/situations/sp8-teleport/mission-1-01-3-2-preparer-le-nom-dns.png)

![3.2 Préparer le nom DNS](../assets/situations/sp8-teleport/mission-1-02-3-2-preparer-le-nom-dns.png)
## 4. Préparer le filtrage Stormshield

### 4.1 Sauvegarder la situation existante

Avant toute modification :

1. Relever la version SNS et la politique actuellement active.
2. Sauvegarder la configuration du firewall selon la procédure habituelle de l’établissement.
3. Conserver une copie de la politique existante ou un relevé précis des règles modifiées.
4. Vérifier que l’accès d’administration du Stormshield sera conservé.

La fonction **Éditer > Copier vers** permet de copier une politique dans un autre emplacement. N’utiliser qu’un emplacement dont le remplacement est autorisé. L’activation d’une politique applique simultanément son filtrage et son NAT : ne pas activer une politique vide en ne pensant modifier que les nouvelles règles Teleport.[^6]

### 4.2 Définir les flux

Matrice proposée, à adapter à l’architecture réelle :

| Source                                    | Destination                          | Service                                                       | Usage / décision                                                              |
| ----------------------------------------- | ------------------------------------ | ------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Poste ou réseau d’administration autorisé | SRVTELEPORT (`172.16.53.50`)         | TCP 443                                                       | Autoriser l’accès au Proxy                                                    |
| Poste d’administration autorisé           | SRVTELEPORT (`172.16.53.50`)         | TCP 22                                                        | Facultatif et temporaire, si SSH est utilisé pour l’installation              |
| SRVTELEPORT (`172.16.53.50`)              | DNS autorisé                         | UDP/TCP 53                                                    | Résolution de noms, si ce flux traverse le firewall                           |
| SRVTELEPORT (`172.16.53.50`)              | Serveur NTP autorisé                 | UDP 123                                                       | Synchronisation horaire, si ce flux traverse le firewall                      |
| SRVTELEPORT (`172.16.53.50`)              | Dépôts Debian / Teleport nécessaires | TCP 443 ; TCP 80 seulement si les dépôts configurés l’exigent | Installation et mises à jour, selon la politique de sortie de l’établissement |
| Machines hébergeant les futurs agents     | SRVTELEPORT (`172.16.53.50`)         | TCP 443                                                       | À préparer ou à activer lors de la mission 3                                  |
| Réseau de test non autorisé               | SRVTELEPORT (`172.16.53.50`)         | TCP 443                                                       | Bloquer et tracer pour le contrôle d’accès réseau                             |

En mode TLS Routing, le Proxy regroupe les connexions sur TCP 443. Les agents établissent leurs tunnels vers le Proxy en sortie. Il n’est donc pas nécessaire d’ouvrir par défaut les ports historiques 3023 et 3024 pour cette architecture.[^3]

Le port TCP 3025 est celui de l’Auth Service. Dans cette fiche, Auth et Proxy sont sur la même VM et Auth écoute uniquement sur la boucle locale : **aucune ouverture réseau du port 3025 n’est prévue**. Cette décision devra être revue si les services sont séparés sur plusieurs machines.[^3][^5]

Ne pas ajouter de NAT entrant depuis Internet pour cette maquette interne. La méthode auto-signée retenue ici ne nécessite pas de validation publique Let’s Encrypt.

**Attention :** si deux machines communiquent directement dans le même VLAN sans traverser Stormshield, une règle sur ce firewall ne contrôlera pas ce flux. Choisir des postes de test dont le chemin réseau traverse réellement le firewall.[^7]

### 4.3 Créer les objets et les règles

Les intitulés suivants proviennent de la documentation SNS v5 ; vérifier leur équivalent sur la version installée.

1. Ouvrir **Configuration > Objets > Objets réseau**.
2. Cliquer sur **Ajouter**, puis sélectionner le type **Machine**.
3. Créer l’objet `SRV_TELEPORT` avec l’adresse **172.16.53.50**.
4. Créer ou réutiliser les objets du poste d’administration, des DNS et du NTP autorisés.[^8]
5. Ouvrir **Configuration > Politique de sécurité > Filtrage et NAT**.
6. Dans la bonne politique, choisir **Nouvelle règle > Règle standard**.
7. Passer l’état sur **On** et l’action sur **Passer**.
8. Sélectionner la source autorisée, la destination `SRV_TELEPORT` et le port destination **TCP 443**.
9. Sélectionner le niveau de trace **Tracer** et ajouter un commentaire, par exemple `SP8 - accès Proxy Teleport depuis administration`.
10. Décliner les autres règles strictement nécessaires à partir de la matrice.[^9]
11. Contrôler l’ordre des règles. Une règle générale d’autorisation ne doit pas rendre les restrictions prévues inopérantes : le filtrage s’arrête à la première correspondance.[^10]
12. Cliquer sur **Appliquer**, puis **Activer maintenant** si cette action est proposée pour activer la politique modifiée.[^6]

Ne pas ajouter de déchiffrement TLS à cette règle pour l’AP : la proposition est un passage TCP 443 vers le Proxy, pas une terminaison HTTPS intermédiaire. Teleport utilise notamment SNI et ALPN pour son multiplexage ; une inspection intermédiaire incompatible devra être diagnostiquée séparément.[^11]

![4.3 Créer les objets et les règles](../assets/situations/sp8-teleport/mission-1-03-4-3-creer-les-objets-et-les-regles.png)
## 5. Installer Teleport

Sur la VM Debian :

```bash
sudo apt update
sudo apt install -y ca-certificates curl jq
```

Les paquets préparent les téléchargements HTTPS et la lecture des réponses JSON. Si l’accès aux dépôts échoue, corriger le DNS, le routage ou le filtrage avant de poursuivre.

Télécharger le script officiel dans un fichier, plutôt que l’exécuter directement à travers un pipe :

```bash
curl -fL https://cdn.teleport.dev/install.sh -o /tmp/teleport-install.sh
less /tmp/teleport-install.sh
```

Appuyer sur `q` pour quitter la lecture. Après vérification de la provenance et du contenu, installer la version utilisée comme référence dans cette fiche :

```bash
sudo bash /tmp/teleport-install.sh 18.11.10
```

Cette commande reprend le script et le numéro de version du guide officiel Community Edition, en séparant téléchargement et exécution. Si une autre version est imposée par l’établissement, adapter la fiche à cette version avant d’exécuter l’installation.[^1]

Vérifier :

```bash
teleport version
tctl version
```

**Résultat attendu :** les outils sont présents et leur version correspond à celle installée. Enregistrer la sortie dans les preuves de la mission.[^2]

![5. Installer Teleport](../assets/situations/sp8-teleport/mission-1-04-5-installer-teleport.png)
## 6. Configurer Auth et Proxy

### 6.1 Vérifier l’absence de configuration existante

```bash
sudo ls -l /etc/teleport.yaml
```

Sur une nouvelle installation, le fichier peut ne pas exister. S’il existe, le lire et le sauvegarder **avant** toute modification :

```bash
sudo cp -a /etc/teleport.yaml /etc/teleport.yaml.avant-sp8
```

Ne pas écraser une installation déjà utilisée par d’autres personnes. La procédure ci-dessous vise un nouveau cluster de maquette.

### 6.2 Créer le fichier

```bash
sudo nano /etc/teleport.yaml
```

Insérer cette configuration minimale **proposée pour la maquette**, avec le FQDN déjà renseigné :

```yaml
version: v3

teleport:
  nodename: SRVTELEPORT
  data_dir: /var/lib/teleport
  log:
    output: stderr
    severity: INFO

auth_service:
  enabled: true
  listen_addr: 127.0.0.1:3025
  cluster_name: teleport.local.ecocert3.fr
  proxy_listener_mode: multiplex

proxy_service:
  enabled: true
  web_listen_addr: 0.0.0.0:443
  public_addr: teleport.local.ecocert3.fr:443
  https_keypairs: []

ssh_service:
  enabled: false
```

Explication des choix :

| Élément | Fonction dans cette maquette |
| --- | --- |
| `version: v3` | Format de configuration actuel documenté |
| `data_dir` | Répertoire des données locales du cluster |
| `auth_service.enabled` | Active le service Auth |
| `127.0.0.1:3025` | Limite son écoute à la VM elle-même |
| `cluster_name` | Définit le nom du nouveau cluster |
| `proxy_listener_mode: multiplex` | Active le routage des protocoles par le port web du Proxy |
| `web_listen_addr` | Fait écouter le Proxy sur TCP 443 |
| `public_addr` | Annonce le nom et le port que les clients utiliseront |
| `https_keypairs: []` | Aucun certificat HTTPS fourni ; sans ACME configuré, Teleport utilise un certificat auto-signé |
| `ssh_service.enabled: false` | N’enrôle pas automatiquement la VM comme serveur SSH Teleport ; le service OpenSSH Debian, s’il existe, est distinct |

Les champs sont documentés dans la référence de configuration. La limitation à la boucle locale et l’assemblage minimal ci-dessus sont des choix pour cette architecture, pas une configuration testée sur votre VM.[^5][^4]

Protéger le fichier et tester sa configuration :

```bash
sudo chown root:root /etc/teleport.yaml
sudo chmod 600 /etc/teleport.yaml
sudo teleport configure --test=/etc/teleport.yaml
```

L’option `--test` est documentée pour tester un fichier de configuration. En cas d’erreur, corriger notamment les noms de champs, les valeurs et l’indentation avant de démarrer. Une absence d’erreur de configuration ne prouve pas que les flux réseau fonctionnent.[^12]

## 7. Démarrer et contrôler le service

```bash
sudo systemctl enable teleport
sudo systemctl start teleport
sudo systemctl status teleport --no-pager
```

**Résultat attendu :** service `active (running)`. L’activation permet son lancement au 
démarrage du système.[^1]

![7. Démarrer et contrôler le service](../assets/situations/sp8-teleport/mission-1-05-7-demarrer-et-controler-le-service.png)

Consulter les journaux et les ports :

```bash
sudo journalctl -u teleport -n 100 --no-pager
sudo ss -lntp
```

Contrôles attendus pour la configuration proposée :

- TCP 443 en écoute sur les interfaces de la VM, pour le Proxy ;
- TCP 3025 en écoute uniquement sur `127.0.0.1`, pour Auth ;
- pas de service SSH Teleport sur TCP 3022 ;
- pas de ports Proxy séparés 3023 / 3024, puisque TLS Routing est retenu.[^3][^5]

![7. Démarrer et contrôler le service](../assets/situations/sp8-teleport/mission-1-06-7-demarrer-et-controler-le-service.png)

Tester localement la réponse du Proxy :

```bash
curl -k --fail --show-error \
  --resolve teleport.local.ecocert3.fr:443:127.0.0.1 \
  https://teleport.local.ecocert3.fr/webapi/ping
```

**Résultat attendu :** une réponse JSON du Proxy. Le chemin `/webapi/ping` est documenté pour consulter les paramètres d’accès du Proxy.[^3]

![7. Démarrer et contrôler le service](../assets/situations/sp8-teleport/mission-1-07-7-demarrer-et-controler-le-service.png)

`-k` désactive la vérification du certificat HTTPS : il est utilisé ici uniquement parce que la maquette a un certificat auto-signé non approuvé. Ce test vérifie une réponse du service, **pas l’authenticité de son certificat**. La documentation déconseille cette approche en production.[^4]

## 8. Tester depuis le poste d’administration

Depuis un poste Linux disposant de `curl` :

```bash
getent hosts teleport.local.ecocert3.fr
curl -k --fail --show-error --connect-timeout 5 \
  https://teleport.local.ecocert3.fr/webapi/ping
```

Depuis un poste Windows, contrôler au minimum le port :

```powershell
Test-NetConnection teleport.local.ecocert3.fr -Port 443
```

Puis ouvrir dans le navigateur :

```text
https://teleport.local.ecocert3.fr
```

![8. Tester depuis le poste d’administration](../assets/situations/sp8-teleport/mission-1-08-8-tester-depuis-le-poste-dadministration.png)

Un avertissement de certificat est attendu avec ce choix auto-signé. Pour cet essai isolé, vérifier d’abord le nom, l’adresse et que la connexion vise bien votre VM avant d’accepter l’exception. Ne pas présenter l’acceptation de cette alerte comme une configuration HTTPS approuvée ou utilisable en production.[^4]

La capture montre la page d’accueil de Teleport. La [mission 2](sp8-teleport-mission2.md) décrit les comptes et les rôles.

### Confiance dans le certificat du laboratoire

Avec ce certificat auto-signé non approuvé, les clients `tsh`, `tctl` distants et certains services Teleport peuvent refuser la connexion au Proxy. Le guide décrit des options `--insecure` pour des essais, mais elles ne doivent pas devenir une solution de production. La [mission 3](sp8-teleport-mission3.md) décrit le raccordement des ressources.[^4]

## Sources

[^1]: [Teleport — Déployer Community Edition](https://goteleport.com/docs/get-started/deploy-community/).
[^2]: [Teleport — Installation sur Linux](https://goteleport.com/docs/installation/single-machine/linux/).
[^3]: [Teleport — Réseau et ports](https://goteleport.com/docs/reference/deployment/networking/).
[^4]: [Teleport — Certificats auto-signés en environnement de test](https://goteleport.com/docs/installation/self-hosted/self-signed-certs/).
[^5]: [Teleport — Référence de configuration](https://goteleport.com/docs/reference/deployment/config/).
[^6]: [Stormshield — Politiques de filtrage et NAT](https://documentation.stormshield.eu/SNS/v5/fr/Content/User_Configuration_Manual_SNS_v5/Filtering_and_NAT/Policies.htm).
[^7]: [Stormshield — Mettre en œuvre une règle de filtrage](https://documentation.stormshield.eu/SNS/v5/fr/Content/HowTo_-_Implementing_a_filtering_rule/HT-Filter-rules.htm).
[^8]: [Stormshield — Créer les objets réseau](https://documentation.stormshield.eu/SNS/v5/fr/Content/HowTo_-_Implementing_a_filtering_rule/Creating-network-objects.htm).
[^9]: [Stormshield — Ajouter une règle de filtrage](https://documentation.stormshield.eu/SNS/v5/fr/Content/HowTo_-_Implementing_a_filtering_rule/Adding-filter-rule.htm).
[^10]: [Stormshield — Tableau des règles de filtrage](https://documentation.stormshield.eu/SNS/v4/fr/Content/User_Configuration_Manual_SNS_v4.3_LTSB/Filtering_and_NAT/Filtering_tab_filter_table.htm).
[^11]: [Teleport — Architecture du routage TLS](https://goteleport.com/docs/architecture/tls-routing/).
[^12]: [Teleport — Référence de la commande teleport](https://goteleport.com/docs/reference/cli/teleport/).
