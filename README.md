# Settings Hub

![Aperçu de Settings Hub](modio/image.png)

Écran de réglages commun aux mods de Cyberpunk 2077, sur PC et consoles.

> Version 1.0 disponible sur [GitHub](https://github.com/jrmbbch/Cyberpunk2077.SettingsHub/releases). Le mod n'est pas encore publié sur mod.io.

## Fonctionnalités

- Ajoute « Paramètres des mods » au menu pause, juste sous « Paramètres »
- Affiche un onglet par mod compatible, avec des Oui/Non, des curseurs et des listes de choix
- Règle les raccourcis comme l'onglet « Raccourcis clavier » du jeu, avec l'icône de la touche ou du bouton
- Grise les réglages qui dépendent d'une option désactivée
- Remet les réglages de l'onglet affiché à leurs valeurs par défaut
- Suit la langue du jeu, dans ses 19 langues de texte

L'entrée n'apparaît que si au moins un mod compatible est installé.

## Mods compatibles

Settings Hub affiche les mods qui suivent le format d'échange `EASYMS1` d'[EasyModSettings](https://github.com/Avi6481/EasyModSettings) (Avi, licence MIT). Les boutons, les confirmations, les sous-menus et les textes d'information prévus par ce format ne sont pas encore affichés.

### Raccourcis

Un réglage `choice` devient un raccourci si sa ligne se termine par un champ de plus, après la dépendance : le nom de touche du jeu correspondant à chaque choix, séparé par `;`, et `-` pour « sans touche ».

    choice|monmod.touche|Touche|Description|Désactivé;1;2|1|-|-;IK_1;IK_2

- Seules les touches de cette liste sont acceptées.
- Si le premier choix est `-`, choisir de nouveau la touche actuelle désactive le raccourci, et une touche prise à un autre raccourci du même mod laisse ce dernier sans touche.
- Sans ce champ, le réglage reste une liste ordinaire.

## Effet sur les sauvegardes

Settings Hub n'enregistre rien : chaque mod conserve ses propres réglages. Il peut être retiré à tout moment.

## Plateformes visées

PC, Mac, PlayStation 5, Xbox Series X|S et Nintendo Switch 2, par mod.io, avec Cyberpunk 2077 2.5 ou plus récent.

## Prérequis

Aucun autre mod n'est nécessaire.

## Licence

[MIT](LICENSE). Mod non officiel, sans lien avec CD PROJEKT RED.
