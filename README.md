# Piscine SysAdmin — Day 02 : passerelle, DHCP et DNS

Construction d'un petit réseau privé Debian et d'une passerelle fournissant l'adressage, la résolution de noms et l'accès à Internet.

## Travail réalisé

- Création de deux VM : `vm-gateway`, sans bureau et avec deux interfaces, et `vm-client`, avec XFCE et une seule interface privée.
- Organisation du réseau interne VirtualBox `piscine-lan`, sur **192.168.42.0/24** ; passerelle statique **192.168.42.254**.
- Installation des outils de diagnostic réseau et configuration de **Kea DHCPv4**, avec une plage de **192.168.42.100 à 192.168.42.150**.
- Activation du routage IPv4 et du NAT avec **nftables** pour permettre au client de sortir sur Internet.
- Configuration de **BIND9** pour le domaine `epi42.lan`, avec l'enregistrement `gateway` et l'alias `dhcp`.
- Correction de la résolution DNS de la passerelle, puis sauvegarde des deux VM par snapshots.

## Vérifications et résultat

Bail DHCP reçu par le client, accès Internet via la passerelle et résolution DNS testés. L'autograder Epitech a validé **6/6 achievements**.

**Outils :** Debian · VirtualBox / VBoxManage · Bash · Kea DHCPv4 · BIND9 · nftables · tcpdump · nmap.

## À propos de ce dépôt

Les adresses indiquées appartiennent au réseau privé du laboratoire. Ce dépôt documente les configurations réalisées ; les VM, disques et secrets ne sont pas versionnés.

**Auteur :** Jean-Philippe Perrin.
