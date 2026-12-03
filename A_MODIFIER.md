# À compléter avant la mise en ligne

## Réglages (fichier `_data/site.yml`)
- `formspree` : identifiant du formulaire (formspree.io/f/XXXXXXXX). Sans lui, le formulaire ne part pas. Valider l'e-mail de confirmation à la première demande.
- `ga4` : identifiant de la nouvelle propriété Google Analytics (G-XXXXXXXXXX). La mesure ne démarre qu'après consentement.
- `google_reviews_url` : remplacer la recherche Google par le lien direct de la fiche.
- Informations d'entreprise reprises des documents fournis : SARL, capital 2 000 €, SIRET 954 023 925 00017, RCS Thonon-les-Bains, TVA FR69954023925, gérants Maxime et Denis Lugaz, certificat Qualibat E-E211558 (valable jusqu'au 22 septembre 2027), assureur BPCE IARD. Mettre à jour le certificat à chaque renouvellement.

## À faire valider par Maxime
- Historique : fondée en 1995 par Denis Lugaz, Maxime en 2017, reprise en association en 2023 (la SARL date de 2023).
- Garanties, produits (Isocool, Fassafix) et autres éléments de preuve encore rédigés par défaut.
- Liste des stations de prestige (`prestige` dans `site.yml`) : Megève, Chamonix, Courchevel, Méribel, Val d'Isère, Saint-Tropez.
- Chiffres annuels (`_data/stats.yml`) : « 99 % de clients satisfaits » doit pouvoir être justifié.
- Logo : fournir un fichier SVG ou PNG haute définition pour remplacer `assets/img/logo-lugaz.webp` (basse résolution) et le badge Qualibat officiel pour `assets/img/badge-qualibat.webp`.

## Photos à déposer dans `assets/img/originals/`
accueil-hero (plein écran, 16/9), accueil-equipe-chantier, og-accueil, equipe-lugaz-chantier, realisation-interieur-1, realisation-facade-1, realisation-isolation-exterieure-1, realisation-chalet-1, realisation-sol-1, realisation-placoplatre-1, interieur-salon-peint, revetement-mural-papier-peint, enduit-decoratif-beton-cire, platrerie-placoplatre-cloison, pose-de-sol-parquet, ravalement-facade-chantier, isolation-thermique-facade, panneaux-facade-parement, degrisage-chalet-bois, aerogommage-decapage, peinture-toiture-thermique, entretien-batiments-pro, protection-de-chantier-sols, projet-exception-decor.
Les fonds de sections (poudre claire et sombre) sont générés et libres de droits, à remplacer par vos propres visuels si souhaité.

## Mise en ligne
`indexable: false` et `url` de préproduction dans `_config.yml` : passer à `true` et à `https://lugaz-peinture.fr` le jour de la bascule, puis créer le CNAME et les enregistrements DNS.
