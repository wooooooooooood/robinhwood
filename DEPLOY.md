# ROBINHWOOD, mise en ligne du site

Instructions de déploiement. Ce document est prévu pour être donné à Claude (ou à un humain) avec le contenu du zip. Tout ce qu'il faut savoir est ici, aucune autre source n'est nécessaire.

## Ce que c'est

One-pager statique pour le memecoin $ROBINHWOOD (RobinHwood, Big Wood Technology, Inc.), parodie de presse financière, humour deadpan corporate.

- **Zéro build, zéro dépendance, zéro backend.** Un seul `index.html` (HTML + CSS + JS inline), une seule image locale.
- Poids total: environ 130 Ko. Fonts chargées depuis Google Fonts, chart via iframe DexScreener.

## Contenu du zip

```
robinhwood/
├── index.html          # Le site complet
├── assets/
│   └── meme-ceo.jpg    # Photo du hero (CEO tête de bûche), seule image utilisée
├── DEPLOY.md           # Ce fichier
└── README.md           # Contexte projet: DA, historique des choix, TODO (utile si on modifie le site)
```

## Déploiement

C'est un site statique: n'importe quel hébergeur statique convient. Aucune commande de build, aucun framework, le dossier racine EST le site.

### Option A: Vercel (recommandé)

Par CLI:
```bash
cd robinhwood
npx vercel deploy --prod --yes
# Framework preset: Other. Build command: aucune. Output directory: ./
```
Ou sans CLI: vercel.com, "Add New Project", drag and drop du dossier.

### Option B: Netlify

Drag and drop du dossier sur https://app.netlify.com/drop (aucun compte CLI requis), ou:
```bash
npx netlify-cli deploy --prod --dir .
```

### Option C: Cloudflare Pages

```bash
npx wrangler pages deploy . --project-name robinhwood
```

### Option D: GitHub Pages

Pousser le dossier dans un repo, activer Pages sur la branche (root). Rien d'autre.

## Checklist post-déploiement (important)

1. **HTTPS obligatoire.** Le bouton de copie du CA utilise l'API clipboard qui exige un contexte sécurisé. Tous les hébergeurs ci-dessus servent en https par défaut, ne pas servir en http nu.
2. Ouvrir le site, vérifier que la photo du CEO s'affiche (chemin relatif `assets/meme-ceo.jpg`, ne pas renommer le dossier).
3. Section "$ROBINHWOOD, live": l'iframe DexScreener peut mettre plusieurs secondes à charger la pair, c'est normal. Si elle reste vide, vérifier que l'hébergeur n'injecte pas de headers qui bloquent les iframes tierces.
4. Cliquer n'importe où sur la page: une explosion d'emojis bûche doit retomber puis s'effacer d'elle-même après environ 3 secondes.
5. Cliquer sur l'adresse du contrat (hero et footer): feedback "COPIED" et l'adresse est dans le presse-papier.
6. Tester en mobile (déjà validé de 320px à 1680px, zéro débordement horizontal).

## Liens déjà câblés dans la page (ne pas les changer)

- CA: `0xf149718dbc997ee43691798d3f22d7968244cccc`
- Chain: Robinhood Chain (chain ID 4663, slug "robinhood")
- Buy / Swap: `https://app.uniswap.org/swap?chain=robinhood&inputCurrency=NATIVE&outputCurrency=0xf149718dbc997ee43691798d3f22d7968244cccc` (vérifié: ETH en input, Robinhwood en output, réseau Robinhood présélectionné)
- Chart: `https://dexscreener.com/robinhood/0xf3868f6a98865ad74692f6562160afeb62065d93`

## TODO restants (à faire après la mise en ligne, pas bloquant)

- [ ] Liens sociaux réels: les boutons Twitter/X et Telegram pointent vers `https://x.com/` et `https://t.me/` (racines). Remplacer par les vrais comptes dès qu'ils existent.
- [ ] og:image + Twitter Card: les meta Open Graph sont absentes. Créer une image 1200x630 (reprendre la photo CEO ou le wordmark lime/noir) et ajouter les meta tags dans le head.

## Règles si on modifie le site (résumé de la DA, détail dans README.md)

- Le ticker est **$ROBINHWOOD** partout. Jamais $WOOD, jamais ROBINWHOOD (faute d'orthographe historique).
- Style: éditorial print, lime #C8FF00 + noir #0B0D08, typos Anton / IBM Plex Mono / Libre Franklin. Pas de gradients, pas de glow, pas de coins arrondis, pas d'emojis dans le texte courant (le curseur et les bûches au clic sont les seules exceptions).
- Ton des textes: communiqué corporate premier degré qui ne réalise pas ce qu'il dit. Vocabulaire: Big Wood, Touch Wood, Morning Wood, firm, hard.
- Rouge #E5231B réservé au bandeau BREAKING et aux carrés LIVE clignotants.
