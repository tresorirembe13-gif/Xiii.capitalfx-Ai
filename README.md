# XIII CAPITAL FX AI — v0.7

Workspace mobile TRESOR FX avec analyse d’images par IA via un Worker Cloudflare et l’API OpenAI.

## Architecture
- `index.html` : interface GitHub Pages ; les captures sont sélectionnées localement et envoyées uniquement après clic sur **Analyser**.
- `worker/worker.js` : API intermédiaire Cloudflare ; la clé OpenAI reste côté serveur.
- `worker/wrangler.toml` : configuration de déploiement.

## Installation
1. Publier `index.html` et `README.md` à la racine du dépôt GitHub Pages.
2. Déployer le dossier `worker` comme Cloudflare Worker (instructions dans `worker/README_FR.md`).
3. Dans les secrets du Worker, configurer `OPENAI_API_KEY` et `SCANNER_ACCESS_CODE`.
4. Dans le site, saisir l’URL HTTPS du Worker et le code d’accès privé.

## Limites / sécurité
- Ne jamais mettre la clé OpenAI dans GitHub, HTML, JavaScript ou un champ du site.
- Le code d’accès protège l’endpoint contre les appels anonymes, mais reste un secret partagé : ne le diffuse pas.
- Les images sont transmises à Cloudflare puis à OpenAI uniquement après action explicite de l’utilisateur. L’usage de l’API peut être facturé séparément de ChatGPT.
- L’IA peut mal lire les prix, mèches, indicateurs ou unités de temps. Si une capture est floue ou un niveau illisible, le rapport doit le signaler et demander une capture plus claire.
- Le rapport est une aide visuelle, pas un signal financier garanti. Aucun ordre n’est envoyé à XM. Vérification humaine obligatoire.
- M5 est une préconfirmation ; la validation sniper de la méthode reste M3, qui n’est pas une capture obligatoire de cette version.
