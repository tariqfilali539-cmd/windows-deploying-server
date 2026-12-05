# windows-deploying-server
TP WDS : déploiement de Windows 10 par PXE avec Windows Deployment Services (Sysprep, capture d'image, client vierge, multicast)
# TP WDS – Déploiement de Windows 10 en réseau

Compte rendu de TP (OFPPT, IDOSR201) : mise en place de Windows Deployment Services sur Windows Server et déploiement de Windows 10 par PXE.

## Contenu
- Installation et configuration du rôle WDS
- Boot Image, Install Image (11 éditions) et Capture Image
- Préparation du Master avec Sysprep (OOBE + Generalize)
- Capture du Master en PXE
- Déploiement d'un client vierge (VM UEFI)
- Principe du multicast (Auto-Cast / Scheduled-Cast)

## Problème résolu
Client bloqué sur « Start PXE over IPv4 » → ajout des options DHCP 066 (`192.168.10.10`) et 067 (`boot\x64\wdsmgfw.efi`).

## Fichiers
- `Rapport_TP_WDS_Tariq_Filali.pdf` : rapport complet

**Auteur :** Tariq Filali
