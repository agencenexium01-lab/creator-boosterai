<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/34f745c8-2155-4c3b-8fd4-6a51d14efebb

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Functions & Génération (Netlify)

La génération (hooks, scripts, idées, calendrier) est exécutée via une Netlify Function (`/.netlify/functions/generate`). Pour que la génération marche localement et en production, assure-toi de :

- Ajouter la clé `GEMINI_API_KEY` dans les variables d'environnement de ton site Netlify (Site settings → Build & deploy → Environment → Environment variables).
- Pour tester localement, crée un fichier `.env` ou `.env.local` à la racine du projet avec :

```bash
GEMINI_API_KEY="your_gemini_api_key_here"
```

- Installe et lance Netlify Dev (il expose les fonctions localement et proxy l'app) :

```bash
npm i -g netlify-cli
netlify dev
```

- Ou utilise le script local du projet :

```bash
npm run netlify:dev
```

- Si tu utilises `vite dev` directement (ex. `npm run dev`), vérifie que la route `/.netlify/functions/generate` est reachable ; sinon utilise `netlify dev` pour simuler l'environnement de fonctions.

Notes de debug rapide:
- Ouvre la console réseau du navigateur et regarde la requête POST vers `/.netlify/functions/generate` — le message d'erreur retourné apparaît dans le corps de la réponse.
- Si la fonction renvoie 500 et le message dit que la clé est manquante ou invalide, vérifie que `GEMINI_API_KEY` est bien définie localement et sur Netlify.

Si tu veux, j'ajoute aussi une section expliquant comment configurer les variables Firebase (`VITE_FIREBASE_*`) et les domaines autorisés pour `auth/unauthorized-domain`.
