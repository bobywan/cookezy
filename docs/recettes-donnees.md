# Données recettes (modèle Cookezy)

Le schéma TypeScript est la source de vérité : types `Recipe` et `Ingredient` dans [`lib/types.ts`](lib/types.ts). Le catalogue vivant est la table Neon `recipes` (`data` jsonb). [`lib/recipes.ts`](lib/recipes.ts) lit cette table à chaque requête. Les fichiers [`content/recipes/`](content/recipes/) ne servent qu’au chargement initial (`npm run db:seed`).

Le formulaire `/proposer-une-recette` enregistre une demande dans `recipe_requests`, ou met à jour la demande qui a déjà cette `sourceUrl`. Une recette déjà en ligne avec la même adresse est mise à jour directement si la session admin est ouverte ; son slug ne change pas. Sans cette session, l’envoi est refusé. L’ajout au catalogue d’une nouvelle demande se fait sur `/demandes` (`ADMIN_PASSWORD`) : **Ajouter** appelle `insertRecipe` puis retire la demande, **Supprimer** efface la demande. Un slug déjà pris laisse la demande en place. `POST /api/recettes` (clé `RECIPE_API_KEYS`) reste un accès direct, hors formulaire. Le guide à donner à une IA est [`docs/publier-une-recette.md`](docs/publier-une-recette.md).

Sur `/recettes/[slug]`, le paramètre `cmoa` ne fait qu’afficher le mot de passe. Il n’ouvre pas la session. Le cookie `cookezy_admin` n’est écrit qu’après le mot de passe : sa valeur est un HMAC, et un cookie inventé ne passe pas `isAdmin()`. Depuis cette page, le cookie dure 7 jours. La connexion de `/demandes` reste à 30 jours. Le bouton « Modifier » n’apparaît qu’avec ce paramètre et une session valide. La sauvegarde garde le même `id` et le même `slug`. Depuis ce formulaire, une URL de page est lue par l’IA : le texte remplit les champs, et l’image de la page peut remplacer la photo. Il faut encore enregistrer. La photo peut aussi se choisir dans un fichier JPEG, PNG ou WebP : elle est réduite comme les images importées, et seul un admin peut l’envoyer.

## Checklist pour une recette publiée

- **`id`** : chaîne unique. Optionnelle à l’API : elle vaut alors le `slug`.
- **`slug`** : unique, **kebab-case** ; utilisé dans l’URL `/recettes/[slug]`. Optionnel à l’API : déduit du titre.
- **`title`** : titre affiché (typo française cohérente avec le site).
- **`description`** : court paragraphe pour cartes et meta.
- **`image`** : vide ou absente (bloc sans photo), URL `https`, fichier déjà présent dans `public/images/recettes/`, ou chemin `/images/recettes/<uuid>.webp` dont les octets sont dans Neon (`recipe_images`). Un autre chemin local inconnu est enregistré vide. L’API directe ne télécharge pas une URL.
- **`sourceUrl`** : optionnelle. URL `https` publique de la page d’origine, normalisée (hôte en minuscules, ancre retirée, slash final retiré), ou chaîne vide. Elle sert à retrouver la fiche. Les recettes déjà enregistrées sans cette adresse ne peuvent pas être retrouvées. L’API directe ne télécharge rien depuis cette adresse. Une adresse déjà connue met à jour la demande, ou la recette en ligne si la session admin est ouverte. Le `slug` d’une recette en ligne ne change pas.
- **`category`** : exactement une de `entrée` | `plat` | `dessert` | `snack`.
- **`difficulty`** : `facile` | `moyen` | `difficile`.
- **`prepTime` / `cookTime`** : minutes, nombres entiers (0 si aucune).
- **`servings`** : nombre de portions de référence pour le scaler d’ingrédients.
- **`ingredients`** : liste d’objets `{ "quantity", "unit", "name" }` — `unit` peut être `""` (ex. œufs) ; noms en minuscules sauf noms propres.
- **`steps`** : tableau de chaînes, **un élément = une étape**, ordre = ordre d’affichage et mode pas à pas.
- **`tags`** : quelques mots-clés en minuscules, sans `#` dans la donnée (le `#` est ajouté en UI si besoin).

Les cinq recettes d’origine se rechargent avec `npm run db:seed` (idempotent). Un nouveau JSON dans `content/recipes/` n’apparaît sur le site qu’après ce script. Une demande acceptée sur `/demandes`, ou un `POST /api/recettes`, écrit directement dans `recipes`.

## Modèle JSON (seed ou corps de `POST /api/recettes`)

JSON valide (guillemets doubles, pas de virgule finale).

```json
{
  "id": "REMPLACER",
  "slug": "nom-en-kebab",
  "title": "Titre de la recette",
  "description": "Une ou deux phrases pour la carte et le SEO.",
  "image": "/images/recettes/nom-en-kebab.jpg",
  "category": "plat",
  "difficulty": "moyen",
  "prepTime": 15,
  "cookTime": 30,
  "servings": 4,
  "ingredients": [
    { "quantity": 200, "unit": "g", "name": "ingrédient exemple" },
    { "quantity": 2, "unit": "", "name": "éléments sans unité" }
  ],
  "steps": [
    "Première étape, claire et actionnable.",
    "Deuxième étape."
  ],
  "tags": ["tag-un", "tag-deux"]
}
```
