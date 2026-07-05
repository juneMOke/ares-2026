# Brief de passation — Module M3 (Trigonométrie)
## ARES Médecine 2026 · Mathématiques

> À coller au début d'un nouveau chat **dans le même Projet** (les fichiers projet `banque_annales.json` et le syllabus Namur y sont déjà accessibles). **Joindre aussi un chapitre HTML déjà produit (M1 ou M2)** comme gabarit de style/structure à reproduire à l'identique — idéalement un chapitre riche en QCM, p. ex. `M2-5_geometrie_analytique.html` ou `M2-3_vecteurs_chasles.html`.

---

## 1. Contexte du concours

- Concours d'entrée **médecine/dentisterie ARES** (Fédération Wallonie-Bruxelles), session 2026, **examen le 27 août 2026**.
- Focus de ce projet : **mathématiques uniquement**.
- Épreuve : QCM, **réponse unique A–E**, **sans calculatrice**. Cotation **ARES : +1 (juste) / −1/3 (faux) / 0 (abstention)**.
- Candidat : *Juden*, ~5–6 h/jour, repasse le concours (a déjà des notions).
- **Toujours répondre en français.**

## 2. Fichiers du projet (déjà présents dans `/mnt/project/`)

- **`banque_annales.json`** : 88 annales ARES 2021–2025 transcrites et résolues, classées par chapitre (`chapitre` = `M3.1`, `M3.2`…), avec `enonce` (LaTeX), `options`, `reponse`, `correction`, `annee`, `ere` (`concours`/`examen`), `tags`. Contient un bloc `heatmap_criticite` (étiquettes 🔴/🟠/🟡/🟢 + indice « CI »).
- **`Document_de_Junior_MokeFM__2_.pdf`** : ⚠️ malgré l'extension `.pdf`, c'est un **fichier texte UTF-8** = syllabus Namur (De Vleeschouwer & Hardy, 2025-26). **Le lire avec `open(path, encoding='utf-8')`**, pas un lecteur PDF. La trigo y est au **chapitre II** (lignes ~1675 à ~2996).

**Principe de sourcing** : le **programme officiel ARES** est la spécification contraignante ; le **syllabus Namur** est le moteur de contenu ; **confronter** aux ressources web fiables quand le syllabus est lacunaire, et **signaler en toute transparence** quand un sujet n'est pas couvert.

## 3. Plan des modules — état & focus M3

- **M1 Algèbre ✅ TERMINÉ** (10 chapitres + QCM général + index).
- **M2 Géométrie & calcul vectoriel ✅ TERMINÉ** (5 chapitres M2.1–M2.5 + QCM général filtrable + index, tous validés jsdom).
- **M3 Trigonométrie ← À PRODUIRE.**
- M4 Analyse 1 (fonctions, limites, dérivées) · M5 Analyse 2 (primitives, intégrales) · M6 Statistique · M7 Synthèse.

**Décisions de plan tranchées par le candidat :**
- **Analyse séparée en DEUX modules** M4 et M5 (pas de fusion).
- **M6 Statistique** : matière **non couverte par le syllabus Namur** → **sourcer sur des ressources externes fiables** (manuels/sites de référence), en signalant la provenance.
- **Module de synthèse M7** : **retenu** (optionnel, à produire en fin de parcours).

**Périmètre M3 selon le programme ARES** (à découper en chapitres, à confirmer via les annales `M3.*` et le `heatmap_criticite`) :
- Cercle trigonométrique, angles orientés et **radians**, angles associés (complémentaire, supplémentaire, opposé).
- Définition des **nombres trigonométriques** (sin, cos, tan) et valeurs des **angles usuels**.
- **Relation fondamentale** \(\sin^2+\cos^2=1\), et **sin/cos d'une somme ou d'une différence** (+ duplication).
- Trigonométrie dans les **triangles rectangles**, et **équations trigonométriques simples**.

**Découpage probable (à valider) — repris du `heatmap_criticite` :**

| Chap. | Intitulé (heatmap) | Criticité | CI | Annales |
|-------|--------------------|:--------:|:--:|:------:|
| M3.1 | Cercle trigo, radians, signes par quadrant | 🟠 | 3 | 2 |
| M3.2 | Angles associés | 🟡 | 1 | 1 |
| M3.3 | Nombres trigo & angles usuels | 🟡 | 2 | 1 |
| M3.4 | Relation fondamentale, addition & duplication | 🔴 | 6 | 4 |
| M3.5 | Trigo dans les triangles + aire ½·ab·sinC (+ loi des sinus) | 🔴 | 6 | 4 |
| M3.6 | Équations trigonométriques | 🟠 | 3 | 2 |

(Total M3 ≈ 14 annales. **Confirmer** le découpage + criticité après lecture des annales `M3.*` au démarrage.)

⚠️ **Point de transparence déjà identifié** : le syllabus Namur indique que la **loi des sinus** et la **résolution de triangles quelconques** « **ne font pas partie de la matière de l'examen** » (chap. II §9). Or des annales taguées M3.5 mentionnent la loi des sinus → **arbitrer** : la traiter en complément « au cas où » tout en signalant son statut hors-programme officiel. La **formule d'Al-Kashi** (loi des cosinus), elle, est au programme (déjà traitée en M2.2 — possibilité de renvoi).

## 4. Gabarit de production (identique à M1/M2)

**Un fichier HTML autonome par chapitre.** Structure fixe = **5 onglets** :
1. **Cours** — rigoureux, pédagogique, formules **encadrées** (`.formule` / `.formule.key`).
2. **Méthodes & exemples** — exemples résolus repliables (`<details>`).
3. **Exercices** — corrections repliables.
4. **QCM annales** — les vraies annales du chapitre (tag « Annale réelle ») **+ questions proches générées** (tag « Proche générée »), QCM interactif avec **cotation ARES live** (+1/−1/3/0, bouton « S'abstenir »).
5. **Pièges ARES** — pièges encadrés + mémo express.

**En-tête** : badge de criticité (🔴/🟠/🟡/🟢 + « CI n ») et petit **histogramme « rang »** situant le chapitre vs les autres du module (barre `me` colorée selon la criticité du chapitre).

**Profondeur calibrée par criticité** :
- 🔴 → **6 exemples / 8 exercices** ; 🟠 → 5/7 ; 🟡 → 4/6 ; 🟢 → 3/5.
- Nombre de QCM = toutes les annales réelles du chapitre + assez de proches pour totaliser ~6–9.

**Système de design** (repris tel quel du gabarit) : papier `#fbfaf7`, encre navy `#16202e` ; accents `--signal:#cf4034` (🔴), `--orange:#e07b39` (🟠), `--or:#b5862a` (🟡), `--menthe:#0f7b6c` (🟢). Polices Google : Archivo (titres), Spline Sans (texte), IBM Plex Mono (labels). **Le plus simple : copier la structure d'un chapitre M2 et remplacer le contenu.** (Le CSS M1 d'origine ne définissait que `.crit.rouge` → en M2 on a ajouté `.crit.jaune/.orange/.vert` + var `--orange` ; reprendre cet ajout.)

## 5. Chaîne technique (méthode éprouvée en M2)

⚠️ **Le CDN cdnjs est bloqué** (réseau bash *et* navigateur). **KaTeX doit être embarqué hors-ligne** dans chaque fichier.

**Astuce gain de temps (recommandée)** : plutôt que de reconstruire KaTeX via npm, **réutiliser les assets déjà embarqués dans un chapitre M1/M2 joint**. Extraire depuis le fichier HTML gabarit :
- le **CSS KaTeX** = le bloc dans `<style>` entre le commentaire `/* === KaTeX embarqué === */` et `/* === module === */` (~367 ko, polices .woff2 en base64) ;
- le **module CSS** = du commentaire `/* === module === */` jusqu'à avant `</style>` (~9,6 ko) ;
- le **JS KaTeX** = les deux blocs `<script>` du gabarit qui contiennent `katex.min.js` (~277 ko) **+** `auto-render.min.js` (~3,5 ko).

Sauver ces 3 blocs dans `/home/claude/assets/` (`katex_inline.css`, `module.css`, `katex_inline.js`) et les réinjecter dans chaque nouveau fichier. (Fallback si pas de gabarit : `npm install katex@0.16.9 jsdom --no-save --prefix /home/claude/npm` puis générer les assets.)

**Assemblage de chaque fichier** : `head` (KaTeX CSS inline + module CSS + ajout `.crit.*` + var `--orange`) → `body` (header + nav 5 onglets + 5 panels) → `<script>` KaTeX → `<script>` moteur (onglets + tableau `QUESTIONS` + rendu cartes QCM + cotation ARES + `renderMath`).

**Déclencheur de rendu KaTeX en fin de script** :
```js
function renderMath(el){if(window.renderMathInElement)renderMathInElement(el,{delimiters:[
 {left:'$$',right:'$$',display:true},{left:'$',right:'$',display:false},
 {left:'\\(',right:'\\)',display:false},{left:'\\[',right:'\\]',display:true}],throwOnError:false});}
renderMath(document.body);
if(document.readyState!=='complete'){window.addEventListener('load',()=>renderMath(document.body));}
```

**Validation obligatoire avant livraison** (via jsdom) : exécuter le fichier et vérifier **`jsErrors===0`**, **`.katex` > 0**, **nombre de cartes QCM attendu**, et **« math non rendu » === 0** (compter les nœuds texte contenant encore `$` ou `\(`, en ignorant `<script>`/`<style>` et après suppression des `.katex-mathml`). Vérifier aussi que **chaque bonne réponse de QCM est conforme** (recalcul à la main + idéalement contrôle numérique Python).

## 6. Pièges & conventions appris (à respecter)

- **Apostrophes en JS** : pour tout texte contenant une apostrophe (ex. « S'abstenir »), utiliser une **chaîne JS entre guillemets doubles** : `head="…« S'abstenir »…";`. **Ne jamais** échapper avec `\'`.
- **Délimiteurs LaTeX dans une string Python brute** : attention au doublage des backslashes selon que la chaîne est `r"""..."""` ou non. Le moteur a été stabilisé en `engine = r"""..."""` (les `\(` `\)` y restent simples). Reprendre tel quel le moteur M2.
- **Vérifier explicitement chaque bonne réponse de QCM** avant livraison (recalcul ; pour la trigo : valeurs exactes des angles usuels, signes par quadrant, identités).
- **Nettoyer le LaTeX des annales** : les `options` du JSON sont parfois en texte non-LaTeX → réécrire proprement en `$…$`. (Pour M3, beaucoup de `√`, fractions, `π`, degrés.)
- **jsdom** : `scrollIntoView` et `window.scrollTo` ne sont **pas implémentés** → dans le validateur, **forcer** les polyfills (`window.scrollTo = function(){};` sans `||`, sinon la version qui lève l'erreur est conservée). Filtrer les `jsdomError` du type « Could not load » (échec de fetch des polices Google = bénin, polices OK en navigateur). Un `const` de haut niveau n'apparaît pas sur `window` (artefact de test) → pour vérifier les réponses, **réévaluer le fichier `questions_M3_x.js`** dans un contexte node plutôt que lire `window.QUESTIONS`.
- **Ordre de production** : **numérique** (M3.1, M3.2, …). Le candidat enchaîne avec un simple « **go pour le prochain** » = produire le chapitre suivant.
- **Présenter** chaque fichier validé via l'outil de fichiers, avec un court récap (contenu des 5 onglets, annales incluses, transparence sur la couverture syllabus).
- **Cohérence inter-modules** : renvoyer aux acquis utiles (ex. Al-Kashi vu en M2.2 ; le produit scalaire M2.4 donne \(\cos\theta\) ; pente \(=\tan\alpha\) vue en M2.5).

## 7. Livrables de fin de module (après les chapitres)

1. **QCM général M3** = app filtrable. Récolter les tableaux `QUESTIONS` de chaque fichier chapitre (réévaluation des `questions_M3_x.js`), taguer chaque question par chapitre, écrire une banque commune `m3_bank.json`, puis l'injecter dans l'app. **Filtres** : chapitre, source (annales/proches/les deux), année ; **options** mélange (permutation des options A–D avec recalcul de la bonne réponse) + **mode minuté** (4 min 30/question, compte à rebours global) ; **cotation ARES live** + **récap par chapitre** (score / max, barres). Embarquer KaTeX, valider en jsdom (**simuler le clic « Démarrer »** avant de compter les cartes ; tester aussi un scénario de filtrage). *(Le builder `build_qcm_general.py` de M2 est directement réutilisable en changeant la banque, la liste des chapitres et les couleurs.)*
2. **Page d'index M3** (`index_M3.html`, **sans KaTeX**) : en-tête + stats, lien proéminent vers le QCM général, légende de criticité, grille des chapitres (badge + description + n° annales) en **liens relatifs** vers les fichiers, conseil d'organisation (par ordre de criticité décroissante). **Vérifier qu'aucun lien n'est cassé** (chaque href doit correspondre à un fichier produit).

## 8. Au démarrage de M3

Le candidat **valide la structure avant de produire**. Donc en ouverture :
1. Lire les annales `M3.*` de `banque_annales.json` + le **chapitre II (Trigonométrie)** du syllabus Namur.
2. **Proposer/confirmer le découpage en chapitres + les étiquettes de criticité** (depuis le `heatmap_criticite` et le compte d'annales — tableau §3), et demander validation.
3. Signaler tout sujet du programme ARES **non couvert ou ambigu** dans le syllabus (notamment le statut **hors-programme de la loi des sinus** selon Namur vs sa présence dans des annales).
4. Une fois validé : produire **chapitre par chapitre en ordre numérique**, puis **QCM général + index**.

## 9. État d'avancement (déjà fait)

- **M1 — Algèbre : COMPLET** (10 chapitres + QCM général + index, validés jsdom, KaTeX embarqué).
- **M2 — Géométrie & calcul vectoriel : COMPLET** :
  - M2.1 🟡 Parallélisme, angles & ⊥ (1 annale) · M2.2 🟢 Pythagore & Al-Kashi (0) · M2.3 🟠 Vecteurs, Chasles, composantes (4) · M2.4 🟠 Produit scalaire, norme (2) · M2.5 🔴 Géométrie analytique : droites (6).
  - + **QCM général M2** filtrable (38 questions : 13 annales réelles + 25 proches) + **index_M2.html**. Banque `m2_bank.json`. Tout validé jsdom.
  - Transparence : Chasles, cas d'égalité des triangles et notion de base orthonormée signalés comme **compléments hors-syllabus** ; reste solidement ancré dans Namur.

---

*Message d'amorçage suggéré pour le nouveau chat :*
> « On continue la prépa ARES Maths. M1 et M2 sont terminés. Produis maintenant le **Module M3 — Trigonométrie**, en suivant exactement le gabarit et la chaîne décrits dans le brief ci-dessus (5 onglets, KaTeX embarqué réutilisé depuis le chapitre joint, validation jsdom, cotation ARES). Commence par lire les annales M3 et le chapitre II du syllabus, confirme-moi le découpage en chapitres + criticité (en tenant compte du statut hors-programme de la loi des sinus), puis on produit chapitre par chapitre en ordre numérique. Je joins un chapitre M2 comme gabarit de style. »
