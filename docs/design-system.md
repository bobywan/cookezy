# Design System Cookezy

## Principes

- Ne jamais hardcoder une valeur hexadécimale dans du JSX ou du CSS.
- Ne jamais utiliser directement les palettes Tailwind brutes `amber-*`, `gray-*`, `rose-*`, `stone-*`. Utiliser uniquement les tokens sémantiques ci-dessous.
- Toujours utiliser `font-display` pour les titres de recettes (`h1`, `h2` importants) et `font-sans` (défaut) pour le reste.

---

## Couleurs

### Brand — amber pastel (couleur principale)

| Token               | Classe Tailwind                     | Usage                                     |
| ------------------- | ----------------------------------- | ----------------------------------------- |
| `--color-brand-50`  | `bg-brand-50`                       | Fond de page, arrière-plans doux          |
| `--color-brand-100` | `bg-brand-100` / `border-brand-100` | Fond de badge, bordures légères           |
| `--color-brand-200` | `bg-brand-200`                      | Hover de fond subtil                      |
| `--color-brand-500` | `bg-brand-500` / `text-brand-500`   | Icônes, bullet points numérotés           |
| `--color-brand-600` | `text-brand-600`                    | Liens, textes d'action                    |
| `--color-brand-700` | `text-brand-700`                    | Titres principaux, valeurs mises en avant |
| `--color-brand-800` | `text-brand-800`                    | Hover sur les liens brand                 |

### Accent — rose pastel (couleur secondaire)

| Token                | Classe Tailwind   | Usage                          |
| -------------------- | ----------------- | ------------------------------ |
| `--color-accent-50`  | `bg-accent-50`    | Fond très léger                |
| `--color-accent-100` | `bg-accent-100`   | Badge catégorie entrée/dessert |
| `--color-accent-200` | `bg-accent-200`   | Hover d'accent                 |
| `--color-accent-600` | `text-accent-600` | Texte sur badge accent         |

### Neutral — stone chaud (textes et surfaces)

| Token                 | Classe Tailwind                             | Usage                              |
| --------------------- | ------------------------------------------- | ---------------------------------- |
| `--color-neutral-50`  | `bg-neutral-50`                             | Fond body par défaut               |
| `--color-neutral-100` | `bg-neutral-100`                            | Fond de badge tag                  |
| `--color-neutral-200` | `border-neutral-200` / `divide-neutral-200` | Bordures de cartes, séparateurs    |
| `--color-neutral-400` | `text-neutral-400`                          | Textes très secondaires, compteurs |
| `--color-neutral-500` | `text-neutral-500`                          | Descriptions, sous-titres          |
| `--color-neutral-600` | `text-neutral-600`                          | Métadonnées, labels                |
| `--color-neutral-700` | `text-neutral-700`                          | Corps de texte principal           |
| `--color-neutral-900` | `text-neutral-900`                          | Titres de sections                 |

---

## Typographie

### Polices

| Famille                  | Variable CSS      | Classe Tailwind | Usage                                |
| ------------------------ | ----------------- | --------------- | ------------------------------------ |
| Playfair Display (serif) | `--font-playfair` | `font-display`  | Titres de recettes (`h1`, `h2` hero) |
| DM Sans (sans-serif)     | `--font-dm-sans`  | `font-sans`     | Tout le reste (UI, corps, labels)    |

### Échelle de tailles conseillée

| Classe                  | Taille  | Usage                                         |
| ----------------------- | ------- | --------------------------------------------- |
| `text-xs`               | 12px    | Badges, labels, tags                          |
| `text-sm`               | 14px    | Métadonnées, descriptions secondaires, étapes |
| `text-base`             | 16px    | Corps principal                               |
| `text-lg` / `text-xl`   | 18–20px | Sous-titres de section                        |
| `text-2xl` / `text-3xl` | 24–30px | Titres de page intermédiaires                 |
| `text-4xl`              | 36px    | Titre hero                                    |

---

## Radius et ombres

| Token            | Valeur                         | Classe Tailwind                              | Usage                                                                                                                                                   |
| ---------------- | ------------------------------ | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--radius-card`  | `1rem`                         | `rounded-[--radius-card]`                    | Cartes, images hero, listes ingrédients                                                                                                                 |
| `--radius-badge` | `9999px`                       | `rounded-[--radius-badge]` ou `rounded-full` | Badges, boutons circulaires ; sur un **carré** (`h` = `w`), `rounded-[50%]` est équivalent et parfois préféré (rayon proportionnel, pas de « gros px ») |
| `--shadow-card`  | `0 1px 4px 0 rgb(0 0 0 / .06)` | `shadow-[--shadow-card]`                     | Cartes au repos                                                                                                                                         |

---

## Conventions de composants

### Carte de recette

- Fond `bg-white`, bordure `border-neutral-200`, ombre `shadow-[--shadow-card]`
- Radius `rounded-[--radius-card]`
- Titre avec `font-display`, hover `text-brand-600`
- Badges avec `rounded-[--radius-badge]`

### Badge de catégorie

- plat / snack → `bg-brand-100 text-brand-700`
- entrée / dessert → `bg-accent-100 text-accent-600`

### Badge de difficulté

- facile → `bg-green-100 text-green-800`
- moyen → `bg-yellow-100 text-yellow-800`
- difficile → `bg-red-100 text-red-800`

### Logo

- Composant : `components/Logo.tsx` — SVG inline, Server Component, pas de `"use client"`.
- Couleur via `currentColor` : toujours appliquer `text-brand-700` sur l'élément parent ou directement sur `<Logo className="text-brand-700" />`.
- Taille via `w-*` (viewBox proportionnel, hauteur auto) : `w-40` mobile / `w-44` desktop sur la home.
- Icônes PWA/favicon : `public/icon-192.png` et `public/icon-512.png` (PNG, générés depuis le même visuel).
- Ne jamais recréer le logo en texte brut (`font-display` + string) — toujours utiliser `<Logo />`.

### Page / section

- Fond de page → `bg-brand-50`
- Header → `bg-white border-b border-brand-100`

### Barre de recherche (liste de recettes)

- Conteneur du champ : `bg-white border border-neutral-200 rounded-[--radius-card] shadow-[--shadow-card]`, aligné avec la grille (`max-w-5xl` / `px-safe` comme la liste).
- Champ : `text-neutral-900`, `placeholder:text-neutral-400`, fond transparent sur le conteneur blanc (ou `bg-neutral-50` si le champ est visuellement séparé).
- Focus : `focus-within:border-brand-400` + `focus-within:ring-2 focus-within:ring-brand-300` sur le conteneur (ou équivalent brand), pas de `amber-*` / `stone-*` bruts.
- Icône loupe : `text-neutral-400`. Encadrer la zone avec l’élément HTML `<search>` (ou `role="search"`) + label accessible (`sr-only` ou visible).

**Recherche / filtre interactif** : isoler le state dans un petit composant `"use client"` ; la page parente reste un Server Component et passe les données en props (ex. `recipes`).

### Mode cuisson (overlay plein écran)

- Conteneur : `fixed inset-0 z-50` au-dessus du contenu page ; fond derrière le panneau : `bg-neutral-900/60` (overlay sombre, pas de hex isolé dans le JSX).
- Panneau : `bg-brand-50`, `px-safe` / `pt-safe` / `pb-safe` sur mobile ; sur desktop option `md:rounded-[--radius-card]`, `md:border-neutral-200`, `md:max-h-[min(90dvh,48rem)]`.
- Carte d’étape : comme les cartes — `bg-white`, `border-neutral-200`, `rounded-[--radius-card]`, `shadow-[--shadow-card]` ; numéro d’étape `bg-brand-500 text-white`.
- Actions : boutons `min-h-11`, `touch-manipulation` ; primaire `bg-brand-600` / `hover:bg-brand-700`, secondaire `border-neutral-200 bg-white`.
- Accessibilité : `role="dialog"`, `aria-modal="true"`, `aria-labelledby` sur le titre ; fermeture clavier `Escape` ; verrouiller le scroll du `document.documentElement` quand l’overlay est ouvert.
- Rappel ingrédients : bouton « Voir / Masquer les ingrédients » avec `aria-expanded` / `aria-controls` ; liste via le même composant que la page (`IngredientList`) avec le **même ratio** que le sélecteur de portions (state partagé dans un parent client commun, ex. `RecipeScaledSections`).
- Bouton d’entrée mode pas à pas : **FAB** circulaire sur carré égal : `rounded-[50%]` (équivalent visuel à `rounded-full`, plus explicite que des px élevés), `fixed` bas–droite, `z-30` (sous l’overlay `z-50`), marges `max(1rem, env(safe-area-inset-*))` ; masqué quand le dialog est ouvert ; la page recette réserve du **padding bas** pour ne pas masquer le contenu.

### Proposition de recette

- Panneau repliable (clés IA) : carte blanche habituelle. Titre toujours visible. Bouton `min-h-11`, `border-neutral-200`, `bg-white`, libellé « Réduire » / « Modifier », `aria-expanded` et `aria-controls`. S’il y a une clé pour le service actif, le panneau s’ouvre replié avec une ligne `text-sm text-neutral-600` du type « Google Gemini · clé enregistrée ».
- Bandeau d’attente : pendant la lecture de la page et la préparation IA, le formulaire est remplacé par une carte centrée `role="status"` `aria-live="polite"` `aria-busy="true"`, `bg-white border-brand-100 shadow-[--shadow-card]`, avec un anneau `h-8 w-8 animate-spin rounded-[50%] border-[3px] border-brand-100 border-t-brand-600`. En cas d’échec, le formulaire précédent revient avec le message d’erreur. L’envoi de la demande garde un bandeau `sticky top-2 z-20` et un anneau `h-4 w-4 border-2`, ou `border-white/40 border-t-white` sur un bouton `bg-brand-600`.
- Dialogue de départ : même overlay que le mode cuisson (`fixed inset-0 z-50`, `bg-neutral-900/60`). Panneau `bg-brand-50`, `border-neutral-200`, `rounded-[--radius-card]`. `role="dialog"`, `aria-modal="true"`, `aria-labelledby`. Boutons `min-h-11` : « Rester » secondaire, « Quitter » `bg-brand-600`. `Escape` reste sur la page. Verrouiller le scroll de `document.documentElement`.
- Choix d’image : carte habituelle, aperçu `aspect-[4/3] object-cover rounded-[--radius-card]`. Actions `min-h-11` : primaire « Utiliser cette image », secondaire « Continuer sans photo ».
