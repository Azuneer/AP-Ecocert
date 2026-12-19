# Missions

Vue d'ensemble des missions du projet AP-ECOCERT et des situations d’exploration.

## Planning

| Mission | Description | Livrable |
|---------|-------------|----------|
| **Mission 1** | Plan d'adressage VLSM | Nouveau plan d'adressage validé |
| **Mission 2** | AD + DHCP | Contrôleur de domaine + serveur DHCP opérationnels |
| **Mission 3** | GLPI + NAS | Serveur de tickets + sauvegardes en RAID 5 |
| **Mission 4** | Architecture réseau | Maquette Packet Tracer + mise en place physique |
| [SP3](sp3-ansible.md) | Automatisation sur Debian | Six playbooks et résultats sur le poste pilote |
| [SP8](sp8-teleport.md) | Bastion Teleport | Rôles, accès SSH et RDP, enregistrement et relecture |

---

<div class="grid cards" markdown>

- :material-map-marker-distance:{ .lg .middle } __Mission 1__

    ---

    Segmenter le réseau en VLSM avec une marge de 20%.

    [:octicons-arrow-right-24: Détail](mission1.md)

- :material-server:{ .lg .middle } __Mission 2__

    ---

    AD (Windows 2019) + DHCP (Debian).

    [:octicons-arrow-right-24: Détail](mission2.md)

- :material-clipboard-check-outline:{ .lg .middle } __Mission 3__

    ---

    GLPI (gestion d'incidents) + NAS (RAID 5).

    [:octicons-arrow-right-24: Détail](mission3.md)

- :material-router-network:{ .lg .middle } __Mission 4__

    ---

    Cisco 9200/2960 + Stormshield SN210 + WiFi Ubiquiti.

    [:octicons-arrow-right-24: Détail](mission4.md)  
    [Recette réseau](mission4-recette.md) · [Recette Wi-Fi](mission4-recette-wifi.md)


- :material-file-document-multiple:{ .lg .middle } __Toutes les productions du vault__

    ---

    Procédures, relevés de tests et documents techniques.

    [Consulter les productions](../ressources/productions.md)

- :material-cog-sync:{ .lg .middle } __SP3 — Automatisation avec Ansible__

    ---

    Configuration des postes Debian, SSH, applications, mises à jour et politique de mots de passe.

    [Compte rendu et recette](sp3-ansible.md) · [Fonctionnement](../documentation/adminsys/ansible.md) · [Playbooks expliqués](../documentation/adminsys/ansible-playbooks.md)


- :material-shield-key:{ .lg .middle } __SP8 — Bastion Teleport__

    ---

    [Architecture du bastion et résultats de l’audit](sp8-teleport.md)

    [Mission 1 : déploiement](sp8-teleport-mission1.md) · [Mission 2 : rôles](sp8-teleport-mission2.md)  
    [Mission 3 : ressources](sp8-teleport-mission3.md) · [Mission 4 : recette](sp8-teleport-mission4.md)

</div>
