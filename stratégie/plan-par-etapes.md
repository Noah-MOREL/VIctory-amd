# Faire tourner le jeu étape par étape

But : partir du strict nécessaire pour que le jeu tourne, puis ajouter les
réglages **un groupe à la fois**, en mesurant à chaque fois. Si quelque chose
casse, on sait quel groupe l'a cassé.

Machine visée : RX 6600 (8 Go de VRAM). Les chiffres du README viennent d'une
RX 7900 XTX et ne s'appliquent pas tels quels.

## Règles

1. **Un seul changement par run.** Deux changements en même temps = on ne sait
   plus lequel a fait quoi.
2. **Même scène, même durée.** Par exemple : charger la même sauvegarde, rester
   immobile 1 minute, puis marcher 2 minutes au même endroit.
3. **Tout noter** dans le journal en bas de ce fichier, même les runs ratés.
4. Les écarts de moins de ~5 % sont du bruit (`docs/findings.md`).

## Avant la première étape

| Quoi | Commande / action | Pourquoi |
|---|---|---|
| Compiler la build de diagnostic | `cargo build --locked --profile diag -p victory --features diagnostics` | Toutes les mesures et les journaux en dépendent |
| `victory.toml` | Copier `victory.example.toml`, mettre tes chemins (hors du dépôt) | Sinon le jeu n'est pas trouvé |
| Traduire les shaders | `target\diag\victory.exe shaders <archives de shaders>` | Évite de traduire pendant le jeu |
| Préchauffer les pipelines | `target\diag\victory.exe warm --used` (après un premier run) | Évite les saccades de plus de 200 ms ; le cache dépend de ta carte et de ton pilote |
| Smart Access Memory | L'activer dans le BIOS (Resizable BAR) | Utile plus tard (tas `GPU_UPLOAD`) ; sans danger dès maintenant |
| Pilote AMD | Le plus récent | Les bugs de compilateur de shaders varient selon la version |

Lance tout depuis une fenêtre PowerShell **normale** (pas en administrateur),
**depuis la racine du dépôt** (c'est là que `victory.toml` est cherché).

## Comment lancer avec un contrôle total

`scripts\play.ps1` active d'office une quinzaine de réglages, et **il ne
transmet pas `--console`**, donc pas de Series S avec lui. Pour les étapes 1 et
2, on lance `victory.exe` directement :

```powershell
# 1. Effacer tous les réglages VICTORY_* sauf les chemins
$garder = 'VICTORY_CONFIG', 'VICTORY_GAME_DIR', 'VICTORY_CACHE_DIR', 'VICTORY_DATA_DIR'
Get-ChildItem Env:VICTORY_* | Where-Object { $_.Name -notin $garder } |
    ForEach-Object { Remove-Item "Env:$($_.Name)" }

# 2. Mettre les réglages de l'étape (voir plus bas)
$env:VICTORY_SHOW_AFTER = '1'
# ...

# 3. Lancer en profil Series S
target\diag\victory.exe run "<chemin de ton exe>" --execute --console series-s
```

Les réglages restent dans la fenêtre : refais l'étape 1 du bloc avant chaque
run pour repartir propre.

## Ce qu'on mesure à chaque run

| Quoi | Comment |
|---|---|
| Temps d'image (ms), fps | La ligne de fréquence d'images dans le journal ; le panneau `F3` en jeu |
| RAM | `VICTORY_MEMORY_CATEGORIES=1` (une ligne de catégories dans le journal) ; le gestionnaire des tâches |
| VRAM | La ligne mémoire du journal (« the card: … MB in use of a budget of … ») |
| Plantage | Le rapport de plantage (`module+rva`) ; `VICTORY_D3D12_DRED=light` dit dans quelle liste la carte s'est arrêtée |
| Stabilité | Durée sans plantage ni perte du device |

---

## Étape 0 : menus et vidéos

**But :** vérifier que le jeu démarre, que le son et l'affichage de base marchent.

Mêmes réglages que l'étape 1. Ne pas entrer dans le monde : rester dans les
menus, lancer une cinématique.

**Réussi si :** les menus répondent, le son est là, pas de plantage en 5 minutes.

---

## Étape 1 : le strict nécessaire (visuel ignoré)

**But :** une base stable. Le jeu peut être lent et moche ; il doit tourner,
se jouer et ne pas planter.

### Activé

| Réglage | Valeur | Pourquoi c'est essentiel |
|---|---|---|
| `--console series-s` | (argument de la commande) | Le profil Series X donne au jeu 10 Gio de mémoire graphique, plus que les 8 Go de la carte. Series S : 7,6 Gio en tout, sortie 1080p |
| `VICTORY_SHOW_AFTER` | `1` | Une texture ne s'affiche qu'après la fin de son envoi. Sans ça : perte du device toutes les ~15 minutes (`docs/findings.md`) |
| `VICTORY_D3D12_DRED` | `light` | Si la carte plante, on sait où. Coût négligeable |
| `VICTORY_MEMORY_CATEGORIES` | `1` | Mesure de la RAM par catégorie (mesure seulement) |
| `VICTORY_TEXTURE_BACK` | (ne rien mettre : actif par défaut) | Gameplay : la physique lit la texture de l'océan. Sans ça, les bateaux coulent |

### Désactivé (ne rien mettre)

| Réglage | Ce qu'on perd | Pourquoi on l'enlève ici |
|---|---|---|
| Ray tracing (`VICTORY_BVH_BUILDER`, `-RayTracing`) | Lumière indirecte, intérieurs noirs | Le plus lourd (40 à 50 ms de carte sur une 7900 XTX) et le plus buggé |
| `VICTORY_AMBIENT` | Intérieurs et ombres très sombres | Purement visuel |
| `VICTORY_PORT_*` (les 5 ports) | 5 à 10 ms par image | Encore en test, éteints par défaut |
| `VICTORY_THIN`, `VICTORY_JOIN_PARTS`, `VICTORY_UPLOAD_AHEAD` | Plusieurs ms par image | Optimisations récentes, ajoutées à l'étape 2 |
| `VICTORY_TEXTURE_STORE` | Rien de visible | Coûte ~8 ms par image |
| `VICTORY_FRAME_INTERVAL_MS` | Plus de 30 fps | Inutile tant qu'on est loin de 30 fps |
| `VICTORY_OUTPUT`, `VICTORY_RENDER_SCALE` | — | Ne concernent que le profil Series X |

Les réglages actifs par défaut dans le code (`VICTORY_RELAY` au niveau 2,
`VICTORY_WIDE_BACK`, `VICTORY_AMBIENT_SETTLE`) restent tels quels : ils font
partie de la base.

### Commande

```powershell
$garder = 'VICTORY_CONFIG', 'VICTORY_GAME_DIR', 'VICTORY_CACHE_DIR', 'VICTORY_DATA_DIR'
Get-ChildItem Env:VICTORY_* | Where-Object { $_.Name -notin $garder } |
    ForEach-Object { Remove-Item "Env:$($_.Name)" }
$env:VICTORY_SHOW_AFTER = '1'
$env:VICTORY_D3D12_DRED = 'light'
$env:VICTORY_MEMORY_CATEGORIES = '1'
target\diag\victory.exe run "<chemin de ton exe>" --execute --console series-s
```

### Réussi si

- 15 minutes en jeu sans plantage ni perte du device ;
- on peut se déplacer, les bateaux flottent, la sauvegarde et le chargement marchent ;
- on a noté : ms par image (immobile et en marchant), RAM, VRAM.

### Si ça plante

Noter le message, la ligne `module+rva` du rapport de plantage et la dernière
ligne DRED. Refaire le même run une fois pour savoir si c'est reproductible,
puis passer à l'étape 2 quand même pour voir si elle change quelque chose.

---

## Étape 2 : les optimisations de base, par groupes

**But :** retrouver les réglages de `play.ps1`, mais un groupe à la fois.
Garder ceux de l'étape 1 et ajouter un groupe par run.

| Groupe | Réglages | Ce que ça fait |
|---|---|---|
| 2a. Attentes de textures | `VICTORY_TEXTURE_NO_WAIT=1` | Une texture n'attend plus que le jeu ait fini de remapper sa mémoire (des images de plus de 300 ms en streaming sans ça) |
| 2b. Retours de la carte | `VICTORY_RELAY=2`, `VICTORY_RELAY_COPY=1`, `VICTORY_WIDE_BACK=1`, `VICTORY_CARD_REHASH_RUNS=1` | Ce que les shaders écrivent revient par la file de copie, sur un fil à part |
| 2c. Soumission | `VICTORY_JOIN_COPIES=1`, `VICTORY_INDIRECT_WINDOW=1`, `VICTORY_INDIRECT_BATCH=2`, `VICTORY_CARD_STEPS=2` | Copies regroupées, arguments indirects bornés par fenêtres, remplissages faits sur la carte |
| 2d. Système | `VICTORY_MAP_THREADS=1`, `VICTORY_TITLE_PRIORITIES=0`, `VICTORY_CARD_AWAKE=1` | Mappage mémoire, priorités des fils du jeu, horloge de la carte maintenue haute |
| 2e. Le plus récent (hors `-Safe`) | `VICTORY_THIN=1`, `VICTORY_JOIN_PARTS=8`, `VICTORY_UPLOAD_AHEAD=1` | Appels de listes traduits sur 8 fils, soumissions jointes, textures envoyées à l'avance |

Avec les 5 groupes, on a l'équivalent de `play.ps1` sans le substitut de lumière
(`VICTORY_AMBIENT`).

**Réussi si :** chaque groupe garde la stabilité de l'étape 1. Si un groupe fait
planter ou n'apporte rien sur la RX 6600, on le note et on le laisse de côté.

---

## Étape 3 : les ports de rendu, un par un

**But :** mesurer le gain réel de chaque port sur ta carte. Garder tout ce qui a
été retenu aux étapes 1 et 2.

| Ordre | Réglage | Ce que ça fait | Gain sur la 7900 XTX |
|---|---|---|---|
| 3a | `VICTORY_PORT_CONSTANTS=1` | Le tas de constantes du jeu (174 Mo) est lu en place par la carte : plus d'envois | partie des 57-75 → 53 ms (avec 3b) |
| 3b | `VICTORY_PORT_DESCRIPTORS=1` | Le jeu signale les descripteurs qu'il écrit, au lieu d'un balayage de ~600 000 cases par image | idem |
| 3c | `VICTORY_PORT_CBV=1` | Les shaders lisent les tampons de constantes en place (~22 000 remplissages → 0) | -4,7 ms |
| 3d | `VICTORY_PORT_GUARD=1` | Verrou partagé pour les protections d'écriture | -2 ms |
| 3e | `VICTORY_PORT_JOURNAL=1` | Le journal des écritures découpé en 64 parties | -1 à -3 ms |

**Attention :** le port 3a ouvre de la mémoire du PC comme mémoire de carte. Sur
un bus PCIe 4.0 x8, la carte y lit deux fois moins vite qu'en x16 : le gain peut
être plus petit, voire négatif. C'est justement ce qu'on mesure.

---

## Étape 4 : le visuel, sans ray tracing

**But :** une image correcte sans le ray tracing.

| Ordre | Réglage | Ce que ça fait |
|---|---|---|
| 4a | `VICTORY_AMBIENT=0.8` | Une estimation de la lumière indirecte, pour presque rien : les intérieurs ne sont plus noirs |
| 4b | `VICTORY_AMBIENT_SETTLE` (défaut `250,3`) | Vitesse à laquelle la lumière se stabilise en entrant dans une pièce ; à ajuster seulement si gênant |
| 4c | `VICTORY_INDIRECT_REST=0` | Expérience contre le scintillement des arbres et objets lointains |

Le profil Series X reste exclu sur une carte de 8 Go.

---

## Étape 5 : le ray tracing

**But :** voir si c'est jouable sur la RX 6600. Probablement pas en l'état, mais
c'est la mesure qui le dira.

| Ordre | Réglage | Ce que ça fait |
|---|---|---|
| 5a | `VICTORY_BVH_BUILDER=1` (enlever `VICTORY_AMBIENT`) | Le ray tracing du jeu tourne |
| 5b | `VICTORY_MEMORY_CARD_MB=1024` | Limite à 1 Go les arènes du ray tracing sur la carte (4 Go par défaut, la moitié de ta VRAM) |
| 5c | `VICTORY_BVH_TRACE=1` | Journal des tailles de BVH demandées et reçues (diagnostic du scintillement) |

Problèmes connus à surveiller : lumière qui clignote ou varie même immobile,
pièces trop sombres, arbres qui scintillent (`docs/fork-ray-tracing.md`).

---

## Étape 6 : la cadence

| Réglage | Ce que ça fait |
|---|---|
| `VICTORY_FRAME_INTERVAL_MS=16.667` | Autorise plus de 30 fps (l'horloge du jeu reste juste) |

Utile seulement quand on dépasse 30 fps de façon stable.

---

## Journal des runs

| Date | Étape | Réglages ajoutés | Scène | ms immobile | ms en marchant | RAM | VRAM | Stable ? | Notes |
|---|---|---|---|---|---|---|---|---|---|
| | 0 | — | menus | | | | | | |
| | 1 | base | | | | | | | |
