# XIII CAPITAL FX AI — Prototype v0.1

## Ce que contient cette première version
- Interface web responsive (ordinateur et iPhone).
- Sélecteur des marchés : XAUUSD, BTCUSD, EURUSD, GBPUSD, US100.
- Vue multi-timeframe D1 / H4 / H1 / M30 / M15 / M3.
- Modules visuels alignés sur TRESOR FX : CRT, OB, BB, FVG, liquidité, Volume Profile, CISD et CHoCH.
- Panneau Signal Engine et Trade Plan.

## Important
Ceci est un prototype d'interface, pas encore un scanner connecté. Il n'affiche volontairement aucun prix, graphique ou signal fictif. Tous les modules restent en attente tant que les données réelles ne proviennent pas de XM MT5.

## Ouvrir le prototype
1. Décompresser le ZIP.
2. Ouvrir `index.html` dans Chrome, Safari ou Edge.
3. Pour l'utiliser sur iPhone, transférer le dossier vers un hébergement web privé/HTTPS.

## Étape suivante : connexion XM MT5
Une connexion réelle nécessite :
- XM MT5 installé et connecté sur un PC Windows ou VPS.
- Un Expert Advisor MQL5 (pont) qui lit les bougies et ticks des symboles.
- Une API sécurisée côté serveur pour recevoir ces données.
- Le moteur TRESOR FX qui calcule le biais D1, les niveaux du profil précédent, les zones et confirmations.
- Authentification privée et chiffrement des échanges.

Ne partage pas ton mot de passe MT5. Le prototype ne passe aucun ordre et ne demande aucun identifiant de trading.
