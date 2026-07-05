# Brief de passation — Module M2 (Géométrie & calcul vectoriel)
## ARES Médecine 2026 · Mathématiques

> À coller au début d'un nouveau chat **dans le même Projet** (les fichiers projet `banque_annales.json` et le syllabus Namur y sont déjà accessibles). **Joindre aussi à ce nouveau chat un chapitre HTML déjà produit en M1** (p. ex. `M1-6_second_degre.html`) : il sert de gabarit de style/structure à reproduire à l'identique.

---

## 1. Contexte du concours

- Concours d'entrée **médecine/dentisterie ARES** (Fédération Wallonie-Bruxelles), session 2026, **examen le 27 août 2026**.
- Focus de ce projet : **mathématiques uniquement**.
- Épreuve : QCM, **réponse unique A–E**, **sans calculatrice**. Cotation **ARES : +1 (juste) / −1/3 (faux) / 0 (abstention)**.
- Candidat : *Juden*, ~5–6 h/jour, repasse le concours (a déjà des notions).
- **Toujours répondre en français.**

## 2. Fichiers du projet (déjà présents dans `/mnt/project/`)

- **`banque_annales.json`** : 88 annales ARES 2021–2025 transcrites et résolues, classées par chapitre (`chapitre` = `M2.1`, `M2.2`…), avec `enonce` (LaTeX), `options`, `reponse`, `correction`, `annee`, `ere` (`concours`/`examen`), `tags`. Contient un bloc `heatmap_criticite` (étiquettes 🔴/🟠/🟡/🟢 + indice « CI »).
- **`Document_de_Junior_MokeFM__2_.pdf`** : ⚠️ malgré l'extension `.pdf`, c'est un **fichier texte UTF-8** = syllabus Namur (De Vleeschouwer & Hardy, 2025-26). **Le lire avec `open(path, encoding='utf-8')`**, pas un lecteur PDF.

**Principe de sourcing** : le **programme officiel ARES** est la spécification contraignante ; le **syllabus Namur** est le moteur de contenu ; **confronter** aux ressources web fiables quand le syllabus est lacunaire, et **signaler en toute transparence** quand un sujet n'est pas couvert.

## 3. Plan des 6 modules — focus M2

M1 Algèbre ✅ **terminé** · **M2 Géométrie & calcul vectoriel** ← à produire · M3 Trigonométrie · M4 Analyse 1 (fonctions, limites, dérivées) · M5 Analyse 2 (primitives, intégrales) · M6 Statistique.

**Périmètre M2 selon le programme ARES** (à découper en chapitres, à confirmer via les annales `M2.*`) :
- **Géométrie synthétique** : parallélisme, angles (cas d'égalité), perpendicularité, **théorème de Pythagore** et sa **généralisation aux triangles quelconques (loi des cosinus)**.
- **Calcul vectoriel** : définition des vecteurs, addition, multiplication scalaire, **relation de Chasles**, bases & composantes, **produit scalaire**, bases orthonormées, **norme**.
- **Géométrie analytique plane** : coordonnées cartésiennes, **équation de droite** (par 2 points / par point + direction), conditions de **parallélisme et perpendicularité**, **pente = tangente de l'angle** (repère orthonormé).

## 4. Gabarit de production (identique à M1)

**Un fichier HTML autonome par chapitre.** Structure fixe = **5 onglets** :
1. **Cours** — rigoureux, pédagogique, formules **encadrées** (`.formule` / `.formule.key`).
2. **Méthodes & exemples** — exemples résolus repliables (`<details>`).
3. **Exercices** — corrections repliables.
4. **QCM annales** — les vraies annales du chapitre (tag « Annale réelle ») **+ questions proches générées** (tag « Proche générée »), QCM interactif avec **cotation ARES live** (+1/−1/3/0, bouton « S'abstenir »).
5. **Pièges ARES** — pièges encadrés + mémo express.

**En-tête** : badge de criticité (🔴/🟠/🟡/🟢 + « CI n ») et petit **histogramme « rang »** situant le chapitre vs les autres du module.

**Profondeur calibrée par criticité** :
- 🔴 → **6 exemples / 8 exercices** ; 🟠 → 5/7 ; 🟡 → 4/6 ; 🟢 → 3/5.
- Nombre de QCM = toutes les annales réelles du chapitre + assez de proches pour totaliser ~6–9.

**Système de design** (repris tel quel du gabarit M1 joint) : papier `#fbfaf7`, encre navy `#16202e` ; accents `--signal:#cf4034` (🔴), `--orange:#e07b39` (🟠), `--or:#b5862a` (🟡), `--menthe:#0f7b6c` (🟢). Polices Google : Archivo (titres), Spline Sans (texte), IBM Plex Mono (labels). **Le plus simple : copier un chapitre M1 et remplacer le contenu.**

## 5. Chaîne technique (à reconstruire dans le nouveau conteneur)

⚠️ **Le CDN cdnjs est bloqué** (réseau bash *et* navigateur de l'utilisateur). **KaTeX doit être embarqué hors-ligne** dans chaque fichier. Comme le conteneur est vierge, **reconstruire les assets KaTeX** :

```bash
npm install katex@0.16.9 jsdom --no-save --prefix /home/claude/npm
```
Puis générer :
- **`katex_inline.css`** = `katex.min.css` avec **les 20 polices .woff2 encodées en base64** (data: URI) et **les `url(fonts/…)` externes supprimées**.
- **`katex_inline.js`** = `katex.min.js` **+** `contrib/auto-render.min.js` concaténés.

**Transformation de chaque fichier** : écrire le source avec des placeholders CDN `<link>`/`<script>`, puis : retirer les 3 références cdnjs, injecter le CSS inline avant le 1er `<style>`, injecter le JS inline avant le dernier `<script>`. Déclencheur de rendu en fin de script :
```js
function renderMath(el){if(window.renderMathInElement)renderMathInElement(el,{delimiters:[
 {left:'$$',right:'$$',display:true},{left:'$',right:'$',display:false},
 {left:'\\(',right:'\\)',display:false},{left:'\\[',right:'\\]',display:true}],throwOnError:false});}
renderMath(document.body);
if(document.readyState!=='complete'){window.addEventListener('load',()=>renderMath(document.body));}
```

**Validation obligatoire avant livraison** (via jsdom) : exécuter le fichier et vérifier **`jsErrors===0`**, **`.katex` > 0**, **nombre de cartes QCM attendu**, et **« math non rendu » === 0** (compter les nœuds texte contenant encore `$` ou `\(`, en ignorant les balises `<script>` et après suppression des `.katex-mathml`).

## 6. Pièges & conventions appris en M1 (à respecter)

- **Apostrophes en JS** : pour tout texte contenant une apostrophe (ex. « S'abstenir »), utiliser une **chaîne JS entre guillemets doubles** : `verdict.innerHTML="…« S'abstenir »…";`. **Ne jamais** échapper avec `\'` (a cassé tout le script en M1).
- **Vérifier explicitement chaque bonne réponse de QCM** avant livraison (recalcul à la main).
- **Nettoyer le LaTeX des annales** : les `options` du JSON sont parfois en texte non-LaTeX → réécrire proprement en `$…$`.
- **jsdom** : `scrollIntoView` n'est pas implémenté → encapsuler dans un helper `function goto(el){if(el&&el.scrollIntoView)el.scrollIntoView({behavior:'smooth'});}`. Un `const` de haut niveau n'apparaît pas sur `window` (artefact de test, pas un bug).
- **Ordre de production** : **numérique** (M2.1, M2.2, …). Le candidat enchaîne avec un simple « **go pour le prochain** » = produire le chapitre suivant.
- **Présenter** chaque fichier validé via l'outil de fichiers, avec un court récap (contenu des 5 onglets, annales incluses, transparence sur la couverture syllabus).

## 7. Livrables de fin de module (après les chapitres)

1. **QCM général M2** = app filtrable. Récolter les tableaux `QUESTIONS` de chaque fichier chapitre via `node -e` (eval), taguer chaque question par chapitre, écrire une banque commune `m2_bank.json`, puis l'injecter dans l'app. **Filtres** : chapitre, source (annales/proches/les deux), année ; **options** mélange + mode minuté (4 min 30/question) ; **cotation ARES live** + **récap par chapitre** (score / max). Embarquer KaTeX, valider en jsdom (simuler « Démarrer » avant de compter les cartes).
2. **Page d'index M2** (`index_M2.html`, sans KaTeX) : en-tête + stats, lien proéminent vers le QCM général, légende de criticité, grille des chapitres (badge + description + n° annales) en **liens relatifs** vers les fichiers, conseil d'organisation. Vérifier qu'aucun lien n'est cassé.

## 8. Au démarrage de M2

Le candidat **valide la structure avant de produire**. Donc en ouverture :
1. Lire les annales `M2.*` de `banque_annales.json` + les sections géométrie/vecteurs du syllabus.
2. **Proposer le découpage en chapitres + les étiquettes de criticité** (depuis le `heatmap_criticite` et le compte d'annales), et demander validation.
3. Signaler tout sujet du programme ARES **non couvert par le syllabus** (probable pour certaines parties de géométrie analytique / produit scalaire — à confronter au web).
4. Une fois validé : produire **chapitre par chapitre en ordre numérique**, puis QCM général + index.

## 9. État d'avancement (déjà fait)

- **Module M1 — Algèbre : COMPLET** (10 chapitres + QCM général + index, tous validés jsdom, KaTeX embarqué) :
  M1.1 🟢 Nombres réels · M1.2 🟡 Produits remarquables · M1.3 🔴 Puissances & radicaux · M1.4 🟡 Polynômes · M1.5 🟢 Éq./inéq. 1er degré · M1.6 🟠 2nd degré · M1.7 🔴 Systèmes · M1.8 🟡 Éq. irrationnelles · M1.9 🔴 Proportionnalité & % · M1.P 🟡 Modélisation.
- **Questions ouvertes du plan global** (à trancher plus tard, hors M2) : pour **M6 Statistique**, le syllabus Namur **ne couvre pas** les statistiques → sourcer la matière ailleurs ; **M4/M5** (Analyse) : garder séparés ou fusionner ? ; module de synthèse **M7** optionnel (à décider).

---

*Message d'amorçage suggéré pour le nouveau chat :*
> « On continue la prépa ARES Maths : produis le **Module M2 — Géométrie & calcul vectoriel**, en suivant exactement le gabarit et la chaîne décrits dans le brief ci-dessus (5 onglets, KaTeX embarqué, validation jsdom, cotation ARES). Commence par lire les annales M2 et le syllabus, propose-moi le découpage en chapitres + criticité, puis on produit chapitre par chapitre en ordre numérique. Je joins un chapitre M1 comme gabarit de style. »
