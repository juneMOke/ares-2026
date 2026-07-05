# Brief — Module G · Réaction chimique : aspect quantitatif
### À coller en ouverture du prochain chat (1 module = 1 chat)

---

## 0. Avant de commencer — actions à faire dans le nouveau chat

1. **Ré-uploader le vrai syllabus.** Le fichier `Syllabus_de_chimie.pdf` présent *dans le projet* est **vide** (240 octets, que des sauts de ligne). Le vrai syllabus est le **cours préparatoire Chimie de l'UNamur** (Faculté de Médecine, D. Baillieul & I. Ravet), **121 pages scannées**, structuré en 12 séances. Cette fois il a pu être exploité : la section utile au Module G a été **OCR'isée (français)** et son contenu réel est résumé en section 3 ci-dessous. Re-joindre le PDF (≈ 22 Mo) permettra de relire tableaux et exemples au pixel près.
2. **Le disque est réinitialisé entre sessions** : reconstruire le gabarit HTML **à l'identique du Module F** (charte + structure, section 6). Ne pas s'attendre à retrouver les fichiers des modules précédents.
3. **Croiser les sources** comme pour les modules précédents : syllabus UNamur (périmètre + niveau) + synthèse des annales 2017-2025 (`synthese_chimie_ARES_2017-2025.html`, dans le projet) + ressources fiables vérifiées en ligne.

---

## 1. Contexte du projet (rappel)

- **Objectif** : préparation au concours d'entrée en médecine **ARES Belgique 2026**, focus **Chimie**. Épreuve le **jeudi 27 août 2026** (Brussels Expo).
- **Profil** : chimie revue l'an dernier (notions présentes, pratique perdue), 5-6 h/jour disponibles.
- **Avancement** : Modules **A, B, C, D, E et F terminés**. Le Module F vient d'être bouclé (5 chapitres + index + QCM général transversal). On attaque le **Module G**.
- **Méthode attendue** : être méticuleux et précis, signaler tout point flou ou toute ressource manquante.

---

## 2. Contraintes d'épreuve (CRITIQUE pour le Module G)

- **Tableau périodique FOURNI le jour de l'épreuve** → les **masses atomiques relatives** sont à **LIRE**, pas à mémoriser. C'est l'outil n°1 du module (toute stœchiométrie passe par les masses molaires). L'enjeu pédagogique : **lire vite** une masse molaire et la composer (`M(composé) = Σ M(atomes)`).
- **Calculatrice INTERDITE** → c'est *le* facteur dimensionnant du Module G. Toutes les méthodes doivent être pensées pour le **calcul mental** : nombres « ronds », ordres de grandeur, **simplifications de fractions**, et surtout **comparaison de rapports `n/coefficient`** plutôt que divisions numériques lourdes. Les énoncés ARES sont conçus pour tomber juste de tête → reproduire cette propriété dans les exemples/exercices générés.
- **Tables (Ka, E°, Kps) fournies** : peu utiles en G, sauf pour les **titrages** (acide-base → cf. Module F-2 ; rédox → cf. Module F-3/F-4).

---

## 3. Analyse du syllabus — périmètre exact du Module G

Le Module G (aspect **quantitatif** de la réaction chimique) correspond aux **séances 6 et 7** du syllabus UNamur (**pages 55 à 66**). Contenu réellement présent (vérifié par OCR) :

### Séance 6 — Bilan massique et molaire · stœchiométrie · titrages (p.55-59)
- **« Établissement d'un bilan massique et molaire à partir d'une réaction à compléter. »**
- Définition : la **stœchiométrie** = calcul des quantités de matière (réactifs et produits) à partir de l'équation **pondérée** (« pondérer » = équilibrer, vocabulaire UNamur).
- **Méthode de résolution en 3 étapes** (à présenter telle quelle — c'est la colonne vertébrale du module) :
  - **A.** Transformer les données (masses, volumes, concentrations…) en **quantité de matière (mol)** *(cf. séance 5 = Module A)*.
  - **B.** Faire un **bilan de matière sous forme de tableau** à **3 lignes** :
    - `ni` : quantités de matière **initiales** ;
    - `nr` : quantités qui **réagissent** (réactifs qui disparaissent, produits qui apparaissent), via les rapports stœchiométriques `nB/nA = b/a`, `nC/nA = c/a`, etc. pour `aA + bB → cC + dD` ;
    - `nf` : quantités **finales**.
  - **C.** Reconvertir les `nf` en **masses / volumes** pour répondre à l'énoncé *(cf. séance 5)*.
- Exemple-type du syllabus : synthèse de l'ammoniac `N₂ + 3 H₂ → 2 NH₃`.
- **Titrages** (présenté comme un *cas particulier* de problème stœchiométrique) : titrer = **déterminer une concentration inconnue** (`C_titrée`). On ajoute un **titrant** de concentration connue jusqu'à l'**équivalence** (réaction exacte avec la quantité présente dans la solution titrée).
  - `n_titrant = C_titrant · V_titrant` → lire les coefficients stœchiométriques → `n_titrée` → `C_titrée = n_titrée / V_titré`.
  - Exemple du syllabus : `H₂SO₄ + 2 NaOH → Na₂SO₄ + 2 H₂O` (**diacide → facteur 2** : piège-clé).
  - Mentionne aussi l'existence de **titrages rédox** (pas seulement acido-basiques).

### Séance 7 — Réactif limitant / excès · taux de conversion · rendement (p.61-66)
- **« Problèmes de gravimétrie et de volumétrie avec mise en œuvre de quantités quelconques de réactifs (réactif limitant). Taux de conversion, rendement. »**
- Même méthode en 3 étapes, mais le **tableau de bilan** fait apparaître explicitement les colonnes **« Réactif en excès | Réactif limitant »**. Le réactif limitant impose l'avancement ; l'autre reste en excès (`nf > 0`).
- Exemples du syllabus : `NaOH + HCl → NaCl + H₂O` (NaOH en excès) ; `Mg(OH)₂ + 2 HBr → MgBr₂ + 2 H₂O` (facteur 2).
- **Rendement d'une réaction** (formule exacte du syllabus) :
  > `Rendement (%) = (quantité — ou masse — de produit obtenue expérimentalement) / (quantité — ou masse — maximale de produit pouvant se former si la réaction est complète) × 100`
- **Taux de conversion d'un réactif** (formule exacte du syllabus) :
  > `Taux de conversion (%) = nr / ni × 100 = (ni − nf) / ni × 100`
  (quantité du réactif **qui a réagi** / quantité **initiale** du réactif).
- ⚠ **À bien distinguer** : le *rendement* porte sur le **produit** (réel vs théorique) ; le *taux de conversion* porte sur un **réactif** (consommé vs initial). Ce sont deux notions différentes.

### Frontière confirmée
- La **séance 8 (p.67)** bascule sur **thermodynamique, équilibre chimique, principe de Le Chatelier, cinétique** → c'est le **Module H**. **Conséquence pour G : toutes les réactions sont supposées COMPLÈTES** (« Nous considérons toutes les réactions comme étant complètes ; les problèmes d'équilibre seront revus à la séance 8 »). Ne pas introduire d'équilibre/constante ici.

### Vocabulaire / conventions UNamur à réemployer
- « **pondérer** l'équation » (= équilibrer) ; « **bilan de matière sous forme de tableau** » avec les lignes **`ni` / `nr` / `nf`** ; « **réactif en excès / réactif limitant** » ; « **taux de conversion** » et « **rendement** » (formules ci-dessus) ; **titrant / titré / équivalence** ; `n = C · V`.

---

## 4. Données annales — Module G (synthèse 2017-2025)

- **Module G = « Réaction quantitative » = 10 questions (12,5 %)** sur les 80 analysées.
  **Répartition par édition** : 2017 = 2 · 2022 = 3 · 2023 = 2 · 2024 = 1 · 2025 = 2.

### LA notion-reine du concours
- **Notion n°1 — Réactif limitant + rendement — 9 questions** : 2017-Q20 · 2022-Q2 / Q7 / Q23 · 2023-Q1 / Q2 · 2024-Q8 · 2025-Q1 / Q10.
  ⇒ **C'est la notion la plus testée de tout le concours, toutes éditions confondues, et elle apparaît dans CHAQUE édition.** Le Module G doit être maîtrisé à 100 %. (= **Fiche 1** de la synthèse.)
- **Prérequis transversaux fortement sollicités** : conversion `n ↔ m ↔ N` (notion n°5, Module A, 7 questions) et dilution / % massique (notion n°6, Module D, pour les titrages). Faire les rappels nécessaires sans re-traiter ces modules.

### Pièges documentés (à traiter en cours + exemples + exercices + QCM)
- **Identifier le limitant** : comparer les rapports **`n / coefficient stœchiométrique`** (le plus petit = limitant) — **pas** comparer brutalement les moles.
- **Proportions exactement stœchiométriques → AUCUN limitant** (2025-Q1) : cas piège, souvent couplé à l'option **« toutes les propositions sont fausses »** (nouveauté 2025, à ne jamais éliminer par paresse).
- **Polyacides / polybases** : `H₃PO₄ → 3 H⁺`, `H₂SO₄ → 2 H⁺` (2024-Q4) ; en titrage, **facteur `z`** (nombre de H⁺ ou OH⁻).
- **Sels hydratés** : `Na₂CO₃·10 H₂O` (2022-Q24) → **inclure les H₂O dans la masse molaire**.
- **Dissociation / comptage d'ions** : `Sr(IO₃)₂ → 1 Sr²⁺ + 2 IO₃⁻` (2022-Q1 / Q29).
- **Unités** : mg / µg / g, mL / L / m³ → **convertir avant tout calcul**.
- **Calcul mental** : ordres de grandeur, nombres ronds, simplification de fractions (calculatrice interdite).

### Fiche 1 (synthèse) — directement réutilisable
1. Équilibrer la réaction. 2. `n = m/M` de chaque réactif. 3. Comparer `n/coeff` → le plus petit = **limitant**. 4. `n_théorique(produit)` à partir du limitant. 5. `Rendement = m_réel / m_théorique × 100`.

---

## 5. Découpage suggéré (5 chapitres)

> Proposition à **valider / ajuster** en début de chat. Les deux chapitres **critiques** (G2 et G3) portent la notion n°1.

- **G1 — Le bilan stœchiométrique : la méthode du tableau · criticité élevée**
  Pondérer, lecture molaire, la **méthode en 3 étapes** (données → mol → tableau `ni/nr/nf` → masses/volumes). Rappel express `n = m/M`, `n = C·V`, `n = V/V_m` (gaz). Chapitre « fondation » qui installe l'outil-tableau réutilisé partout.
- **G2 — Réactif limitant & réactif en excès · criticité critique** *(notion n°1)*
  Identifier le limitant par les rapports `n/coeff`, le réactif en excès (`nf`), calculs à partir du limitant, **piège des proportions exactes** (pas de limitant, 2025-Q1) et de l'option « toutes fausses ». Beaucoup d'exercices.
- **G3 — Rendement & taux de conversion · criticité critique** *(notion n°1)*
  `Rendement (%)` (produit réel / théorique) et `Taux de conversion (%)` (réactif consommé / initial) — bien **distinguer** les deux. Calculs à rebours (retrouver une masse de réactif à partir d'un rendement).
- **G4 — Titrages & équivalence · criticité élevée**
  Titrer / titrant / titré, **équivalence**, `n = C·V`, `C_titrée = n_titrée/V_titré`, cas des **polyacides/polybases** (facteur `z`), titrages **acide-base** et **rédox**. Pont vers Modules D et F.
- **G5 — Pièges quantitatifs & cas particuliers · criticité moyenne**
  Sels **hydratés** (M avec H₂O), **dissociation** et comptage d'ions, **conversions d'unités**, gravimétrie/volumétrie de gaz (V_m = 22,4 L/mol), stratégies de **calcul mental** et d'**ordres de grandeur**, gestion du « toutes fausses ». Chapitre de consolidation transversale.

> **Variantes possibles à discuter** : (a) fusionner **G2 + G3** en un seul chapitre « Réactif limitant & rendement » (c'est la Fiche 1 monolithique des annales) → **4 chapitres** ; (b) diluer **G5** dans les chapitres concernés. À trancher ensemble en début de chat.

Chaque chapitre se termine par son **QCM interactif** ; le module se clôt par un **QCM général transversal** (score auto + barre de progression + **bilan par chapitre**).

---

## 6. Format de rendu (IDENTIQUE aux modules A-F — gabarit du Module F = référence)

### Structure
- **Un fichier HTML autonome par chapitre** + une **page d'index (hub)** + un **QCM général**.
- **Nommage** : `Module_G_index.html`, `Module_G_Chapitre_1.html` … `Module_G_Chapitre_5.html`, `Module_G_QCM_general.html` (liens relatifs, même dossier).
- **6 onglets par chapitre** (barre d'onglets collante) :
  1. **01 Cours** — concepts rigoureux, ton pédagogique, croisant syllabus + annales + pièges.
  2. **02 Formules & repères** — encadrés sombres avec formules et unités lisibles.
  3. **03 Exemples résolus** — 3 à 6 selon complexité/criticité (G2/G3 → viser le haut).
  4. **04 Exercices** — 5 à 8, corrigés dépliables (`<details>`). G2/G3 → 8 (entraînement massif).
  5. **05 QCM** — interactif, clic → bonne/mauvaise + explication, **score auto** + barre.
  6. **06 Astuces & mnémo** — moyens mnémotechniques, calcul mental, schémas mentaux.
- **Badge de criticité** par chapitre (**gold = moyenne, warn = élevée, crit rouge foncé = critique**).
- **QCM général** : score auto, barre de progression, **bilan par chapitre** (une barre par chapitre + reco ciblée vers le chapitre le plus faible), verdict final.

### Élément spécifique au Module G
- Prévoir un **style de tableau de bilan de matière** dédié (3 lignes `ni / nr / nf`, colonnes par espèce, mise en évidence du **limitant** vs **excès**) — c'est l'objet central et récurrent du module. Encadrés sombres pour `Rendement (%)` et `Taux de conversion (%)`.

### Charte visuelle (à réutiliser à l'identique)
- **Polices** : `Fraunces` (titres/display) + `IBM Plex Sans` (texte) + `IBM Plex Mono` (mono/formules), via Google Fonts.
- **Palette** : crème `#FAF6F0` (fond) · `#F4EEE3` carte · `#FFFCF7` élevé · `#EFE6D6` chaud · encre `#1A1612` · `#3D3833` / `#7A736B` / `#B5AEA4` (nuances) · accent teal `#1B3A4B` (+ `#2D5366`, tint `#E0E8EC`) · alerte `#B14E3A` (tint `#F5E2DC`) · valide `#4F6E55` (tint `#E3EBE2`) · or `#A68B3F` (deep `#7d6726`, tint `#F2E9CC`) · critique rouge foncé `#8B2F1E` (tint `#F0DAD4`).
- **Encadrés de formules sombres** (fond encre, label or mono, texte crème monospace), onglets collants, moteur QCM en JS, badges de criticité.
- **QCM** : réponse unique, étiquetés (référence d'annale quand pertinent), style ARES.

> Le gabarit CSS/JS complet est celui des chapitres du **Module F déjà produits** (mêmes variables `:root`, mêmes classes `.fbox`, `.ex`, `.exo`, `.q`/`.opt`/`.q-exp`, onglets `.tab`, badges `.badge-*`, moteur QCM avec `data-correct`, et pour le QCM général le `data-chap` + bilan par chapitre). Le reconstruire à l'identique.

---

## 7. Notes & limites à garder en tête

- **QCM = inspirés du style ARES**, pas reproduits verbatim : pas d'accès aux **énoncés exacts** des annales (le fichier d'analyse donne fréquences / pièges / références, pas le texte des questions). Si des éditions complètes sont fournies, recaler les QCM dessus.
- **Calcul mental partout** (calculatrice interdite) : dans les exemples et exercices, choisir des **valeurs numériques rondes** qui tombent juste, privilégier les **comparaisons `n/coeff`** et les **ordres de grandeur** plutôt que les divisions lourdes. Donner des astuces de simplification.
- **Masses molaires** : apprendre à les **lire et composer vite** sur le tableau périodique fourni (pas de mémorisation) ; prévoir un mini-rappel de lecture et le cas des **sels hydratés**.
- **Réactions supposées complètes** : ne PAS introduire d'équilibre/constante (réservé au Module H, séance 8).
- **Liens forts à tisser (passerelles)** :
  - **Module A** — mole, `n ↔ m ↔ N`, masses molaires (prérequis direct, omniprésent).
  - **Module C** — gaz : `V_m = 22,4 L/mol` (CNTP), `PV = nRT` pour la **volumétrie** de gaz.
  - **Module D** — concentrations, dilution, % massique (cœur des **titrages**).
  - **Module F** — types de réactions pour les **titrages** acide-base (F2) et rédox (F3/F4) ; polyacides (F2).
  - **Module H** — l'hypothèse « réaction complète » y sera levée (équilibre).
- **Le « tableau de bilan » (`ni/nr/nf`) est le fil rouge** : le présenter dès G1 comme l'outil unique qui résout *tous* les problèmes du module (bilan simple, limitant, rendement, titrage). C'est la logique même du syllabus UNamur.

---

*Brief généré en fin de Module F, après OCR de la section stœchiométrie du syllabus UNamur (séances 6-7, p.55-66), pour préparer le Module G · Concours ARES Médecine 2026 · Chimie.*
