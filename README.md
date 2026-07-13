# RobinHwood — Big Wood Technology ($ROBINHWOOD)

One-pager memecoin, parodie de chaîne d'info financière / investor relations, jouée premier degré.

## Structure

```
robinhwood/
├── index.html          # Site complet (HTML + CSS inline, zéro dépendance build)
└── assets/
    ├── hero-logs.jpg        # Bûches + chapeau (fond vert lime)
    ├── meme-ceo.jpg         # CEO tête de bûche en plateau TV (photo de une du hero)
    ├── meme-growing.jpg     # "The Wood Keeps Growing" (section In the Press)
    └── banner-touchwood.jpg # Banner Y2K chrome "TOUCH WOOD" (section In the Press)
```

## Infos projet

- Token: $ROBINHWOOD (nom on-chain "Robinhwood", Big Wood Technology, Inc.). Le ticker est ROBINHWOOD partout, pas WOOD.
- Chain: Robinhood Chain (chain ID 4663, slug "robinhood" chez Uniswap et DexScreener)
- CA: 0xf149718dbc997ee43691798d3f22d7968244cccc
- DexScreener (pair): https://dexscreener.com/robinhood/0xf3868f6a98865ad74692f6562160afeb62065d93
- Uniswap (ETH vers ROBINHWOOD, réseau Robinhood pré-sélectionné, vérifié dans l'app le 2026-07-13): https://app.uniswap.org/swap?chain=robinhood&inputCurrency=NATIVE&outputCurrency=0xf149718dbc997ee43691798d3f22d7968244cccc
- Slogan: "The others touch grass. We touch wood."

## Direction artistique

- Concept: fake financial news / investor relations, humour deadpan corporate. Le sérieux du format porte les blagues.
- Couleurs: lime uni #C8FF00 (fond), noir #0B0D08 (texte/bordures), rouge #E5231B (uniquement le bandeau BREAKING), #F4F7E8 (fond des figures presse).
- Typo (Google Fonts): Anton (titres condensés capitales), IBM Plex Mono (data, tickers, boutons), Libre Franklin (corps).
- Pas de gradients, pas de glow, pas de coins arrondis, pas d'emojis dans le texte. Hairlines noires, tables de données, légendes de presse.
- Curseur custom: emoji 🪵 en SVG data URI (body), version plus grosse sur liens/boutons. Desktop uniquement.
- Ticker boursier en haut (marquee CSS pure): ROBINHWOOD +145.20% / GRASS -98.60% / MORNINGWOOD +69.42% / "SMALL WOODS ARE OUT · BIG WOODS ARE IN" etc. Respecte prefers-reduced-motion, pause au hover.
- Contraste (v2.2): sections Analyst Notes et Woodmap inversées (fond noir, texte lime, hairlines lime translucides, class .inv), pullquote de l'article en bloc noir plein, footer noir avec wordmark ROBINHWOOD géant cropé en bas (Anton, clamp 84px-220px), double filet noir sous le masthead sticky.
- Finitions (v2.3, "comme si plus d'effort avait été mis"): mot WOOD du hero en outline (-webkit-text-stroke), titre hero animé mot par mot au chargement (rise-up staggeré), crop marks print aux coins du hero, bandeau de stats sous le CA (ticker/chain/hardness/grass exposure) avec compteurs animés au scroll, tampon "RATED: FIRM BUY" incliné sur la photo CEO, article The Story en 2 colonnes avec column-rule, en-têtes de section kicker + hairline + index SEC. 01-07, notes numérotées N° 01-06, statuts sur la Woodmap (Complete / In progress / Scheduled / Inevitable), colophon + faux code-barres lime dans le footer, mention "Vol. I, No. 69" au masthead.
- Explosion de bûches au clic: chaque pointerdown fait éclater 8-12 emojis 🪵 qui retombent avec gravité/rebond et RESTENT déposés sur la page (couche #woodlayer, cap 140 particules, désactivé en animation si prefers-reduced-motion).
- NB: une v3 "Cyber Wood Y2K" full-site (gradients lime-cyan-magenta, chrome, glow, sphères) a été essayée puis retirée à la demande: le SITE reste print/lime; le style guide Cyber Wood s'applique aux assets images (bannières, memes), pas au layout du site.
- Image hero retouchée (2026-07-13): le chyron TV disait "ROBINWHOOD ($RHOOD)", corrigé en "ROBINHWOOD" (inpainting de bande + texte Arial Bold reposé en perspective, homographie calculée sur l'inclinaison de l'écran); logo rond bas-droite corrigé "SROBINWHOOD" en "$ROBINHWOOD"; reflet du chyron sur le bureau flouté (l'original est sauvegardé dans le scratchpad de session, pas dans le repo).
- Effets (v2.1, registre print/broadcast, toujours zéro glow/gradient/rounded): grain papier plein écran (SVG feTurbulence en overlay multiply, opacité .055), ombres offset dures noires sur boutons/figures presse/chartbox (hover: lift 3px), reveal au scroll (IntersectionObserver, fade + translateY 16px, stagger 70ms, désactivé si prefers-reduced-motion), carrés LIVE clignotants (bandeau BREAKING + titre du chart), masthead sticky, horloge NYSE live dans la byline du hero (heure America/New_York), hairline animée sous les liens de nav, ::selection inversée.

## Sections (dans l'ordre)

1. Ticker boursier (noir/lime, mono)
2. Masthead + nav
3. Bandeau BREAKING (rouge)
4. Hero: "THE WOOD SPEAKS FOR ITSELF." + CTA Buy/Chart + CA cliquable + stats + photo CEO légendée façon presse
5. The Story (SEC. 01): article 2 colonnes avec dateline, lettrine, pullquote "Grass gets mowed. Wood gets harder."
6. Analyst Notes (SEC. 02): carrousel horizontal de 6 notes avec ratings "Firm buy" / "Massive buy" (blagues big wood: Size matters, Shrinkage risk: none). Scroll-snap natif + swipe mobile (cartes 360px desktop / 84% mobile), flèches carrées lime, compteur mono "N° 01 / 06", boutons désactivés en bout de piste.
7. Live Chart (SEC. 03): iframe DexScreener embed (?embed=1&theme=dark&trades=0&info=0)
8. How to acquire $ROBINHWOOD (SEC. 04): 3 étapes numérotées
9. Forward Guidance FY26 (SEC. 05, roadmap): Q1 Touch Wood, Q2 Morning Wood, Q3 Big Wood Summer, Q4 Petrified + statuts
10. Community (SEC. 06): "Good morning, Woods." + boutons Twitter/Telegram
11. Footer: CA cliquable + liens + colophon + code-barres + wordmark géant

Retiré le 2026-07-13 à la demande: la section "In the Press / Coverage" (memes The Wood Keeps Growing + banner Touch Wood). Les images restent dans assets/ si besoin de la remettre.
Le CA est cliquable partout (hero + footer): clic = copie dans le presse-papier, icône presse-papier SVG à côté, feedback "COPIED" 1.5s.
Les bûches déposées au clic s'effacent d'elles-mêmes ~2.5s après l'atterrissage (fade 0.5s) pour ne jamais masquer le texte.

## TODO / à compléter

- [ ] Liens socials réels (Twitter/X et Telegram pointent vers les racines des sites pour l'instant)
- [x] Paramètre chain sur le lien Uniswap: fait, `?chain=robinhood&inputCurrency=NATIVE&outputCurrency=<CA>` vérifié dans l'app (ETH en input, Robinhwood en output, réseau Robinhood)
- [x] Favicon: fait (SVG data URI, emoji buche sur fond lime)
- [ ] og:image (meta tags Open Graph/Twitter Card absents)
- [ ] Sections retirées à la demande: Woodonomics (table tokenomics) et le disclaimer légal du footer. Le CSS .datatable et .legal est encore présent dans le fichier si besoin de les remettre.

## Historique des choix

- v1 était un template memecoin classique (chrome CSS, glow, cards arrondies, emojis) — rejeté car trop "vibe coded"
- v2 (actuelle): pivot vers la parodie financière. Garder ce registre: chaque nouveau contenu doit sonner comme un communiqué corporate qui ne réalise pas ce qu'il dit.
