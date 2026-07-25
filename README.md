# NOVA — JPO Epitech 2026

Expérience immersive conçue pour la **Journée Portes Ouvertes d'Epitech**.
Le visiteur ne visite pas : il devient **opérateur**. Une intelligence artificielle a pris le contrôle du réseau — à lui de tout reprendre, secteur par secteur, avant la fin du chrono.

Deux formats, un seul univers : une aventure **solo** et une aventure **en équipe**, plus une présentation à projeter dans la salle.

---

## 🗂 Structure du site

| Chemin | Contenu |
| --- | --- |
| `/` | **Menu** — choix Solo / Groupe |
| `/solo` | **Expérience solo** — mission individuelle (~15 min) |
| `/groupe` | **Expérience en équipe** — série de défis (terminal, algo, boss) |
| `/presentation` | **Présentation** projetée à l'entrée de la salle (objectifs, sans spoiler) |

Chaque page est un **fichier HTML autonome** : polices, animations et médias sont embarqués (base64). Aucun réseau requis — tout tourne **hors-ligne**, dans le navigateur, en double-clic comme en déploiement.

---

## 🚀 Déploiement

### Vercel
1. Importer ce dépôt sur [vercel.com](https://vercel.com) → *Add New Project*.
2. Framework : **Other**, aucun build, *Output Directory* = racine.
3. `/`, `/solo`, `/groupe` et `/presentation` sont servis automatiquement.

### Netlify
*Deploy manually* → glisser ce dossier. Les mêmes chemins fonctionnent.

### En local
Ouvrir `index.html` en double-clic — tout marche hors-ligne.

---

## 🎛 Présentation (salle)

Support à projeter quand les visiteurs entrent. Navigation : `←` / `→` (ou espace),
`F` pour le plein écran, `1` / `2` en raccourci depuis le menu.

---

## 🧱 Technique

- **HTML / CSS / JavaScript** natif — Canvas 2D + GSAP, aucune dépendance externe au runtime.
- Polices **Anton** (titres) + **IBM Plex Sans / Mono** (charte Epitech), embarquées.
- Pensé **increvable & offline** pour des machines de JPO sans internet.
- Une garde anti-`F5` protège la progression en cours (confirmation avant rechargement).

---

*Epitech · 2026 — l'informatique comme tu ne l'as jamais vue.*
