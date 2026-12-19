# SP8 — Mission 2 : configurer les utilisateurs et les rôles Teleport

![Logo Ecocert](../assets/ecocertlogo.png){ width="150" }

> :mortar_board: **Formation** : BTS SIO 2ème année - Option SISR  
> :school: **Établissement** : Lycée Paul-Louis Courier, Tours  
> :calendar: **Date** : Décembre 2026

---
## 1. Objectif et périmètre

Nous séparons l’administration du bastion de l’administration des cibles. Nous prévoyons un compte local pour gérer Teleport et consulter l’audit, puis trois rôles d’accès distincts : `AdminLinux`, `AdminWindows` et `AdminInfra`. Le mappage relie chaque identité Teleport aux comptes système utilisables sur ses cibles ; il ne crée pas ces comptes.[^1][^2]

**Écart au sujet :** les restrictions du lundi au vendredi pour les serveurs et de 18 h à minuit les jours ouvrés pour l’infrastructure ne sont pas mises en œuvre. Le schéma RBAC de cette version ne prévoit pas de calendrier hebdomadaire directement dans un rôle. Le délai de validité d’un certificat ne remplace pas un horaire. Aucun contournement Stormshield n’est configuré dans cette mission.[^3]

## 2. Vérifier les prérequis

- Bastion de la mission 1 : `SRVTELEPORT`, `172.16.53.50/24`, VLAN 53. Proxy : `teleport.local.ecocert3.fr:443`.
- Accès à la console de la VM, avec `sudo`, et navigateur sur un poste autorisé à joindre le Proxy.
- Certificat HTTPS auto-signé hérité de la maquette. L’avertissement de confiance peut subsister : vérifier l’identité du Proxy avant toute inscription ou saisie de mot de passe ; ne pas désactiver globalement la validation TLS.[^4]

Depuis la console du bastion, exécuter :

```bash
teleport version
tctl version
sudo systemctl is-active teleport
sudo tctl status
sudo tctl users ls
sudo tctl get role/editor,role/auditor
```

Attendre `active` pour le service et un état de cluster lisible avec `tctl status`. Exécuter `tctl` localement sur la VM Auth : inutile d’ouvrir son port `3025` aux postes clients. Relever les comptes existants avant de créer quoi que ce soit.[^5]

## 3. Créer le compte principal de la plateforme

Nous réservons le rôle prédéfini `editor` à la gestion des comptes, des rôles et de la configuration du cluster, et `auditor` à la consultation des événements et des enregistrements. Nous n’ajoutons pas le rôle générique `access`, qui autorise un périmètre de ressources large. Les rôles `editor` et `auditor` n’accordent pas à eux seuls de connexion interactive aux cibles dans leurs définitions standard. La séparation reste opérationnelle, pas absolue : `editor` peut modifier les attributions de rôles.[^6]

Si le compte `teleport-admin` n’existe pas, le créer :

```bash
sudo tctl users add teleport-admin --roles=editor,auditor --ttl=1h
```

1. Ouvrir le lien d’invitation sur le poste autorisé, par le nom `teleport.local.ecocert3.fr`. Le lien produit par cette commande expire après une heure.[^2][^5]
2. Choisir un mot de passe propre au compte et configurer le second facteur proposé, par exemple un code à usage unique si ce mode est activé dans le cluster.[^2][^7]
3. Se connecter à l’interface web et vérifier l’accès aux pages des utilisateurs et des rôles, ainsi qu’à la consultation de l’audit. Une liste d’enregistrements vide à ce stade ne prouve ni un défaut ni le bon fonctionnement de l’enregistrement.[^6][^7]
4. Ne conserver ni lien d’invitation, ni QR code d’inscription, ni code à usage unique dans les captures ou le dossier de l’AP.

Si un compte principal existe déjà, contrôler ses rôles et conserver l’accès console. Ne pas recréer le compte, réinitialiser son authentification ou écraser ses rôles pour suivre l’exemple. Une réinitialisation `tctl users reset` réinitialise aussi les seconds facteurs : elle ne sert pas à une simple vérification.[^5]

## 4. Créer les trois rôles d’accès

Les noms de comptes de test et la convention de labels ci-dessous sont des choix de maquette. Les labels sont à reporter exactement sur les ressources lors de la mission 3, pas à poser sur les utilisateurs.[^1][^8]

| Rôle | Ressources visées | Label exigé | Identité sur la cible |
|---|---|---|---|
| `AdminLinux` | Nœuds SSH Linux | `ecocert_access=linux` | Trait `logins` |
| `AdminWindows` | Bureaux Windows (RDP) et nœuds SSH Windows si l’intégration le permet | `ecocert_access=windows` | Trait `windows_logins` pour RDP, `logins` pour SSH |
| `AdminInfra` | Équipements réseau, si présentés à Teleport comme cibles SSH compatibles | `ecocert_access=infra` | Trait `logins` |

**Les rôles sélectionnent des ressources déjà connues du cluster.** Un sélecteur SSH Windows ne met pas en service OpenSSH, et un label sur un relais Linux ne transforme pas les équipements qu’il rejoint en cibles Teleport individuelles. Valider le mode d’enrôlement et la compatibilité des cibles en mission 3, sans annoncer que SSH Windows ou SSH réseau fonctionne à ce stade.[^1][^8]

Sur le bastion, créer le répertoire et ouvrir le fichier :

```bash
mkdir -p ~/sp8-mission-2
cd ~/sp8-mission-2
nano roles-ecocert.yaml
```

Copier les trois définitions dans `roles-ecocert.yaml`. Les deux traits entre doubles accolades sont interprétés par Teleport ; les conserver tels quels.[^1][^3][^8]

```yaml
kind: role
version: v7
metadata:
  name: AdminLinux
spec:
  allow:
    node_labels:
      ecocert_access: linux
    logins: ['{{internal.logins}}']
---
kind: role
version: v7
metadata:
  name: AdminWindows
spec:
  allow:
    node_labels:
      ecocert_access: windows
    logins: ['{{internal.logins}}']
    windows_desktop_labels:
      ecocert_access: windows
    windows_desktop_logins: ['{{internal.windows_logins}}']
---
kind: role
version: v7
metadata:
  name: AdminInfra
spec:
  allow:
    node_labels:
      ecocert_access: infra
    logins: ['{{internal.logins}}']
```

Vérifier que les noms ne désignent pas des rôles déjà utilisés, puis importer et relire :

```bash
sudo tctl get roles
sudo tctl create roles-ecocert.yaml
sudo tctl get role/AdminLinux,role/AdminWindows,role/AdminInfra
```

Contrôler les sélecteurs et l’absence de wildcard dans les labels. Ne pas ajouter `-f` à la première création : cette option signifie **forcer le remplacement**, pas « lire un fichier ». En cas d’erreur lors de l’import, relire les rôles avant de relancer ; vérifier quels objets ont été créés.[^5]

## 5. Créer les comptes de test et inscrire le second facteur

Créer un compte par rôle, sans ajouter les rôles génériques `access`, `editor` ou `auditor`. Les noms ci-dessous sont les identifiants **dans Teleport**. Le compte système à utiliser sur chaque cible sera renseigné et vérifié lors de l’enrôlement en mission 3. Ne pas recréer les comptes déjà présents.[^2][^5]

```bash
sudo tctl users add test-linux --roles=AdminLinux --ttl=1h
sudo tctl users add test-windows --roles=AdminWindows --ttl=1h
sudo tctl users add test-infra --roles=AdminInfra --ttl=1h
```

Ouvrir chaque invitation séparément, par exemple dans une fenêtre privée, puis définir le mot de passe et inscrire le second facteur. Fermer la fenêtre privée entre deux comptes pour ne pas mélanger les sessions. Le délai d’une heure concerne l’invitation, pas les horaires de connexion.[^2][^5]

Contrôler les attributions avec `sudo tctl users ls`.

**Résultat observé :**

```text
User           Roles
-------------- --------------
teleport-admin editor,auditor
test-infra     AdminInfra
test-linux     AdminLinux
test-windows   AdminWindows
```

Cette sortie prouve les attributions, mais ne montre pas les identifiants sur les cibles ni l’inscription du second facteur.

## 6. Contrôler le mappage et préparer la recette

L’authentification locale au bastion et le compte sur la cible sont distincts. Dans le parcours SSH pris en charge par Teleport, l’authentification au cluster fournit un certificat de courte durée ; le rôle détermine alors les nœuds accessibles et les identifiants système autorisés, sans ressaisir le mot de passe SSH de la cible. Ce fonctionnement ne démontre ni une intégration SSO externe, ni la compatibilité de toutes les cibles. Les trois rôles métier n’accordent pas de consultation générale explicite des audits ; vérifier ce comportement avec les comptes de test, notamment si un compte reçoit plusieurs rôles.[^1][^2][^6]

### Contrôles de mission 2

| Contrôle | Résultat / preuve |
|---|---|
| Compte principal | Création et inscription du second facteur confirmées ; contrôles web déclarés réussis. |
| Trois rôles | Rôles présents et attribués ; vérification de leur définition déclarée réussie. |
| Comptes de test | Les trois attributions sont confirmées par la sortie ci-dessus ; contrôles de connexion déclarés réussis. |
| Audit général | Le compte d’audit a permis de relire trois sessions en [mission 4](sp8-teleport-mission4.md). |
| Horaires | Non mis en œuvre. |

### Contrôles après enrôlement (missions 3 et 4)

La [mission 3](sp8-teleport-mission3.md) montre l’accès SSH au serveur Linux et l’ouverture du bureau Windows en RDP. La [recette du 10 décembre](sp8-teleport-mission4.md) ajoute SSH Windows sans agent et relie chaque session aux événements et à sa relecture.

Le profil infrastructure n’avait aucune cible réseau enrôlée. Une liste vide ne suffit pas à démontrer un refus d’accès.

## 7. Retour arrière

Conserver l’accès console et le compte d’administration principal. Si des rôles ou comptes préexistants doivent être modifiés, relever leurs attributions et exporter uniquement les définitions utiles **avant** modification, sans `--with-secrets`. En cas de retour arrière, restaurer les attributions précédentes avant de supprimer des rôles.[^5]

Si les trois comptes et rôles ci-dessous ont été créés uniquement pour la mission et ne sont utilisés par personne d’autre, supprimer d’abord les comptes de test, puis les rôles devenus inutilisés :[^5]

```bash
sudo tctl users rm test-linux,test-windows,test-infra
sudo tctl rm role/AdminLinux
sudo tctl rm role/AdminWindows
sudo tctl rm role/AdminInfra
sudo tctl users ls
sudo tctl get roles
```

Ne pas supprimer `teleport-admin`, les rôles prédéfinis ou les données du cluster dans ce retour arrière. Ne pas supposer que la suppression d’un compte coupe immédiatement une session déjà ouverte ; ce retour arrière porte sur les objets créés pour la mission.

## Sources

- Sujet *Situation professionnelle n°8 — Exploration — Bastion d’accès Teleport*, p. 1–2 ; fiche de mission 1 pour l’état documenté du bastion.
[^1]: [Teleport — Référence des rôles RBAC](https://goteleport.com/docs/reference/access-controls/roles/).
[^2]: [Teleport — Utilisateurs locaux](https://goteleport.com/docs/zero-trust-access/rbac-get-started/users/).
[^3]: [Teleport v18.11.10 — Schéma des options et conditions des rôles](https://github.com/gravitational/teleport/blob/v18.11.10/api/proto/teleport/legacy/types/types.proto) et [versions de rôles prises en charge](https://github.com/gravitational/teleport/blob/v18.11.10/api/types/role.go).
[^4]: [Teleport — Certificats auto-signés en environnement de test](https://goteleport.com/docs/installation/self-hosted/self-signed-certs/).
[^5]: [Teleport — Référence de la commande `tctl`](https://goteleport.com/docs/reference/cli/tctl/).
[^6]: [Teleport v18.11.10 — Définitions des rôles prédéfinis](https://github.com/gravitational/teleport/blob/v18.11.10/lib/services/presets.go) et [guide de prise en main des contrôles d’accès](https://goteleport.com/docs/get-started/access/).
[^7]: [Teleport — Déploiement Community et inscription du compte administrateur](https://goteleport.com/docs/get-started/deploy-community/).
[^8]: [Teleport — Contrôle d’accès des bureaux Windows](https://goteleport.com/docs/enroll-resources/desktop-access/rbac/).
