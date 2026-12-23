<img width="1774" height="887" alt="Interstice" src="https://github.com/user-attachments/assets/c1e2d7f1-9132-4288-aa88-393d0d0a632c" />

# Interstice

**English** | [Français](#français)

**A grimdark real-time strategy game for the New Nintendo 3DS XL** (homebrew, unofficial). Factory-style production chains without conveyor belts, three very different factions, 80 units per side, 3D battlefield on the top screen and a full command interface on the touch screen.

> 🎮 **Developed and tested on a real New 3DS XL.** The game is optimized for the New 3DS family (804 MHz mode, second CPU core).
>
> **Old 3DS / 2DS**: the game runs (adapted controls, no second core needed), but performance has not been measured yet and is not guaranteed. If you try it, please [tell me how it goes](../../issues/new/choose)!

> ⚠️ **Mature content**: the game shows blood, dismembered bodies and brutal deaths.

🎬 **[Watch the official trailer](https://youtu.be/AuUbGISBpJ0)**

![Home screen](screenshots/02-home-humans.png)

## Current version: v0.2.0

- **Skirmish against the AI**: three factions, 5 maps (2 of them for three players), four difficulty levels, English and French.
- **Humans**: trenches, a classic industrial chain, the Reliquary.
- **Vel Kethra**: machines, mobile buildings (pack up / deploy), unit fusion.
- **The Cloven Seal** (new): an unstable pact between angels and demons, an economy without electricity.
- Flying units, playable tutorial, battle report, save and load, in-game manual (Help), original music, concept art gallery.
- Coming later: a fourth faction (Hl'aasth), campaigns, local multiplayer.

## Install

**Requirements**: a console with custom firmware (New 3DS family recommended), the [FBI](https://github.com/Steveice10/FBI) installer, and the DSP firmware dump (`sdmc:/3ds/dspfirm.cdc`) for sound.

1. Download `interstice.cia` from the [latest release](../../releases/latest).
2. Copy it to your SD card (for example in `/cias/`), open FBI → *SD* → the file → *Install*.
   Or, in FBI, choose *Remote Install* → *Scan QR code* and scan this code (it always downloads the latest version, about 100 MB):

   ![FBI QR code](qr-fbi.png)
3. Launch **Interstice** from the HOME Menu. A `.3dsx` is also provided for the Homebrew Launcher.

## Controls

| Button | Action |
|---|---|
| C-Stick | move the cursor |
| L | select (hold and drag: box; twice: all units of that type) |
| R | order depending on the target |
| ZL + R | attack-move |
| ZR + R | patrol |
| D-pad down + R | queue the order |
| A / B / X / Y | abilities |
| D-pad up + A/B/X/Y | control groups |
| Circle Pad | scroll the map |
| SELECT + Circle Pad up/down | zoom |
| START | pause menu |

**Old 3DS / 2DS**: the Circle Pad moves the cursor (push it against a screen edge, or use the minimap, to scroll) and SELECT + R replaces ZL + R.

Keys can be changed in Options > Controls. Everything else is explained in the in-game manual (Help) and with tooltips on the touch screen.

## Screenshots

| | |
|---|---|
| ![Humans, construction menu](screenshots/04-humans-construction-menu.png) | ![Vel Kethra, construction menu](screenshots/09-vel-kethra-construction-menu.png) |
| ![Humans, consecrated trenches](screenshots/06-humans-consecrated-trenches.png) | ![Vel Kethra, forge production](screenshots/10-vel-kethra-forge-production.png) |

## Feedback

- Bug or crash: open an [issue](../../issues/new/choose) (attach the log from `sdmc:/3ds/interstice/logs/` if you can).
- Quick anonymous feedback (2 minutes, no account): [feedback form](https://tally.so/r/7XKBJz).
- Ideas and impressions: [Discussions](../../discussions) or an issue "Feedback".

## License

Free, non-commercial, unofficial homebrew game, released under [**CC BY-NC-ND 4.0**](LICENSE): you may share the unmodified game with credit, but not sell it or distribute modified versions. This repository contains the releases only; the source code is closed.

By **gReeD034**. Made with the help of AI tools (Claude, ChatGPT, Meshy, Stable Audio). Third-party credits: [CREDITS.md](CREDITS.md); library licences: [LICENCES-TIERS.md](LICENCES-TIERS.md). Not affiliated with or endorsed by Nintendo or any other company.

---

# Français

[English](#interstice) | **Français**

**Un jeu de stratégie en temps réel grimdark pour New Nintendo 3DS XL** (homebrew, non officiel). Chaînes de production façon usine sans tapis roulants, trois factions très différentes, 80 unités par camp, bataille en 3D sur l'écran du haut et interface de commandement complète sur l'écran tactile.

> 🎮 **Développé et testé sur une vraie New 3DS XL.** Le jeu est optimisé pour la famille New 3DS (mode 804 MHz, second cœur).
>
> **Old 3DS / 2DS** : le jeu se lance (commandes adaptées, second cœur non indispensable), mais les performances n'ont pas encore été mesurées et ne sont pas garanties. Si vous l'essayez, [dites-moi ce que ça donne](../../issues/new/choose) !

> ⚠️ **Contenu pour adultes** : le jeu montre du sang, des corps démembrés et des morts brutales.

🎬 **[Voir la bande-annonce](https://youtu.be/AuUbGISBpJ0)**

## Version actuelle : v0.2.0

- **Escarmouche contre l'IA** : trois factions, 5 cartes (dont 2 à trois joueurs), quatre niveaux de difficulté, en anglais et en français.
- **Humains** : tranchées, chaîne industrielle classique, Reliquaire.
- **Vel Kethra** : machines, bâtiments mobiles (repli / déploiement), fusion d'unités.
- **Le Sceau Fendu** (nouveau) : un pacte instable entre anges et démons, une économie sans électricité.
- Unités volantes, tutoriel jouable, rapport de bataille, sauvegarde et chargement, notice dans le jeu (Aide), musiques originales, galerie des concept arts.
- À venir : une quatrième faction (Hl'aasth), des campagnes, le multijoueur local.

## Installation

**Il faut** : une console avec custom firmware (famille New 3DS conseillée), l'installateur [FBI](https://github.com/Steveice10/FBI) et le fichier `sdmc:/3ds/dspfirm.cdc` (extrait de la console) pour le son.

1. Téléchargez `interstice.cia` depuis la [dernière version](../../releases/latest).
2. Copiez-le sur la carte SD (par exemple dans `/cias/`), puis ouvrez FBI → *SD* → le fichier → *Install*.
   Ou bien, dans FBI, choisissez *Remote Install* → *Scan QR code* et scannez ce code (il télécharge toujours la dernière version, environ 100 Mo) :

   ![QR code FBI](qr-fbi.png)
3. Lancez **Interstice** depuis le menu HOME. Un `.3dsx` est aussi fourni pour le Homebrew Launcher.

## Commandes

| Bouton | Action |
|---|---|
| Stick C | déplacer le curseur |
| L | sélectionner (maintenir et glisser : rectangle ; deux fois : toutes les unités de ce type) |
| R | ordre selon la cible |
| ZL + R | avance offensive |
| ZR + R | patrouille |
| Croix bas + R | ajouter l'ordre à la file |
| A / B / X / Y | capacités |
| Croix haut + A/B/X/Y | groupes de contrôle |
| Stick | faire défiler la carte |
| SELECT + stick haut/bas | zoom |
| START | menu pause |

**Old 3DS / 2DS** : le stick déplace le curseur (poussez-le contre un bord de l'écran, ou utilisez la mini-carte, pour défiler) et SELECT + R remplace ZL + R.

Les touches se changent dans Options > Commandes. Le reste est expliqué dans la notice du jeu (Aide) et par les infobulles de l'écran tactile.

Les captures d'écran sont [plus haut](#screenshots).

## Avis

- Bug ou plantage : ouvrez une [issue](../../issues/new/choose) (avec le journal de `sdmc:/3ds/interstice/logs/` si possible).
- Avis rapide et anonyme (2 minutes, sans compte) : [formulaire](https://tally.so/r/7XKBJz).
- Idées et impressions : [Discussions](../../discussions) ou une issue « Feedback ».

## Licence

Jeu homebrew gratuit, non commercial et non officiel, sous licence [**CC BY-NC-ND 4.0**](LICENSE) : partage libre sans modification et avec mention de l'auteur, ni vente ni version modifiée. Ce dépôt ne contient que les releases ; le code est fermé.

Par **gReeD034**. Réalisé avec l'aide d'outils d'IA (Claude, ChatGPT, Meshy, Stable Audio). Crédits des tiers : [CREDITS.md](CREDITS.md) ; licences des bibliothèques : [LICENCES-TIERS.md](LICENCES-TIERS.md). Sans lien avec Nintendo ni aucune autre société, et non approuvé par eux.
