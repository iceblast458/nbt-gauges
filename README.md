# NBT Gauges — tableau de bord de jauges personnalisable sur HU_NBT (iDrive 4)

> **État : conception.** Aucun code compilé, rien d'installé sur le NBT.
> Ce document fige l'objectif, l'existant, l'architecture et les étapes.

## Objectif

Afficher sur l'écran iDrive du HU_NBT d'origine (BMW F10, QNX 6.5.0 x86)
une **grille de cartes-jauges en direct**, comme une application de télémétrie
OBD : chaque carte montre une mesure précise du moteur, et l'ensemble est
**personnalisable** (quelles mesures, leurs plages, leurs seuils, leurs unités,
leur ordre).

Référence visuelle (capture fournie par le propriétaire) : grille **5 colonnes
× 2 lignes**, cartes sombres à bord fin, avec pour chaque carte :

- une **icône** et le **nom** de la mesure en haut ;
- la **valeur numérique précise** en grand, avec son **unité** ;
- un **mini-cadran semi-circulaire** en bas : graduations, aiguille, zone rouge ;
- `--` quand la donnée est absente ou périmée.

Exemples de la capture : Boost 1.3 bar · Engine load 47.0 % · Engine RPM
1321 rpm · Intake air −12.3 °C · Trans temp -- · Rail pressure 375 bar ·
Air flow 18.0 g/s · Coolant 89.6 °C · Manifold abs. 1.0 bar.

Différence avec la première ébauche (grands cadrans style NBT Evo, abandonnée) :
pas de grands cadrans, mais **beaucoup de petites jauges configurables** avec
des valeurs exactes.

## Ce qui existe déjà (myNBT – iDrive 4 Apps, Kammelleon, v1.2.0)

Le cadre qui fait tourner des pages natives sur le NBT Classic :
<https://github.com/Kammelleon/myNBT-iD4-Apps>

| App | Ce qu'elle affiche | Format |
|---|---|---|
| Performance | régime, vitesse, couple, temp. eau, temp. huile | barres |
| Boost and torque | boost (DME N55), couple | 2 cadrans ronds |
| G-Force | g latéraux/longitudinaux, volant, frein, gaz | cadran |
| Acceleration Timer | 0–100, 100–200, 80–120 km/h | chrono |
| Trip and Fuel | conso, autonomie, réservoir, températures, batterie | liste |

Ces apps ne sont **pas personnalisables** (ordre, plages, seuils, choix des
mesures) et ne couvrent pas les mesures de la capture (charge moteur, temp.
d'admission, débit d'air, pression rail, temp. de boîte, pression collecteur).
Le projet garde donc sa raison d'être : une **grille configurable** de mesures
précises.

## Principe d'une carte

| Élément | Règle |
|---|---|
| Valeur | numérique avec `decimales` du profil (0 à 2) ; jamais arrondie à l'unité de l'aiguille |
| Absence | `--`, aiguille au repos, zone rouge non affichée |
| Péremption | au-delà du délai du profil (défaut 2 s), la valeur est considérée absente |
| Aiguille | position = `(valeur − min) / (max − min)`, bornée à [min, max] |
| Zone rouge | à partir de `zone_rouge` (repère d'affichage, pas une alarme homologuée) |
| Unité | imposée par la mesure, ou surchargée par le profil (`bar`/`psi`, `°C`/`°F`) |
| Rafraîchissement | `rafraichissement_ms` du profil (défaut 200 ms, 100–1000) |

## Personnalisation (profil)

Le profil est un fichier JSON déposé avec l'app (puis, en v2, éditable depuis
l'écran avec la molette iDrive). Exemple complet : [`profils/n55-sport.json`](profils/n55-sport.json).

```json
{
  "nom": "N55 - tableau de bord",
  "rafraichissement_ms": 200,
  "tiles": [
    { "id": "boost", "libelle": "Boost", "unite": "bar",
      "source": "dme:4205+4201", "min": 0, "max": 2.0,
      "zone_rouge": 1.8, "decimales": 2 }
  ]
}
```

Champs par carte : `id` (mesure du catalogue), `libelle` (affiché, traduisible),
`unite`, `source`, `min`, `max`, `zone_rouge`, `decimales`, et en option une
icône dédiée. Ordre des cartes = ordre du tableau ; 10 cartes maximum
(5 × 2) en plein écran ; en mode **split screen** iDrive, la page n'occupe que
la moitié gauche : le profil doit prévoir 5 cartes max (ou le cadre adapte).

## Sources de données

Quatre voies, de la plus simple à la plus lourde. Elles peuvent se mélanger
dans un même profil.

### 1. CDS iDrive (aucun lecteur à écrire)

Valeurs déjà présentes dans l'unité, lues par abonnement depuis la page.

| Mesure | Propriété CDS | Statut |
|---|---|---|
| Régime moteur | `engine.RPMSpeed` | confirmé (myNBT) |
| Vitesse route | `driving.speedActual` | confirmé (myNBT) |
| Couple moteur | `engine.torque` | confirmé (myNBT) |
| Temp. eau | `engine.temperature.engine` | confirmé (myNBT) |
| Temp. huile | `engine.temperature.oil` | confirmé (myNBT) |

### 2. OBD-II Mode 01 (`01 <PID>`) — validé le 20/12/2026

Les mesures de la capture correspondent à des PID OBD standards. Testé sur la
voiture (contact mis, moteur arrêté) : le DME `0x12` répond à toutes les
requêtes `01 xx` via le ZGW en HSFZ. Détail et valeurs :
[`docs/test-dme-2026-12-20.md`](docs/test-dme-2026-12-20.md).

| Mesure | PID OBD | Unité OBD |
|---|---|---|
| Charge moteur | `04` | % |
| Température d'eau | `05` | °C |
| Pression collecteur (MAP) | `0B` | kPa |
| Régime moteur | `0C` | tr/min (×0,25) |
| Température d'admission | `0F` | °C |
| Débit d'air (MAF) | `10` | g/s |
| Pression rail (GDI/diesel) | `23` | kPa (×10) |
| Pression barométrique | `33` | kPa |
| Température ambiante | `46` | °C |
| Température d'huile | `5C` | °C |

PID supplémentaires supportés sur ce DME : `01`, `03`, `06`, `07`, `0D`, `0E`,
`11`, `13`, `15`, `1C`, `1F`, `21`, `2E`, `2F`, `30`, `31`, `34`, `3C`, `41`–`47`,
`49`, `4A`, `4C`, `51`, `5C`. Non supportés : `5E` (débit carburant) et aucun
PID au-delà de `68`.

**Moteur tournant (ralenti, 20/12/2026)** : valeurs vivantes et cohérentes —
régime 660–662 tr/min, charge 14,9–15,7 %, charge absolue 24,3 %, MAP 93–94 kPa,
baro 98 kPa, admission 51 °C, débit d'air 5,1–5,4 g/s, rail 88,8–89,2 bar,
eau 96–97 °C, huile 94–98 °C, tension 14,38 V, avance −3°, STFT +3,1 %,
LTFT +8,6 %.

Reste à vérifier : les valeurs **en roulant** (boost > 0 sous charge).

### 3. DIDs BMW N55 (MEVD17.2) via UDS `22` — partiellement connu

| Mesure | DID | Statut |
|---|---|---|
| Pression avant papillon | `4205` (échelle 0,078125 hPa/unité) | utilisé par myNBT (N55) |
| Pression ambiante | `4201` (échelle 0,0390625 hPa/unité) | utilisé par myNBT (N55) |
| Régime moteur | `4807` | confirmé : même brut que l'OBD `0C`, × 0,25 → 662 tr/min |
| Vitesse route | `4AB1` | répond (0 à l'arrêt) ; échelle à confirmer en roulant |
| Température d'eau | `4300` | confirmé : × 0,75 − 48 → 96 °C (cohérent OBD `05`) |
| Température d'huile | `4402` | confirmé : × 0,75 − 48 → 95,25 °C (cohérent OBD `5C`) |
| Charge, admission, débit d'air, rail | — | couverts par OBD Mode 01 ci-dessus (pas de DID nécessaire) |
| Température de boîte | — | couverte par l'EGS `0x18`, DID **`DA12`** (voir ci-dessous) |

### 4. EGS `0x18` — température de boîte (validé le 20/12/2026, moteur tournant)

- `22 F190` → VIN (EGS joignable à l'adresse `0x18`).
- **`22 DA12`** → 2 octets big-endian, **`valeur − 48` °C** : `00 65` = 53 °C
  puis `00 66` = 54 °C, en lente montée → mesure vivante et échelle confirmée.
- `DA10` → `00 00` ; `DA11`, `DA13`, `1001`, `1002` → refus `7F 22 31`.

### 5. Accès depuis le HU_NBT (validé le 20/12/2026, moteur tournant)

- **HSFZ NBT → ZGW** (`169.254.68.87:6801`) : validé. La connexion TCP est
  ouverte par le NBT (tunnel SSH `direct-tcpip` vers le ZGW), puis le client
  UDS du PC traverse le tunnel : DME `0C` = 660 tr/min, `0B` = 94 kPa,
  `05` = 96 °C, `5C` = 99 °C ; EGS `22 DA12` = **58 °C**. Aucun outil réseau
  brut n'est installé sur l'unité (`nc`, `curl`, `python` absents).
- **Tunnel diagnostic MOST** : validé avec `nbt_boost --verbose --once` (lecteur
  de l'app Boost and torque, payload myNBT Apps Manager 1.2.0) copié
  temporairement dans `/fs/ram3` puis exécuté sur le NBT : clé `06F0`, lien
  MOST up, DME `4201` = 991,41 hPa (79 ms), `4205` = 990,70 hPa (96 ms),
  `exit=0`. Fichier et verrou RAM supprimés après le test, aucune app installée.
- Détail : [`docs/test-dme-2026-12-20.md`](docs/test-dme-2026-12-20.md) §4.

`Boost = MAP − pression atmosphérique` ; `boost(mbar) = ((2 × live − ambient) × 10) / 256`
(formule du lecteur myNBT) reste valable pour la carte Boost si l'on garde les
DIDs.

La température de boîte (`Trans temp`) ne vient pas du DME mais de l'EGS
(`22 DA12`), confirmée moteur tournant à 53–54 °C.

## Architecture dans le cadre myNBT

| Partie | Où elle tourne | Rôle |
|---|---|---|
| **Page** | dans iDrive (`HmiMain3D`), bibliothèque partagée `.so` | grille de cartes, abonnement CDS, modèles d'images/textes, aiguilles |
| **Reader** | processus séparé sur l'unité | lit ce que le CDS n'a pas (OBD Mode 01 ou DID `22`), écrit de petits enregistrements dans `/fs/ram3` |
| **Images / textes** | générés au build (Python + Pillow) | icônes, arcs gradués, textes iDrive, chiffres |
| **Profil** | fichier JSON livré avec l'app | choix et réglage des cartes |
| **Installer** | myNBT Apps Manager (Windows, SSH) | copie des fichiers, garde de démarrage |

Règles du cadre à respecter : pas de fenêtre WAL, pas de changement de routage
caméra/système, **garde de démarrage** (une page qui ne survit pas 2 minutes
après installation est désactivée au boot suivant), `disable_aacp.txt` sur clé
USB pour désactiver, valeurs rafraîchies uniquement quand la page a le focus.

## Prérequis (bloquants aujourd'hui)

- [ ] **QNX SDP 6.5.0 x86 sous licence** (demande en cours).
- [ ] `libAppFramework.A.so` et `libCoreFramework.A.so` copiées depuis **ton** NBT dans `local/hmi-libs/` (jamais publiées).
- [ ] **Python 3 + Pillow** et **Node.js 24** sur le PC (absents actuellement).
- [x] NBT : `REMOTE_HMI` + `TERMINAL_UI` codés, SSH root, câble ENET, contact
  mis ; accès HSFZ NBT → ZGW et tunnel MOST validés le 20/12/2026.
- [ ] Optionnel : QEMU (`qemu-system-i386`) pour les essais hors voiture.

## Feuille de route

- [ ] **M0 — Vérifier l'existant.** myNBT Apps Manager v1.2.0 + app Performance :
  point de comparaison et source de valeurs CDS de référence.
- [x] **M1 — Tester les sources.** Fait le 20/12/2026. Moteur arrêté puis
  tournant (ralenti) : OBD Mode 01 validé sur le DME `0x12` via le ZGW (toutes
  les cartes de la capture sauf Trans temp), DID `4205`, `4201`, `4300`, `4402`,
  `4807` confirmés, `4AB1` répond ; température de boîte confirmée sur l'EGS
  `0x18` (`22 DA12`, 53 → 54 °C). Accès depuis le NBT validé dans les deux
  voies : HSFZ NBT → ZGW (DME + EGS) et tunnel MOST (`nbt_boost --once`,
  DME `4205`/`4201`). Détail :
  [`docs/test-dme-2026-12-20.md`](docs/test-dme-2026-12-20.md).
  Reste : valeurs en roulant (`4AB1`, boost > 0).
- [ ] **M2 — Catalogue et profil.** Figer la liste des mesures disponibles sur
  cette voiture avec unité, échelle, min/max, seuil rouge ; écrire le schéma
  JSON et les profils.
- [ ] **M3 — Page grille (CDS seule).** Cartes de la capture disponibles via
  CDS, rendu des valeurs et aiguilles, `--` sur donnée absente, build QEMU.
- [ ] **M4 — Reader.** Voie validée : un lecteur QNX unique en HSFZ NBT → ZGW
  (`169.254.68.87:6801`) pour OBD Mode 01, DID `22` et EGS `22 DA12` ; le
  tunnel MOST (`nbt_boost`, patron `apps/boost-and-torque`) fonctionne aussi
  pour `4201`/`4205`. Lecture seule, un seul lecteur à la fois.
- [ ] **M5 — Installation et validation voiture.** Via Apps Manager, véhicule à
  l'arrêt, logs exportés, garde vérifiée, retour iDrive (BACK/MENU) et split
  screen contrôlés.

## Sécurité et limites

- Installation, mise à jour et essais **véhicule à l'arrêt**, alimentation stable.
- **Lecture seule** côté véhicule : CDS en lecture, et au plus `01 xx` / `22 xx`
  par le reader. Aucun service d'écriture, aucun codage, aucune routine.
- Risques connus du cadre : redémarrages inattendus, perte temporaire de
  fonctions (caméra, PDC), unité à récupérer en atelier en cas de problème.
- Les zones rouges sont des **repères d'affichage**, pas une alarme de
  surchauffe ni une homologation.
- Ne pas manipuler l'écran en conduite.

## Licences et attribution

Le cadre myNBT-iD4-Apps est sous **GPL-3.0 avec clause d'attribution** ; le
client MOST/DSI (NBT-AAD) est sous **PolyForm Noncommercial 1.0.0**. Ce projet
reste **personnel et non commercial** et, s'il réutilise du code du cadre, doit
conserver :

```
Based on myNBT-iD4-Apps by Kamil Bugla (Kammelleon), https://github.com/Kammelleon
```

```
Required Notice: Copyright (c) 2026 nanaisu - NBT-AAD (https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)
```

Ce dépôt ne contient ni binaire BMW, ni bibliothèque HMI extraite d'une unité,
ni image BMW.

## Références

- myNBT – iDrive 4 Apps : <https://github.com/Kammelleon/myNBT-iD4-Apps>
- valinet/nbt-aacp (Android Auto / CarPlay NBT) : <https://github.com/valinet/nbt-aacp>
- NBT-AAD (client MOST) : <https://github.com/Sq00ky/Supra-iDrive6-Android-Auto>
- Base DME MEVD17.2 : <https://emdzej.github.io/ediabasx-docs-sgbd/sgbd/mevd172/>
- CDS : <https://bimmergestalt.github.io/BMWConnectedAnalysis/cds/>
- BMW-NBT-Emulator : <https://github.com/DAviS0d/BMW-NBT-Emulator>
