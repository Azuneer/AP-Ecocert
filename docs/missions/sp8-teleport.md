# SP8 · Accès et audit avec Teleport

> **Date** : Novembre et décembre 2026

## Du navigateur au serveur

Le navigateur communique en HTTPS avec le proxy Teleport. Le service d’authentification associe le compte à ses rôles. Ces rôles déterminent les ressources visibles et les comptes système utilisables. Le compte du portail et celui de la session sur le serveur ont donc des fonctions distinctes.

1. [Déployer le bastion et configurer le filtrage](sp8-teleport-mission1.md)
2. [Attribuer les rôles et inscrire le second facteur](sp8-teleport-mission2.md)
3. [Raccorder les serveurs et tester les accès](sp8-teleport-mission3.md)
4. [Contrôler les droits et relire les sessions](sp8-teleport-mission4.md)

## Contrôles de l’auditeur

Pour chaque parcours, nous avons ouvert la session, affiché un repère distinctif et fermé la connexion. Le compte d’audit permet de rapprocher les événements de début et de fin de l’enregistrement correspondant. La relecture confirme que le contenu de la session est exploitable.

| Parcours | Accès utilisé | Repère retrouvé à la relecture |
| --- | --- | --- |
| A1 · Linux | SSH sur SRVANSIBLE | SP8-M4-SSH-A1 à 00:24 |
| A2 · Windows | RDP sur SRVWIN-TELEPORT | SP8-M4-RDP-A2 à 00:53 |
| A3 · Windows | OpenSSH sans agent Teleport | SP8-SSH-WINDOWS à 00:15 |

Les profils Linux et Windows présentent des listes de ressources distinctes. Les captures N1 et N2 documentent ces contrôles de visibilité. Une ressource masquée dans le portail ne prouve pas à elle seule que tous les accès directs sont bloqués.
