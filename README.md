# Carte de France — widget Grist

Widget Grist personnalisé (custom widget) affichant une carte choroplèthe des 13 régions métropolitaines de France, colorées selon la colonne `Montant`, avec le nom de la région et le montant affichés sur chaque région (+ infobulle au survol).

## Utilisation

1. Servir `index.html` en HTTP (ex: `python3 -m http.server 8080`).
2. Dans Grist, ajouter un widget personnalisé pointant vers l'URL locale (ex: `http://localhost:8080`).
3. Lier le widget à une table contenant au minimum les colonnes `Region` (texte) et `Montant` (numérique).

Les contours des régions proviennent de [gregoiredavid/france-geojson](https://github.com/gregoiredavid/france-geojson), chargés dynamiquement côté client.
