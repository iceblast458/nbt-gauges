# NBT Sport Displays — jauges moteur style NBT Evo sur HU_NBT (iDrive 4)

> **État : conception.** Aucun code compilé, rien d'installé sur le NBT.
> Ce document fige l'objectif, l'existant, l'architecture retenue et les étapes.

## Objectif

Afficher des **jauges moteur en direct** dans l'iDrive du HU_NBT d'origine
(BMW F10, QNX 6.5.0 x86, iDrive 4), dans l'esprit des **Sport Displays du NBT
Evo** (ID5/ID6) : cadrans couple / puissance, pression de suralimentation,
températures d'eau et d'huile, etc. — sans téléphone, sans boîtier externe,
sans écran supplémentaire.

Le véhicule cible : F10 535i xDrive, moteur **N55B30 (MEVD17.2)**, HU_NBT avec
SSH root déjà déverrouillé et modules myNBT (Android Auto / CarPlay) installés,
`REMOTE_HMI` et `TERMINAL_UI` codés.

## À lire avant de coder : ce qui existe déjà

### myNBT – iDrive 4 Apps (Kammelleon) — v1.2.0 du 16/12/2026

Le cadre qui permet déjà de faire tourner des pages natives sur le NBT Classic :
<https://github.com/Kammelleon/myNBT-iD4-Apps>

| App | Menu | Ce qu'elle affiche | Données |
|---|---|---|---|
| **Performance** (`boost-sport`) | Vehicle information > Performance | Régime moteur, vitesse, couple signé, température d'eau, température d'huile | CDS iDrive ; secours DME N55 désactivé par défaut |
| **Boost and torque** | Vehicle information > Boost | Deux cadrans : pression de suralimentation (bar) et couple (Nm) | Couple via CDS ; boost via DME (DID 4205 + 4201, N55 uniquement) |
| **G-Force** | Vehicle information > G-Force | G latéraux/longitudinaux, accélérateur, volant, frein | CDS |
| **Acceleration Timer** | Vehicle information > Acceleration | 0–100, 100–200, 80–120 km/h | CDS |
| **Trip and Fuel** | Vehicle information > Trip and Fuel | Consommation, autonomie, réservoir, températures, batterie | CDS |
| **Android Auto / CarPlay** | — | Miroir du téléphone | USB |

Conséquence : **les jauges demandées existent déjà** en grande partie. Avant
d'écrire une ligne de code, la première étape est de vérifier si cette version
(v1.2.0) installée via le **myNBT Apps Manager** suffit.

> L'installeur présent dans `carplay\NBT-AndroidAuto-Installer-2026.12.14.48-be19f03d.exe`
> date du 14/12/2026, soit **avant** myNBT-iD4-Apps v1.2.0 (16/12/2026). Une
> mise à jour du Manager et l'installation des pages Performance / Boost and
> torque sont à considérer en priorité.

### Écosystème NBT Evo (inspiration, non compatible NBT Classic)

- <https://github.com/MGD4096/NBTEVO_GAUGE_APP> — app native NBT Evo ID5/ID6 et EntryNav2.
- <https://github.com/FreZZZeR/nbtevo-id6-apps> — jauges (boost/power/torque) et xDrive sur ID6.
- <https://github.com/walnut-engineering/nbt-evo-homebrew> — apps QNX natives NBT Evo (ID5).
- <https://github.com/DAviS0d/BMW-NBT-Emulator> — émulateur du NBT Classic (utile pour les essais).

Ces projets ciblent l'architecture NBT Evo (HMI différente) : **ne s'installent
pas** sur NBT Classic. Ils servent uniquement de référence de rendu.

## Ce que ce projet apporte en plus

Si l'existant suffit pour « avoir des jauges », ce projet vise le **delta**
« comme sur NBT Evo » :

- deux **cadrans ronds** façon Sport Displays (couleur orange/rouge) au lieu de
  barres, avec aiguille et valeur numérique ;
- **puissance moteur calculée** à partir du couple et du régime
  (`P = C × n × 2π/60`), affichée en ch et/ou kW ;
- pression de suralimentation réelle et température d'huile regroupées sur la
  page ;
- graphismes générés par le projet (aucune image BMW reprise) ;
- lecture seule côté véhicule : CDS uniquement, et au plus `22` (ReadDataByIdentifier)
  pour les DIDs N55 si le lecteur de boost est activé.

Le détail des écrans reste à valider avec le propriétaire (voir
« Décisions à prendre »).

## Architecture (celle du cadre myNBT)

| Partie | Où elle tourne | Rôle |
|---|---|---|
| **Page** | dans iDrive (`HmiMain3D`), bibliothèque partagée `.so` | enregistre une page auprès du HMI, s'abonne au CDS, met à jour les modèles (images/textes) pendant qu'elle a le focus |
| **Reader** (optionnel) | processus séparé sur l'unité | lit les valeurs absentes du CDS (boost) via le tunnel diagnostic MOST, et écrit de petits enregistrements dans `/fs/ram3` |
| **Images / textes** | générés sur PC au build (Python + Pillow) | `layout`, cadrans, textes dans les langues iDrive |
| **Installer** | dans myNBT Apps Manager (Windows, SSH) | copie les fichiers, arme la garde de démarrage |

Contraintes du cadre à respecter : cadre d'images/IDs, **startup guard** (une
page qui ne survit pas 2 minutes est désactivée au démarrage suivant),
`disable_aacp.txt` sur clé USB pour désactiver, pas de fenêtre WAL, aucun
changement de routage caméra/système, mode split screen à gérer.

## Données disponibles sur cette voiture

| Grandeur | CDS iDrive | DID DME N55 (MEVD17.2) | Remarque |
|---|---|---|---|
| Régime moteur | `engine.RPMSpeed` | `4807` | DID à vérifier sur le DME installé |
| Vitesse route | `driving.speedActual` | `4AB1` | DID à vérifier |
| Couple moteur | `engine.torque` | — | signé (Nm) |
| Température eau | `engine.temperature.engine` | `4300` | |
| Température huile | `engine.temperature.oil` | `4402` | |
| Pression avant papillon | — | `4205` | suralimentation ; échelle `0.078125 hPa/unité` |
| Pression ambiante | — | `4201` | échelle `0.0390625 hPa/unité` |

Formules : `P(kW) = C(Nm) × n(tr/min) × 2π/60 / 1000` ; `P(ch) = P(kW) × 1.35962` ;
`boost(mbar) = ((2 × live − ambient) × 10) / 256` (formule du lecteur myNBT).

Sources : `apps/boost-sport/README.md` et `apps/boost-and-torque/README.md` de
myNBT-iD4-Apps ; référence DME : <https://emdzej.github.io/ediabasx-docs-sgbd/sgbd/mevd172/> ;
CDS : <https://bimmergestalt.github.io/BMWConnectedAnalysis/cds/>.

## Prérequis (bloquants aujourd'hui)

- [ ] **QNX SDP 6.5.0 x86 sous licence** (demande en cours) — sans `qcc`/`ntox86-g++`, pas de compilation.
- [ ] **Bibliothèques HMI de l'unité** : `libAppFramework.A.so` et `libCoreFramework.A.so` copiées depuis **ton** NBT dans `local/hmi-libs/` (jamais publiées).
- [ ] **Python 3 + Pillow** et **Node.js 24** sur le PC (absents actuellement).
- [ ] NBT : `REMOTE_HMI` + `TERMINAL_UI` codés (a priori déjà fait pour Android Auto), SSH root, câble ENET, contact mis.
- [ ] Optionnel : QEMU (`qemu-system-i386`) pour les tests QNX sans la voiture.

## Feuille de route

- [ ] **M0 — Vérifier l'existant.** Installer/mettre à jour myNBT Apps Manager
  v1.2.0, installer **Performance** et **Boost and torque**, vérifier que les
  jauges s'affichent et que les valeurs sont cohérentes véhicule à l'arrêt.
  Décider ensuite si une page propre reste utile.
- [ ] **M1 — Spécifier la page.** Maquette 1024×374 (et mode split screen) :
  cadrans, échelles, couleurs, valeurs, comportement quand une donnée manque
  (`--`, aiguille à zéro, expiration 2 s).
- [ ] **M2 — Outillage.** SDK QNX + Python/Pillow + Node 24 ; extraire les
  bibliothèques HMI du NBT par SSH (copie seule, rien d'écrit sur l'unité).
- [ ] **M3 — Page pilotée par CDS seule.** Régime, vitesse, couple, températures
  d'eau et d'huile ; construite sur le modèle `apps/boost-sport` ; essai QEMU.
- [ ] **M4 — Boost et puissance (optionnel).** Lecteur MOST (patron
  `apps/boost-and-torque`) pour `4205`/`4201` ; calcul de la puissance ;
  vérification des DIDs sur le N55.
- [ ] **M5 — Installation et validation voiture.** Via Apps Manager, véhicule à
  l'arrêt, logs exportés, garde de démarrage vérifiée, retour iDrive (BACK/MENU)
  et split screen contrôlés.

## Sécurité et limites

- Installation, mise à jour et essais **véhicule à l'arrêt**, alimentation stable.
- Aucun service d'écriture : le reader n'envoie que `22` (lecture DID) ; aucune
  routine, aucun codage, aucune écriture DME.
- Risques connus du cadre myNBT : redémarrages inattendus, perte temporaire de
  fonctions (caméra, PDC), unité à récupérer en atelier en cas de problème.
  La garde de démarrage limite les boucles de boot mais ne protège pas d'un
  crash avant son exécution.
- Page expérimentale, sans alarme de surchauffe indépendante ; les seuils
  affichés sont des repères, pas une homologation.
- Ne pas manipuler l'écran en conduite.

## Licences et attribution

Le cadre myNBT-iD4-Apps est sous **GPL-3.0 avec clause d'attribution** ; le
client MOST/DSI (NBT-AAD) est sous **PolyForm Noncommercial 1.0.0**. En
conséquence, ce projet reste **personnel et non commercial** et, s'il réutilise
du code du cadre, doit conserver :

```
Based on myNBT-iD4-Apps by Kamil Bugla (Kammelleon), https://github.com/Kammelleon
```

```
Required Notice: Copyright (c) 2026 nanaisu - NBT-AAD (https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)
```

Ce dépôt ne contient ni binaire BMW, ni bibliothèque HMI extraite d'une unité,
ni image BMW.

## Décisions à prendre

1. Se contenter de **Performance + Boost and torque** (M0) ou développer la
   page « Sport Displays » (M1–M5) ?
2. Contenu exact des écrans : cadrans ronds ou barres ? puissance en ch ou kW ?
   afficher aussi la pression de suralimentation ?
3. Licence du nouveau code : GPL-3.0 comme le cadre, ou autre ?

## Références

- myNBT – iDrive 4 Apps : <https://github.com/Kammelleon/myNBT-iD4-Apps>
- valinet/nbt-aacp (Android Auto / CarPlay NBT) : <https://github.com/valinet/nbt-aacp>
- NBT-AAD (client MOST) : <https://github.com/Sq00ky/Supra-iDrive6-Android-Auto>
- NBTEVO_GAUGE_APP : <https://github.com/MGD4096/NBTEVO_GAUGE_APP>
- nbtevo-id6-apps : <https://github.com/FreZZZeR/nbtevo-id6-apps>
- BMW-NBT-Emulator : <https://github.com/DAviS0d/BMW-NBT-Emulator>
