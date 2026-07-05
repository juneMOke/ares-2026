# Brief de passation — Module M4 (Analyse 1)
## ARES Médecine 2026 · Mathématiques

> À coller au début d'un nouveau chat **dans le même Projet** (`banque_annales.json` et le syllabus Namur y sont déjà accessibles dans `/mnt/project/`). **Joindre aussi un chapitre M3 déjà produit** comme gabarit de style **et source d'assets KaTeX** — idéalement un chapitre riche, p. ex. `M3-4_relation_addition_duplication.html` ou `M3-5_triangles_aire.html`.

---

## 1. Contexte du concours

- Concours d'entrée **médecine/dentisterie ARES** (Fédération Wallonie-Bruxelles), session 2026, **examen le 27 août 2026**.
- Focus du projet : **mathématiques uniquement**.
- Épreuve : QCM, **réponse unique A–E**, **sans calculatrice**. Cotation **ARES : +1 / −1/3 / 0**.
- Candidat : *Juden*, ~5–6 h/jour, repasse le concours (a déjà des notions).
- **Toujours répondre en français.**

## 2. Fichiers du projet (`/mnt/project/`)

- **`banque_annales.json`** : annales ARES 2021–2025 transcrites et résolues, classées par chapitre (`chapitre` = `M4.1`, `M4.2`…), avec `enonce` (LaTeX), `options`, `reponse`, `correction`, `annee`, `ere` (`concours`/`examen`), `tags`, + bloc `heatmap_criticite` (étiquettes + indice « CI »).
- **`Document_de_Junior_MokeFM__2_.pdf`** : ⚠️ malgré l'extension `.pdf`, c'est un **fichier texte UTF-8** = syllabus Namur. **Le lire avec `open(path, encoding='utf-8')`**. L'analyse (fonctions, limites, dérivées) y est dans les chapitres suivants la trigo.
- **`M1-3_puissances_radicaux.html`** : chapitre M1 d'origine (gabarit/source d'assets de secours).

**Principe de sourcing** : le **programme officiel ARES** est la spécification contraignante ; le **syllabus Namur** est le moteur de contenu ; **confronter** aux ressources web fiables si Namur est lacunaire, et **signaler en toute transparence** ce qui n'est pas couvert.

## 3. Plan des modules — état & focus M4

- **M1 Algèbre ✅** · **M2 Géométrie & calcul vectoriel ✅** · **M3 Trigonométrie ✅ TERMINÉ** (6 chapitres + QCM général + index + `m3_bank.json`).
- **M4 Analyse 1 ← À PRODUIRE** (fonctions, limites, dérivées).
- M5 Analyse 2 (primitives, intégrales) · M6 Statistique · M7 Synthèse (optionnel).

**Décisions de plan déjà tranchées :** Analyse en **deux modules séparés** M4/M5 (pas de fusion) ; **M6 Statistique** non couvert par Namur → sourcer sur ressources externes fiables ; **M7 synthèse** retenu en fin de parcours.

**Périmètre M4 selon le programme ARES (section D — Analyse) :** notion de fonction, domaine, image, sommes/produits/composées ; fonctions du 1er et 2nd degré (extremum, axe de symétrie) ; **fonctions trigo réciproques arcsin/arccos/arctan** (renvoyées de M3 vers ici) ; exponentielles et logarithmes (base e et 10) ; limites (en un point, à l'infini, à gauche/droite), continuité ; **dérivation** (nombre dérivé, dérivées usuelles, somme/produit/quotient, composées, variations, extrema, concavité). *(Primitives et intégrales = M5.)*

**Découpage probable (à valider) — repris du `heatmap_criticite` :**

| Chap. | Intitulé (heatmap) | Criticité | CI | Annales |
|-------|--------------------|:--------:|:--:|:------:|
| M4.1 | Notion de fonction, domaine, composition | 🟡 | 1 | 1 |
| M4.2 | Fonctions du 1er & 2nd degré (extremum, axe) | 🟡 | 2 | 2 |
| M4.3 | Fonctions trigo réciproques (arcsin/arccos/arctan) | 🟢 | 0 | 0 |
| M4.4 | Exponentielles & logarithmes | 🟠 | 3 | 3 |
| M4.5 | Limites, continuité & asymptotes | 🔴 | 6 | 5 |
| M4.7 | Dérivation (règles, variations, extrema, tangente) | 🔴 | **15** | **11** |

(Total M4 ≈ 22 annales. **Confirmer** le découpage + criticité au démarrage après lecture des annales `M4.*`.)

⚠️ **Arbitrages à proposer au candidat au démarrage :**
1. **M4.6 « Continuité (notions) » (CI 0)** existe dans la heatmap mais recoupe M4.5 (« Limites, continuité & asymptotes »). → Proposer de **fusionner dans M4.5** (continuité = une section de M4.5).
2. **M4.7 Dérivation est énorme** (CI 15, **11 annales** = la moitié du module). Le calibrage 🔴 standard (6 exemples / 8 exercices) sera **insuffisant**. → Proposer soit de **scinder M4.7 en deux** (ex. M4.7a *Calcul de dérivées : règles & usuelles* / M4.7b *Applications : variations, extrema, tangente, concavité*), soit d'en faire **un chapitre 🔴 surdimensionné** (≈ 8 exemples / 10–12 exercices, QCM = les 11 annales + proches). Recommandation : **scinder**, vu le volume d'annales.
3. **M4.3 (arcsin/arccos/arctan)** : **0 annale** mais **explicitement au programme ARES**. → Le traiter en 🟢 (3 ex / 5 exos) en signalant « au programme mais jamais tombé sur 2021–2025 ».

## 4. Gabarit de production (identique à M1/M2/M3)

**Un fichier HTML autonome par chapitre.** Structure fixe = **5 onglets** :
1. **Cours** — rigoureux, pédagogique, formules **encadrées** (`.formule` / `.formule.key`), tables (`.tbl`).
2. **Méthodes & exemples** — exemples résolus repliables (`<details><summary>`).
3. **Exercices** — corrections repliables.
4. **QCM annales** — vraies annales du chapitre (tag « Annale réelle ») **+ proches générées** (tag « Proche générée »), QCM interactif avec **cotation ARES live** (+1/−1/3/0, bouton « S'abstenir »).
5. **Pièges ARES** — pièges encadrés (`.box.piege`) + astuces (`.box.astuce`) + note (`.box.note`) + mémo.

**En-tête** : badge de criticité (🔴/🟠/🟡/🟢 + « CI n ») et **histogramme « rang »** situant le chapitre vs les autres du module (barre `.b.me` colorée selon la criticité ; classes `me orange/jaune/vert`, ou `me` seul = rouge).

**Profondeur calibrée par criticité** : 🔴 → 6 exemples / 8 exercices ; 🟠 → 5/7 ; 🟡 → 4/6 ; 🟢 → 3/5. (Adapter à la hausse pour M4.7, voir §3.) QCM = toutes les annales réelles du chapitre + assez de proches pour ~6–9 (8 si 🔴).

**Système de design** : papier `#fbfaf7`, encre navy `#16202e` ; accents `--signal:#cf4034` (🔴), `--orange:#e07b39` (🟠), `--or:#b5862a` (🟡), `--menthe:#0f7b6c` (🟢). Polices Google : Archivo (titres), Spline Sans (texte), IBM Plex Mono (labels).

## 5. Chaîne technique (méthode éprouvée, **outillée en M3**)

⚠️ **Le CDN est bloqué** (réseau bash *et* navigateur). **KaTeX doit être embarqué hors-ligne** dans chaque fichier. **Le conteneur est réinitialisé entre chats** → tout reconstruire au démarrage.

### 5.1 Récupérer les assets KaTeX depuis le chapitre M3 joint
Le fichier gabarit (M3-4…) contient **2 blocs `<script>` inline** : `script[0]` = bundle **KaTeX + auto-render** (~280 ko), `script[1]` = moteur de page. Et un bloc `<style>` contenant le **CSS KaTeX** (entre `/* === KaTeX embarqué === */` et `/* === module === */`) puis le **module CSS** (de `/* === module === */` jusqu'à `</style>`). Extraire ces 3 morceaux dans `/home/claude/assets/` : `katex_inline.css`, `module.css`, `katex_inline.js`. *(Fallback : `npm install katex@0.16.9 jsdom --no-save`.)*

### 5.2 Réutiliser le **moteur** (engine) verbatim
Le moteur des chapitres M3 (onglets + rendu des cartes QCM + cotation ARES + `renderMath`) est **stable** : le réutiliser tel quel, en ne remplaçant **que** le tableau `const QUESTIONS=[…]`. Récupérer un `engine_M3_x.js` depuis le HTML joint (= `script[1]`), repérer `const QUESTIONS=[` … `];` et substituer.

### 5.3 Assembleur réutilisable (`build_chapter.py`, créé en M3)
Recréer ce script : il prend `(title, body_path, questions_str, out_path)` et produit le HTML = `head(fonts) + <style>(katex_css + module_css + CRIT_ADD)</style> + body + <script>katex</script> + <script>engine</script>`. Il applique **deux sanitizers** :
- `san_body(s)` : encode `<`→`&lt;`, `>`→`&gt;` **uniquement à l'intérieur des spans math** `$$…$$`, `\[…\]`, `\(…\)`.
- `san_questions(qstr)` : idem mais sur les spans `$…$`, appliqué **UNIQUEMENT au littéral `QUESTIONS`**, **jamais** à la machinerie du moteur.

`CRIT_ADD` (CSS à ajouter, car le gabarit M1 d'origine ne définissait que `.crit.rouge`) :
```css
:root{--orange:#e07b39;--orange-bg:#fbf0e6}
.crit.orange{background:var(--orange);color:#fff;box-shadow:0 6px 18px rgba(224,123,57,.35)}
.crit.jaune{background:var(--or);color:#fff;box-shadow:0 6px 18px rgba(181,134,42,.35)}
.crit.vert{background:var(--menthe);color:#fff;box-shadow:0 6px 18px rgba(15,123,108,.35)}
.rang .b.me.orange{background:var(--orange)} .rang .b.me.jaune{background:var(--or)} .rang .b.me.vert{background:var(--menthe)}
.tbl th,.tbl td{text-align:center} .tbl th:first-child{text-align:left}
```

### 5.4 Validation obligatoire avant livraison (3 couches)
1. **jsdom structurel** : exécuter le fichier, vérifier `jsErrors===0`, `.katex > 0`, **nombre de cartes QCM attendu**, **5 onglets / 5 panneaux**, et **« math non rendu » === 0** (compter les nœuds texte contenant encore `$` ou `\(`, hors `<script>`/`<style>`, après suppression des `.katex-mathml`).
2. **click-test** (indispensable) : **simuler le clic** sur une option + « Valider » de chaque carte, puis vérifier que la **correction se rend sans résidu math** et qu'une `.opt.good` est balisée. ⚠️ Les corrections sont injectées via `innerHTML` **au clic** : un scan statique ne détecte PAS un `<`+lettre caché dans un champ `corr`. Le click-test, si.
3. **Vérification numérique Python** indépendante de **chaque** bonne réponse (recalcul ; pour l'analyse : valeurs de dérivées, limites, log/exp — utiliser `math`/`sympy`).

## 6. Pièges & conventions appris (à respecter absolument)

- **`<` suivi d'une lettre casse le parsing HTML** (`0<x` → `<x` est lu comme une balise ; idem dans `innerHTML`). **`<` suivi d'un chiffre/symbole est sûr** (`0<5`, `<|`, `<\alpha`). Par robustesse, **encoder tous les `<`/`>` des zones math en `&lt;`/`&gt;`** (fonctionne en HTML statique *et* en `innerHTML`, contrairement à `\lt`/`\gt` qui obligent à gérer simple/double backslash). En analyse, attention aux nombreux `\lim_{x\to a}`, intervalles, et inégalités de variations → beaucoup de `<`/`>`.
- **Ne JAMAIS faire tourner `san_questions` sur le moteur complet** : la machinerie contient des template literals `` `…${expr}…` `` avec du HTML (`<div>`, `</span>`) ; le matcher `$…$` y apparierait des `$` de `${…}` et corromprait le HTML généré. Sanitizer **seulement** le littéral `QUESTIONS`.
- **Apostrophes en JS** : pour tout texte avec apostrophe (« S'abstenir »), utiliser une **chaîne JS entre guillemets doubles** ; ne jamais échapper `\'`. (Le moteur réutilisé respecte déjà cette règle.)
- **LaTeX dans les strings JS** : double backslash (`\\dfrac`, `\\lim`, `\\to`). Dans le **corps HTML**, simple backslash (`\dfrac`, `\lim`). Écrire le `questions_str` Python en **raw string** `r'''…'''` (les `\\` y restent doubles).
- **Vérifier chaque bonne réponse à la main + numériquement** avant build.
- **Nettoyer le LaTeX des annales** : les `options` du JSON sont parfois en texte non-LaTeX → réécrire proprement en `$…$`.
- **jsdom** : forcer les polyfills `window.scrollTo = function(){};` et `window.HTMLElement.prototype.scrollIntoView = function(){};` (assignation directe, pas `||`). Filtrer les `jsdomError` « Could not load » (échec fetch polices Google = bénin).
- **Ordre de production** : numérique. Le candidat enchaîne par « **go pour le prochain** ».
- **Cohérence inter-modules** : renvoyer aux acquis (ex. produit remarquable & 2nd degré vus en M1 ; pente = tan vue en M2.5 ; nombres trigo M3 pour dériver sin/cos ; arcsin/arccos/arctan annoncés depuis M3).

## 7. Livrables de fin de module (après les chapitres)

1. **QCM général M4** (app filtrable). Méthode M3 réutilisable :
   - **Récolter** les `QUESTIONS` de chaque HTML chapitre : extraire le dernier `<script>`, isoler `const QUESTIONS=[…];`, `eval()` en Node, taguer chaque question par chapitre/source/année, écrire **`m4_bank.json`**.
   - **App** : la banque est **inlinée** dans le script (pas de fetch). Filtres **chapitre** (multi), **source** (annales/proches/les deux), **année** ; options **mélange des options** (permutation A–D avec **recalcul de la bonne réponse** — suivre le `prepareQuestion` de M3, vérifié sur 2000 tirages), **ordre aléatoire**, **mode minuté** (4 min 30/question = `n×270 s`, compte à rebours global) ; **cotation ARES live** + **récap par chapitre** (barres) + écran de fin (score, taux de réussite).
   - Valider en jsdom : **simuler le clic « Démarrer »** avant de compter les cartes ; tester **un scénario de filtrage** (ex. M4.7 + réelles → compte attendu).
2. **Page d'index M4** (`index_M4.html`, **sans KaTeX**) : en-tête + stats, lien proéminent vers le QCM général, légende de criticité, grille des chapitres (badge + description + n° annales) en **liens relatifs** vers les fichiers (ordre de criticité décroissante), conseil d'organisation. **Vérifier qu'aucun lien n'est cassé** (chaque href doit exister dans le dossier de sortie).

**Convention de nommage** : `M4-1_xxx.html`, …, `index_M4.html`, `QCM_general_M4.html`, `m4_bank.json`. Présenter chaque fichier validé via l'outil de fichiers avec un court récap (contenu des 5 onglets, annales incluses, transparence syllabus).

## 8. Au démarrage de M4

Le candidat **valide la structure avant de produire**. En ouverture :
1. Lire les annales `M4.*` de `banque_annales.json` + le(s) **chapitre(s) d'Analyse** du syllabus Namur (fonctions, limites, dérivées).
2. **Proposer/confirmer le découpage + criticités** (tableau §3), en posant explicitement les **3 arbitrages** du §3 (fusion M4.6→M4.5 ; scission de M4.7 ; statut hors-annales de M4.3).
3. Signaler tout sujet du programme ARES **non couvert ou ambigu** dans Namur.
4. Une fois validé : produire **chapitre par chapitre en ordre numérique**, puis **QCM général + index**.

## 9. État d'avancement (déjà fait)

- **M1 — Algèbre : COMPLET** (10 chapitres + QCM général + index).
- **M2 — Géométrie & calcul vectoriel : COMPLET** (5 chapitres + QCM général filtrable + index).
- **M3 — Trigonométrie : COMPLET** :
  - M3.1 🟠 Cercle, radians, signes (2 annales) · M3.2 🟡 Angles associés (1) · M3.3 🟡 Angles usuels (1) · M3.4 🔴 Relation, addition, duplication (4) · M3.5 🔴 Triangles & aire (4) · M3.6 🟠 Équations trigo (2).
  - + **QCM général M3** filtrable (**42 questions** : 14 annales réelles + 28 proches) + **index_M3.html** + banque **`m3_bank.json`**. Tout validé jsdom (structurel + click-test) et vérifié numériquement.
  - Transparence M3 : loi des sinus & résolution de triangles quelconques signalées **hors-programme** (Namur §9) ; duplication traitée pleinement malgré la note « hors matière » de Namur (3 annales la testent) ; arcsin/arccos/arctan **renvoyés à M4** ; Al-Kashi renvoyé à M2.2.

---

*Message d'amorçage suggéré pour le nouveau chat :*
> « On continue la prépa ARES Maths. M1, M2 et M3 sont terminés. Produis maintenant le **Module M4 — Analyse 1** (fonctions, limites, dérivées), en suivant exactement le gabarit et la chaîne décrits dans le brief ci-dessus (5 onglets, KaTeX embarqué réutilisé depuis le chapitre M3 joint, assembleur avec encodage `&lt;`/`&gt;`, validation jsdom structurel + click-test + vérif numérique Python, cotation ARES). Commence par lire les annales M4 et le chapitre Analyse du syllabus, confirme-moi le découpage + criticité (en tranchant les 3 arbitrages : fusion M4.6→M4.5, scission éventuelle de M4.7 Dérivation, statut hors-annales de M4.3 arcsin/arccos/arctan), puis on produit chapitre par chapitre en ordre numérique. Je joins un chapitre M3 comme gabarit de style et source d'assets. »
