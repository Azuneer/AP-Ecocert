# Mission 4 · Vérifications Wi-Fi

## Raccordement de la borne

La borne UniFi U6+ rejoint le commutateur de niveau 3 sur le port 3 via un injecteur PoE. La gestion de la borne et le contrôleur UniFi utilisent le VLAN natif 53. Le lien transporte aussi les VLAN des deux SSID.

| SSID | VLAN | Adressage attendu pour le client |
| --- | --- | --- |
| Wifi-Visiteurs | 81 | Bail dans 192.168.3.96/27 et passerelle 192.168.3.126 |
| Service-Technique | 71 | Bail dans 192.168.3.192/28 et passerelle 192.168.3.206 |

## Lecture de la recette

Dans le [relevé réseau](mission4-recette.md), les contrôles T-WF-01 à T-WF-12 portent sur le contrôleur, l’adoption, l’association et l’accès Internet. Les croix du relevé ne détaillent pas le résultat pour chaque client. Pour T-WF-13, le groupe signale l’absence de cloisonnement particulier. L’affectation à deux VLAN distincts ne suffit donc pas à établir l’isolation des flux.

- [Installation du contrôleur UniFi sous Linux](../documentation/reseau/controleur-unifi-linux.md)
- [Raccordement de la borne U6+](../documentation/reseau/unifi-u6plus.md)
