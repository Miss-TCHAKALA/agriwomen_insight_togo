# AgriWomen Insight Togo

Site web d'une seule page sur les femmes dans l'agriculture au Togo. Il présente une carte des régions et compare les femmes et les hommes pour sept questions : travail, terre, moyens de production, crédit, revenus, transformation et contrôle économique.

Les indicateurs ont été calculés à partir de l'Enquête Harmonisée sur les Conditions de Vie des Ménages (EHCVM) 2021-2022 de l'INSEED, diffusée par la Microdata Library de la Banque mondiale.

## Contenu

- `index.html` : tout le site (HTML, CSS, JavaScript et données). Il fonctionne sans serveur : il suffit de l'ouvrir dans un navigateur.
- `data/` : les indicateurs (CSV, JSON), la note méthodologique et le code de calcul Python (en `.txt`).

## Mettre en ligne

Envoie le dossier tel quel sur GitHub Pages, Netlify (glisser-déposer sur app.netlify.com/drop) ou ton hébergeur, dans `public_html`.

## Obligations liées aux données

- La source doit toujours être citée : INSEED, EHCVM 2021-2022, Réf. TGO_2021_EHCVM-2_v02_M, données téléchargées depuis la Microdata Library de la Banque mondiale, avec la date de téléchargement. C'est fait dans la section « Méthode » du site.
- Ne publie jamais les microdonnées brutes : seuls les indicateurs agrégés du dossier `data/` peuvent être mis en ligne.
