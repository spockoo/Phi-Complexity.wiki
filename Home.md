# phi-complexity — Wiki

> **phi-complexity** — Audit de code multi-langage par les invariants du nombre d'or (φ).
> L'instrument observe sans contaminer : il mesure, il montre, il ne décide pas.

Ce wiki documente les commandes de phi-complexity, les **différences entre
versions** et les **workflows d'usage**. Il suit l'arbre `main` du dépôt
[spockoo/Phi-Complexity](https://github.com/spockoo/Phi-Complexity).

---

## 1. Philosophie en bref

- **L'instrument montre, il n'automatisent pas le jugement.** Les statuts sont
  typés (`STABLE`, `DÉGRADATION DÉTECTÉE`, `PROUVÉ`, `RÉFUTÉ`, `INDÉCIDÉ`…),
  jamais réduits à un booléen « ça passe ».
- **Échec bruyant, jamais silencieux.** Un capteur indisponible lève un
  avertissement explicite (`INSTRUMENT DÉGRADÉ`, exit 3) au lieu de rendre un
  faux verdict.
- **Budgets relatifs, pas de constantes absolues.** Les seuils sont étalonnés
  sur le pool mesuré (médiane, IDF), pas gravés en dur.
- **Falsification d'abord.** Chaque mécanisme est livré avec ses tests, ses
  limites écrites en toutes lettres et ses non-garanties.

---

## 2. Installation

```bash
# Depuis GitHub (recommandé — la version à jour)
pip install git+https://github.com/spockoo/Phi-Complexity.git

# Depuis PyPI (0.17.0 — double licence GPL v3 / Commerciale)
pip install phi-complexity

# Support multi-langages (analyseurs tree-sitter : JS, TS, Java, C, C++,
# Go, Rust, PHP, Ruby, Swift, Kotlin, Scala, Lua, Bash…)
pip install "phi-complexity[multilang]"
```

L'audit Python pur est **zéro-dépendance** (stdlib `ast` uniquement).
Vérification :

```bash
phi --version   # → phi-complexity 0.17.0
```

---

## 3. Les 15 commandes

### 3.1. Audit et qualité du code

#### `phi check` — **Stable**

Audite la radiance d'un fichier ou d'un dossier (récursif, tous langages
supportés). Sorties console, JSON (`--format json`) et SARIF pour la CI.

```bash
phi check my_script.py
phi check ./src/ --format json | jq .
phi check ./src/ --min-radiance 75        # porte CI : exit 1 si radiance < 75
phi check ./src/ --formule "100 - lilith_variance/phi - shannon_entropy^2"
phi check ./src/ --gate "radiance >= 75 and nb_anomalies == 0"
```

**Métriques** : radiance (0–100), variance de Lilith (instabilité
structurelle), entropie de Shannon, φ-ratio (`max_complexité / moyenne` →
doit tendre vers φ), distance de Fibonacci, zeta-score. **Statuts gnostiques** :
`HERMÉTIQUE ✦` (≥ 85), `EN ÉVEIL ◈` (60–84), `DORMANT ░` (< 60).

#### `phi report` — **Stable**

Génère un rapport Markdown d'audit.

```bash
phi report my_script.py --output rapport.md
```

#### `phi index` — **Stable**

La carte du projet : symboles par fichier (nom, ligne, complexité), radiance,
statut gnostique, Oudjat (symbole de complexité maximale), **collisions**
(noms définis dans ≥ 2 fichiers), santé φ.

```bash
phi index ./src/
phi index ./src/ --rapide        # phase 1 : index seul, sans audit par fichier
phi index ./src/ --exclude build # s'ajoute aux exclusions par défaut
phi index ./src/ --no-exclude    # indexe tout (choix explicite)
```

Exclusions par défaut : `.lake/`, `_build/`, `.git/`, `__pycache__/`,
`node_modules/`, `target/`, `.venv/`, `venv/`, `*.egg-info/`. Les fichiers
sans analyseur fonctionnel sont listés en `non_supportes` (jamais tus).

---

### 3.2. Veille structurelle

#### `phi snapshot` — **Stable**

Fige l'état structurel d'un dossier (carte croyante + arêtes d'imports
résolues) dans une enveloppe JSON datée, versionnée et signée (md5).

```bash
phi snapshot ./src/ --out ref.json
phi snapshot ./src/ --force   # la baseline refuse sans --force si l'instrument est dégradé
```

#### `phi veille` — **Stable**

Compare l'état courant à une référence `phi snapshot` et rend un verdict
typé : `STABLE` (exit 0), `DÉGRADATION DÉTECTÉE` (exit 2),
`INSTRUMENT DÉGRADÉ` (exit 3, quand l'arrière-plan manque — jamais de faux
`STABLE`).

```bash
phi veille ./src/ --ref ref.json
```

Le diff détecte : `nouveaux_trous` (sorry apparu), `trous_repares`
(informatif), `symboles_perdus` (alerte forte), `symboles_gagnes`,
`renommage_probable` (heuristique explicite), `aretes_cassees`,
`derive_couplage` (blast radius), `derive_posterieure`. Les dérives
informatives ne font jamais basculer le verdict. Idéal en porte de fin de
chantier ou hook.

#### `phi vigilance` — **Nouveau (0.17.0)**

Détecteurs **absolus** (état unique) — complément du radar (qui est
différentiel : avant/après). La vigilance regarde UN état et signale :

- **vacuité syntaxique** : `T < T`, `False` en hypothèse, contradictions
  par dépliage définitionnel (1 niveau)
- **inventaire des axiomes** déclarés
- **hypothèses inutilisées** (signal faible, pas verdict)

```bash
phi vigilance ./src/
phi vigilance ./src/ --format json
phi vigilance ./src/ --sans-inutilisees
```

Limites honnêtes : syntaxique seulement — ne voit pas les contradictions
par transitivité ou arithmétique ; dépliage limité à un niveau.

---

### 3.3. Carte croyante, inférence, oracle

#### `phi chemins` — **Stable**

Carte *croyante* : chaque symbole reçoit un score de priorisation
d'inspiration bayésienne — **prior structurel × vraisemblance → postérieur**.
Réponse à « quel trou attaquer en premier ».

```bash
phi chemins ./src/ --top 20
phi chemins ./src/ --exact   # postérieurs en double-double (EFT), bornes certifiées
```

Formule exhibée : `log_posterieur = log(1 + complexite) + 3.0·1[sorry] +
1.0·log(1 + dependants_aval) + 0.5·log(1 + churn_30j)`. C'est un **score de
priorisation**, pas une probabilité — écrit en toutes lettres, aussi dans le
JSON (`limites`).

#### `phi infer` — *Expérimental*

Inférence bayésienne et prédiction d'auto-suture (`--exact` disponible).

#### `phi oracle` — **Stable**

Exhibe la chaîne de raisonnement : **prior → évidences → postérieur →
action**, en console ou JSON. Avec `--exact`, les postérieurs sont calculés
en double-double (TwoSum/TwoProd de Dekker) et rendus comme
`(valeur, borne d'erreur certifiée)` au lieu d'un flottant nu.

```bash
phi oracle ./src/ --symbole mon_symbole
phi oracle ./src/ --exact --format json
```

Le mode défaut (flottant) est bit-identique entre versions — la borne
certifiée ne couvre que l'arithmétique EFT à entrées fixées, pas l'erreur
des capteurs amont ni la vérité du modèle.

---

### 3.4. Sondes, entropie, où aller

#### `phi sonde` — **Stable**

Interroge le registre vivant des hypothèses (lecture seule) pour un sorry du
Master, une hypothèse ou un symbole : la **sonde A** (route vers
l'inconditionnel positif — DAG fini dans l'ordre d'attaque), la **sonde B**
(inconditionnel négatif — obstructions et verdicts RÉFUTÉ/ÉLIMINÉ), et la
**TERRA INCOGNITA** (nœuds jamais attaqués : la carte montre où l'on n'est
pas allé, pas qu'il y a un passage).

```bash
phi sonde leray_existence
phi sonde leray_existence --format json
```

**Interdiction formelle** : aucun score A/B, aucune P(A) — ni dans la
sortie, ni dans le code (garde mécanique par balayage des clés JSON).

#### `phi entropie` — *Expérimental*

La lentille entropique : le grand livre chiffré du rétrécissement — H et ΔH
en bits, bornes EFT, étalons « Bit Générateur » :

- `booleanization_cost` : l'entropie perdue si l'on effondrait les statuts
  typés en booléen (l'écrasement cargo-cult refusé) ;
- `h_top = log₂φ ≈ 0.6942 bit/symbole` (Perron-Frobenius) ;
- verrou combinatoire : `routes_golden_shift(k) = F_{k+2}` exact — la
  réponse instrumentale à l'explosion combinatoire (guidée, jamais naïve).

```bash
phi entropie leray_existence
```

Non-garantie écrite : ces étalons structurent la mesure de l'instrument,
ils ne prouvent rien sur les mathématiques.

#### `phi ou-aller` — *Expérimental*

Liste d'attention ordonnée par **coût de booléanisation décroissant** (en
bits et en étalons-or) : mesures typées par mécanisme (les 5 sorrys du
Master + hypothèses). Ce n'est PAS un score, PAS une P(A) — l'instrument
montre où regarder (là où le typage porte le plus de bits), il ne décide
pas ; le veto de Tomy tranche.

---

### 3.5. Chaîne Lean — du sorry au chemin vérifiable

#### `phi piste-sorry` — **Nouveau**

Trouve le chemin d'un sorry « à partir de n'importe quelle complexité à
travers Lean 4 » : inventaire rigoureux (scanner à états : commentaires
`--`, blocs `/- -/` imbriqués, docstrings, chaînes — 5/5 dans le Master),
graphe d'imports (modules dépendants transitifs) et chantiers du registre
(opt-in, jamais en dur) aux statuts typés.

```bash
phi piste-sorry ./lean-projet/ --sorry leray_existence
phi piste-sorry ./lean-projet/ --sorry leray_existence --format json
```

Limite honnête : piste structurelle — pas encore de chemin sémantique de
preuve ni de hiérarchie entropique.

#### `phi chemins-verifiables` — **Nouveau**

Pour un sorry, des **candidats de câblage guidés** (jamais le sorry lui-même,
jamais une `def`, jamais un sorry déguisé), chacun généré comme un fichier
Lean formellement identifiable comme preuve. **Lean tranche** :
`PROUVÉ` / `RÉFUTÉ` / `INDÉCIDÉ` — le diagnostic `RÉFUTÉ` avec résidu nommé
est le chemin vérifiable.

```bash
# Candidats mono-lemme
phi chemins-verifiables ./lean-projet/ --sorry leray_existence --max-candidats 12

# Chemins multi-lemmes + vérification Lean réelle
phi chemins-verifiables ./lean-projet/ --sorry leray_existence --multi \
    --max-candidats 3 --verifier --timeout 900 --garder
```

**Mode `--multi`** : chemins à plusieurs lemmes bornés par
**B(S) = Φ(S) + n_max·Φ̄** (budget relatif — médiane du pool, pas moyenne :
un lemme géant isolé ne relâche pas le budget) et
**C(P) = ΣΦ + C(n,2)·Φ̄** (coût superlinéaire : la composition paie la
cohérence). Fragment D : `have` typés, `exact` applicatif, `?_` par
unification, déballage `Nonempty` par `Classical.choice` — jamais de
tactique de recherche, jamais de `sorry`/`admit`.

**Durcissement du générateur** (post-0.12.0, sur `main`) : identifiants
Unicode préservés (`h₁`), lemmes de namespace qualifiés, `open` rejoués,
univers `.{u}` inférés, recherche bornée (`max_prefixes`, file ordonnée par
coût — anti-explosion R4).

**Borne mémoire B6** (mergée, PR #225) : la recherche `--multi` se faisait
terminer (OOM) avant de mesurer quoi que ce soit. Désormais : admissibles
en top-K borné (squelettes générés à la demande), file de recherche
plafonnée à `2 × max_prefixes` avec compaction vers la moitié la moins
coûteuse, compteurs honnêtes (`admissibles_total`,
`admissibles_tronques`, `file_bornee`). `local_uniqueness` multi-lemmes
termine : ~407 s, pic RSS ~690 Mo, ~5,9 M admissibles explorés, 3 chemins.

**Scoreur à pertinence typée** (mergé, PR #225) : tête logique à travers
les `∀` (`=` → `Eq`), bonus de tête = `2 × IDF(tête)` calculé sur le
corpus (tête `Eq` : IDF 0,09 → bonus 0,18 au lieu de +2), recouvrement
pondéré par rareté, bonus de lieurs typés, proximité de module ramenée à
un a priori faible (même fichier +1, clôture d'imports +0,5) — la preuve
typée directe prime sur la proximité circonstancielle. Sur
`local_uniqueness`, la décharge canonique
`PicardTrilogy138.local_uniqueness_discharge` atteint le top-3 du pool
noté (2ᵉ/1541) ; les égalités génériques (`gradField_const`,
`pairing_zero`…) quittent le sommet. Un test opérationnel verrouille ce
classement.

---

### 3.6. Éditeur et explorateur

#### `phi edit` — *Expérimental*

Éditeur plein-écran (curses, zéro dépendance) avec panneau phi : audit du
tampon en direct (radiance, statut gnostique, Oudjat, anomalies).

```bash
phi edit my_script.py --projet ./src/
```

#### `phi explorer` — *Expérimental*

Explorateur interactif : typographie des symboles et analyse (sondes,
oracle, entropie) en une seule surface — HTML autonome, zéro réseau.

---

## 4. Différences entre versions

| Version | Nom | Contenu |
|---|---|---|
| **0.11.0** | *La Veille* | `snapshot`/`veille` (verdicts typés, fail-loud), `oracle` (+ EFT double-double), `sonde` (A/B, interdiction de P(A)), `entropie` (étalons Bit Générateur), `ou-aller`, garde anti-divergence `mission` |
| **0.12.0** | *Chemins vérifiables* | `piste-sorry` (inventaire rigoureux), `chemins-verifiables` (mono-lemme), `--multi` (budget B(S), coût C(P), fragment D) — release GitHub **et** PyPI |
| **0.13.0** | *Extraction robuste* | `dependances.py` (graphe exact), extraction regex sans limite de taille, délimitation exacte des corps |
| **0.14.1** | *Parseur Lean autonome* | Parseur Lean 4 autonome (~830 l., stdlib uniquement), verrouillage « zéro tree-sitter silencieux » |
| **0.15.0** | *Le Témoin : radar + sismique* | `phi radar` (5 détecteurs mécaniques), `phi sismique` (mémoire des rythmes git), `phi consigner`/`phi registre`, garde constitutionnelle |
| **0.16.0** | *Modules v110 + phi telemetry* | `sentinelle`, `markov`, `phiwrite`, `carnet`, `journal` ; `phi telemetry` (état interne exporteur Lean) |
| **0.16.1** | *Correctif changelog* | Ajout de l'entrée changelog v0.16.0 manquante. Aucun changement de code. |
| **0.17.0** | *Double licence* | **GPL v3 OU Licence Commerciale** (voir §8). `phi vigilance` (détecteurs absolus : vacuité, axiomes, hypothèses inutilisées). Toolchain Lean décentralisée (téléchargement SHA256, extraction sélective). Modules `cache`, `impact`, `lilith`, `portable`, `sched`, `scipy_mini`. Garde mission : registre des justifications. |
| *dev* (main) | — | Suite complète verte au merge. |

> Note d'honnêteté : les numéros 0.1.1–0.2.2 publiés avant octobre 2026
> couvraient du scaffolding généré par bots, supprimé lors du nettoyage du
> 2026-10-01 (seule la 0.1.0 a été conservée). **L'historique fiable commence
> à v0.11.0.**

---

## 5. Workflows typiques

### Audit en CI

```bash
phi check ./src/ --min-radiance 75 --format sarif > resultats.sarif
```

### Veille anti-dégradation entre chantiers

```bash
phi snapshot ./src/ --out ref_avant.json
# ... chantier ...
phi veille ./src/ --ref ref_avant.json   # exit 2 si dégradation
```

### Traque d'un sorry Lean 4

```bash
phi piste-sorry ./lean-projet/ --sorry local_existence
phi chemins-verifiables ./lean-projet/ --sorry local_existence --multi \
    --max-candidats 3 --verifier --timeout 900 --garder
# → pour chaque candidat : PROUVÉ | RÉFUTÉ (résidu nommé par Lean) | INDÉCIDÉ
```

### Où regarder ensuite

```bash
phi ou-aller            # liste d'attention par coût de booléanisation
phi chemins ./src/      # quel symbole attaquer en premier
phi sonde <mécanisme>   # pôles A/B + terra incognita
```

---

## 6. API Python

```python
from phi_complexity import auditer, rapport_console, rapport_markdown
from phi_complexity import carte_projet, chemins_croyants
from phi_complexity.chemins_verifiables import candidats_cablage

m = auditer("my_script.py")
print(m["radiance"], m["statut_gnostique"])

carte = carte_projet("./src/")          # symboles, collisions, oudjat
cands = candidats_cablage("leray_existence", "./lean-projet/")
```

---

## 7. Limites honnêtes (lire avant de citer l'instrument)

- Les scores bayésiens sont des **scores de priorisation**, pas des
  probabilités calibrées.
- `phi veille` compare la **structure**, pas la sémantique : une preuve
  réécrite mais équivalente apparaît comme dérive, pas comme dégradation.
- `phi sonde` montre la **route**, pas sa praticabilité.
- Les étalons entropiques **mesurent l'instrument**, ils ne prouvent rien
  sur les mathématiques.
- Un `RÉFUTÉ` réfute **le chemin candidat**, pas l'énoncé du sorry.

---

## 8. Licence

**Double licence** — © 2026 Tomy Verreault :

1. **GNU General Public License v3** (ou ultérieure) — usage libre et open
   source. Voir [LICENSE](https://github.com/spockoo/Phi-Complexity/blob/main/LICENSE).
2. **Licence Commerciale** — pour usage dans un logiciel propriétaire sans
   obligation de publier le code source. Voir
   [LICENSE-COMMERCIAL.md](https://github.com/spockoo/Phi-Complexity/blob/main/LICENSE-COMMERCIAL.md)
   (29 $ CAD/mois ou 290 $ CAD/an par utilisateur). Contact : tiloup777@outlook.fr

   **Souscrire :** [Mensuel — 29 $ CAD/mois](https://buy.stripe.com/3cI14nff8fSK7Ni8Vn3oA01) ·
   [Annuel — 290 $ CAD/an](https://buy.stripe.com/14A28r8QK0XQ9Vq5Jb3oA00)

*Les versions 0.16.1 et antérieures restent sous licence MIT.*
*La double licence s'applique à partir de la version 0.17.0.*

- **Ce wiki et la documentation** :
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — réutilisation
  libre, y compris commerciale, à condition de créditer l'auteur.

---

*Wiki maintenu avec l'instrument lui-même — chaque affirmation ci-dessus est
adossée à un test ou à une limite écrite dans le code.*
