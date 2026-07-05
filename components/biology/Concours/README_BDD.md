# 📊 Base de données ARES Biologie — Documentation

## 🎯 Objectif

Constituer une **source unique de vérité** pour toutes les questions authentiques des examens ARES Médecine/Dentisterie en biologie. À partir de cette BDD, on peut générer dynamiquement n'importe quel QCM filtré (par module, année, thème, difficulté).

---

## 📂 Structure du projet

```
/ARES_BDD/
├── ares_questions_db.json          ← LA BDD (source unique)
├── README_BDD.md                   ← Ce fichier
├── generateur_qcm.html             ← Outil pour créer des QCM filtrés
└── /schemas/                       ← Images des schémas (à créer au besoin)
    ├── ARES-2022-Q05.png
    ├── ARES-2022-Q08.png
    └── ...
```

---

## 🧬 Schéma d'une question

Chaque question respecte ce format :

```json
{
  "id": "ARES-AAAA-QNN[-session]",
  "annee": "2022",
  "session": "juillet | septembre | aout | a_confirmer",
  "numero": 1,
  "module": "A | B | C",
  "sous_theme": "A1 · Le vivant",
  "tags": ["mot-clé1", "mot-clé2"],
  "difficulte": 1-5,
  "enonce": "Texte exact de la question...",
  "propositions": {
    "A": "Texte proposition A",
    "B": "Texte proposition B",
    "C": "Texte proposition C",
    "D": "Texte proposition D"
  },
  "bonne_reponse": "A | B | C | D",
  "source_reponse": "officielle_ares | deduite | a_verifier",
  "explication": {
    "correct": "Pourquoi cette réponse est bonne...",
    "A": "Pourquoi A est faux (si pas la bonne)...",
    "B": "Pourquoi B est faux...",
    "C": "Pourquoi C est faux...",
    "D": "Pourquoi D est faux..."
  },
  "piege": "Le piège ARES à retenir...",
  "schema_present": false,
  "schema_type": null,
  "schema_path": null,
  "schema_description_pedagogique": null,
  "schema_redessine_svg": null,
  "verifie": true,
  "notes": "Notes optionnelles..."
}
```

---

## 🎨 Gestion des schémas (approche hybride)

Quand `schema_present` est `true`, on remplit selon le type :

### Type 1 — Image externe (recommandé)
```json
{
  "schema_present": true,
  "schema_type": "image_externe",
  "schema_path": "schemas/ARES-2022-Q05.png",
  "schema_description_pedagogique": "Caryotype humain montrant 23 paires de chromosomes. Les chromosomes sexuels sont XY (cellule masculine). Tous les autosomes sont à 2 chromatides.",
  "schema_redessine_svg": null
}
```
**Avantages** :
- Image originale conservée (caryotypes, photos, structures complexes)
- Description textuelle = recherchable + accessible + fallback
- JSON léger

### Type 2 — Description seule (pour schémas simples)
```json
{
  "schema_present": true,
  "schema_type": "description",
  "schema_path": null,
  "schema_description_pedagogique": "Arbre généalogique sur 3 générations. G1 : couple parental (homme sain + femme porteuse). G2 : 4 enfants dont 2 atteints (1 ♂ + 1 ♀)...",
  "schema_redessine_svg": null
}
```

### Type 3 — SVG redessiné (pour schémas géométriques)
```json
{
  "schema_present": true,
  "schema_type": "svg",
  "schema_path": null,
  "schema_description_pedagogique": "Courbe de variation de la quantité d'ADN au cours du cycle cellulaire...",
  "schema_redessine_svg": "<svg viewBox='0 0 400 200'><path d='M0,150 L100,150 L100,50 L300,50 L300,100' stroke='black' fill='none'/></svg>"
}
```

---

## ➕ Workflow d'ajout d'une nouvelle question

### Étape 1 — Capture
- Tu m'envoies une capture d'écran d'une question ARES

### Étape 2 — Extraction (par moi)
J'extrais et je remplis :
- `id`, `annee`, `numero`, `enonce`, `propositions`
- Je classifie : `module`, `sous_theme`, `tags`, `difficulte`
- Je déduis ou trouve la `bonne_reponse`
- Je rédige les `explication` détaillées et le `piege`

### Étape 3 — Gestion du schéma (si présent)
Pour chaque question avec schéma :
1. **Toi** → tu sauvegardes l'image originale dans `/schemas/` avec le bon nom (ex: `ARES-2022-Q05.png`)
2. **Moi** → je remplis `schema_path`, `schema_description_pedagogique`
3. **Optionnel** → si le schéma est simple (arbre, courbe), je peux re-créer un SVG

### Étape 4 — Validation
- Si la réponse est **visible dans le formulaire ARES** → `source_reponse: "officielle_ares"` + `verifie: true`
- Si **déduite par raisonnement** → `source_reponse: "deduite"` + `verifie: false`
- Si **incertaine** → `source_reponse: "a_verifier"` + `verifie: false` + note dans `notes`

---

## 🏷️ Convention de nommage

### IDs
- Format : `ARES-AAAA-QNN` (ex: `ARES-2022-Q01`)
- Si plusieurs sessions par an : `ARES-AAAA-QNN-session` (ex: `ARES-2019-Q03-juil`)

### Fichiers schémas
- Même format : `ARES-AAAA-QNN.png` (ou .jpg, .svg)
- Dossier : `/schemas/`
- Stockage : image originale, qualité préservée

### Tags
- Lowercase, séparés par tirets si multi-mots
- Pertinents et réutilisables (ex: `crossing-over`, `méiose-I`, `chromatides-sœurs`)
- 3 à 6 tags par question

### Sous-thèmes
- Format strict : `[Code module + numéro] · [Nom du thème]`
- Exemples : `A5 · Organites cellulaires`, `B2 · Hérédité humaine`, `C1 · Évolution`

---

## 🎚️ Échelle de difficulté

| Niveau | Description | Exemple |
|--------|-------------|---------|
| 1 | Très facile (définition directe) | « Combien d'acides aminés ? » |
| 2 | Facile (1 raisonnement simple) | « Quelle est la séquence de sécrétion ? » |
| 3 | Moyen (2-3 étapes) | Question avec calcul ADN ou élimination |
| 4 | Difficile (piège ou raisonnement complexe) | Dihybridisme, ovogenèse |
| 5 | Très difficile (multi-étapes + pièges) | Arbre généalogique sans info initiale |

---

## 🚀 Comment utiliser la BDD

### Avec le générateur HTML
1. Ouvre `generateur_qcm.html` dans ton navigateur
2. Charge le fichier `ares_questions_db.json`
3. Filtre par module/année/thème
4. Lance le QCM personnalisé

### En programmation
```javascript
// Charger la BDD
const bdd = await fetch('ares_questions_db.json').then(r => r.json());

// Filtrer Module A uniquement
const moduleA = bdd.questions.filter(q => q.module === 'A');

// Filtrer par thème
const organites = bdd.questions.filter(q => q.sous_theme.startsWith('A5'));

// Filtrer par année
const ares2022 = bdd.questions.filter(q => q.annee === '2022');
```

---

## ✅ Checklist qualité (avant de marquer `verifie: true`)

- [ ] Énoncé copié mot pour mot depuis l'ARES
- [ ] 4 propositions A/B/C/D présentes
- [ ] Module et sous-thème classés correctement
- [ ] 3-6 tags pertinents
- [ ] Difficulté évaluée
- [ ] Bonne réponse confirmée (officielle ou déduite avec certitude)
- [ ] Explication pour la bonne réponse + 3 mauvaises
- [ ] Piège pédagogique formulé
- [ ] Si schéma : image sauvegardée + description pédagogique rédigée

---

## 📈 Statistiques attendues à terme

Objectif final si on couvre toutes les années :
- **2017-2025** : ~9 années
- **~15-20 questions/an** = **~150-180 questions authentiques**
- Répartition typique :
  - Module A : 60-65 % (~100 questions)
  - Module B : 20-25 % (~35 questions)
  - Module C : 15-20 % (~25 questions)

---

## 🔄 Versions de la BDD

| Version | Date | Changements |
|---------|------|-------------|
| 1.0.0 | 2026-05-03 | Initialisation + Q1 ARES 2022 (test) |
