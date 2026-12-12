# Cookezy

- Avant de toucher à l'interface, lire `docs/design-system.md`.
- Avant d'ajouter ou de modifier une recette, lire `docs/recettes-donnees.md` et `docs/publier-une-recette.md`.
- Vérification : `npm run check` (Biome : lint, format, imports), puis `npm run build` (types + build). En CI : `npm run ci`.
- Lint et format : Biome seul, jamais ESLint ni Prettier.
- Server Components par défaut. Pour une recherche ou un filtre local sur des données déjà chargées, isoler un petit composant client plutôt que passer la page en client.
- Imports internes avec l'alias `@/` ; `import type` pour les types ; pas de `any` explicite.
- Le catalogue vivant est Neon. Le formulaire public crée une demande (`recipe_requests`), publiée sur `/demandes`. Ne pas réintroduire de publication directe depuis le formulaire. `POST /api/recettes` exige une clé `RECIPE_API_KEYS`.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
