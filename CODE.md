# Repères dans le code

Le code publié (HTML, CSS, JS, SVG) n'a pas de commentaires : tout ce qui est
servi se lit dans le code source (règle du 5 décembre 2026, voir
`~/Developer/CLAUDE.md`). Les explications qui étaient en commentaires sont
ici, par fichier ; chacune est rattachée à la ligne de code qu'elle précédait
(entre accents graves). Les fichiers communs sont expliqués dans
`outils/communs/CODE.md`.

## `css/chargement-metro.css`

- `.ch-metro .ch-scene { border-radius: 28px; }` : Scène d’attente « ligne de métro » (base : css/chargement.css, modèle outils/communs/) Les autres lignes du réseau en fond ; sur la ligne principale, une station s autant, en tanguant.
- `.m-station::after {` : allumée quand la progression la dépasse

## `css/hybride.css`

- `body { font-feature-settings: 'cv11', 'ss01', 'tnum'; }` : Propre à artm-data (après le bloc commun)
- `@media (prefers-color-scheme: dark) {` : Carte : tuiles assombries et contrôles sombres en mode sombre
- `:root:not(.print-light):where([data-theme="dark"]) .leaflet-bar a, :ro` : Thème sombre forcé (futur bouton de thème : <html data-theme= >), mêmes règles que ci-dessus.
- `:root {` : Couleurs du bouton « i » et de la modale « À propos » (bloc commun ci-dessous)
- `.site-header .brand, .site-header .topbar-droite { flex: 1 1 0; }` : Barre en trois zones, comme compteurvelo.com : marque à gauche, menu centré, groupe « Faire un don » + « i » + photo collé à droite (8 px entre chacun). Les deux côtés prennent la même largeur pour que le menu reste au centre.
- `footer.site-footer p { margin: 0; }` : Bas de page en trois lignes : données, indépendance, signature et version (DESIGN-PAGES.md)

## `css/style.css`

- `:root {` : Portail mobilité ARTM — feuille de style Palette catégorielle fixe (TC=bleu, Auto=orange, Actif=sarcelle, Scolaire=jaune)Seulement ce qui est propre au site : la base commune du style D est dans css/style-d.css (modèle outils/communs/style-d.css), chargée avant.
- `--line-verte: #008e4f;` : couleurs d'identité des lignes de métro STM

## `index.html`

- `<link rel="stylesheet" href="vendor/carte/maplibre-gl.css?v=1.5.5" />` : Composant de carte commun (API de Leaflet dessinée par MapLibre, fond OpenFreeMap), hébergé dans le dépôt

## `js/main.js`

- `function frFormatter(options) {` : Utilitaires généraux minus, fr, fetchJSON, cssVar, el et initNavEnhancements sont dans js/style-d.js (modèle commun outils/communs/style-d.js), chargé avant.
- `if (window.Chart) Chart.defaults.locale = "fr-CA";` : Graduations et infobulles des graphiques en français (« 1 000 », « 0,5 »).
- `function boroughLabel(name, maxLen = 22) {` : Sur mobile, les noms d'arrondissements (ex. « Villeray–Saint-Michel–Parc-Extension »)
- `function boroughLabel(name, maxLen = 22) {` : sont coupés sur plusieurs lignes plutôt que tronqués par l'axe du graphique.
- `const redrawCallbacks = [];` : Thème clair/sombre — sélectionné, pas un simple miroir du système
- `const darkQuery = window.matchMedia("(prefers-color-scheme: dark)");` : Le thème suit l'appareil (prefers-color-scheme), sans bouton : les
- `const darkQuery = window.matchMedia("(prefers-color-scheme: dark)");` : graphiques lisent leurs couleurs dans le CSS, on les redessine si
- `const darkQuery = window.matchMedia("(prefers-color-scheme: dark)");` : l'appareil change de thème pendant la visite.
- `window.addEventListener("beforeprint", () => { document.documentElemen` : Impression : toujours en clair (papier blanc), graphiques redessinés.
- `narrowQuery.addEventListener("change", () => { for (const fn of redraw` : Les étiquettes et graduations dépendent de la largeur : on redessine au
- `narrowQuery.addEventListener("change", () => { for (const fn of redraw` : passage du seuil mobile (rotation d'un téléphone, redimensionnement).
- `function renderTable(containerId, headers, rows) {` : Tableaux accessibles (repli pour chaque graphique)
- `const dTrips = d.parts_24h_par_nombre_deplacements["2023"];` : Trips vs distance (2023, 24h)
- `const BOROUGHS_CENTRAUX = [` : Arrondissements centraux cités dans la lecture du graphique — c'est là que
- `const BOROUGHS_CENTRAUX = [` : la progression du vélo est la plus forte depuis 2018.
- `function computeCentralAggregate(rows, key18, key23) {` : Moyenne pondérée (par le volume réel de déplacements de chaque
- `function computeCentralAggregate(rows, key18, key23) {` : arrondissement, pas une simple moyenne des %) pour le sous-ensemble des
- `function computeCentralAggregate(rows, key18, key23) {` : arrondissements centraux — plus juste qu'une moyenne simple puisque les
- `function computeCentralAggregate(rows, key18, key23) {` : arrondissements n'ont pas tous le même poids démographique.
- `function initModeSecteurs(key, block, { colorVar, unitLabel }) {` : Rendu générique pour les cartes "part modale par arrondissement" (TC, auto,
- `function initModeSecteurs(key, block, { colorVar, unitLabel }) {` : marche, actif) — même traitement que le vélo ci-dessus, sans dupliquer le
- `function initModeSecteurs(key, block, { colorVar, unitLabel }) {` : code 4 fois. `block` est un des sous-objets de data/modes_secteurs.json
- `function initModeSecteurs(key, block, { colorVar, unitLabel }) {` : (ex. d.tc, d.auto), avec la même forme que data/velo_secteurs.json.
- `function totalByAgencyMonth(rows) {` : 2) Achalandage (achalandage.json)
- `const map = new Map(); // agence -> Map(monthKey -> value)` : STM publie Bus / Métro / Métro-Bus (total) — ne garder que le total pour
- `const map = new Map(); // agence -> Map(monthKey -> value)` : éviter de compter le bus et le métro deux fois. Les autres agences n'ont
- `const map = new Map(); // agence -> Map(monthKey -> value)` : pas de ligne de total séparée : leurs sous-catégories (détail) s'additionnent.
- `const map = new Map();` : agence -> Map(monthKey -> value)
- `const regional = byAgency.get("ARTM (régional)");` : regional monthly chart with 2019 reference line
- `const operatorOrder = ["STM", "RTL", "STL", "exo", "Navettes fluviales` : by-operator multi-line chart
- `const recoveryAgencies = ["STM", "RTL", "STL", "exo"]; // navettes flu` : recovery vs 2019 (indexed to 100)
- `const recoveryAgencies = ["STM", "RTL", "STL", "exo"];` : navettes fluviales n'existaient pas en 2019
- `const MOIS_COURTS = ["jan", "fév", "mars", "avr", "mai", "juin", "juil` : 2b) Réseau : métro STM (km réels, incidents), REM (GTFS), ventes de titres
- `function moisAbr(m) {` : Abréviation avec point seulement quand le mot est réellement abrégé (« sept. », mais « juin »).
- `function partialYearLabel(year, lastMonth) {` : "2026-06" -> "2026 (jan–juin)" quand l'année n'est pas complète.
- `const ctxLines = document.getElementById("chart-metro-km-lignes");` : km par ligne et par année
- `data: recentMonths.map((m) => kmMonth[m] / new Date(+m.slice(0, 4), +m` : Ramené par jour pour neutraliser la longueur des mois (février).
- `const incLong = metro.incidents_5min_plus_par_ligne;` : incidents ≥ 5 min par ligne
- `const MOIS_LABELS = MOIS_COURTS.map((m) => m.charAt(0).toUpperCase() +` : 2c) Vélo terrain : compteurs permanents (Ville de Montréal) + historique BIXI
- `const parts = d.comparaisons.filter((c) => c.variation_pct != null).ma` : Comparaisons à compteurs identiques : on affiche chaque variation avec
- `const parts = d.comparaisons.filter((c) => c.variation_pct != null).ma` : le nombre de compteurs sur lequel elle repose, pour juger de sa solidité.
- `const colors = { "2019": "--series-autre", "2023": "--series-scolaire"` : trajets par mois, une ligne par année
- `let last = null;` : forward-fill so the line is continuous between price changes
- `async function initInfrastructure(meta, mesuresBus, rev) {` : 4) Infrastructures (mesures bus, REV, réseau cyclable Montréal)
- `const entries = Object.entries(mesuresBus.cumul_par_annee_km)` : cumulative bus lanes by year
- `async function initMap() {` : 5) Carte (API de Leaflet, composant vendor/carte/)
- `const typeColor = {` : Fond de carte : OpenFreeMap (Positron, ou Dark en mode sombre), posé par vendor/carte/carte.js
- `async function initBixi() {` : 6) BIXI — flux GBFS en direct
- `function renderSources(meta) {` : 7) Méthodologie / sources + hero KPIs + meta
- `const fresh = document.getElementById("hero-freshness");` : Fraîcheur des données, visible dès le haut de la page
- `const sameMonth2019Key = 2019-${lastMonth.slice(5)};` : Comparer au même mois civil de 2019 (et non à la moyenne annuelle 2019)
- `const sameMonth2019Key = 2019-${lastMonth.slice(5)};` : pour ne pas comparer un mois potentiellement plus creux (ex. août) à une
- `const sameMonth2019Key = 2019-${lastMonth.slice(5)};` : moyenne qui inclut des mois plus achalandés (ex. septembre-octobre).
- `const moisLong = (key) => new Date(${key}-15T12:00:00).toLocaleDateS` : Libellés courts (environ 6 mots) ; le détail va dans la note, plus pâle.
- `function baseLineOptions({ yTitle, yMax, beginAtZero, tooltipIsInt, to` : Chart.js option builders (styles alignés sur la palette du site)
- `const valueKey = indexAxis === "y" ? "x" : "y";` : When indexAxis is "y" (horizontal bars), the *value* scale is "x" and the
- `const valueKey = indexAxis === "y" ? "x" : "y";` : category scale is "y" — yTitle/yMax/stacked must follow the value scale,
- `const valueKey = indexAxis === "y" ? "x" : "y";` : not the literal "y" key, or they silently apply to the wrong axis.
- `const FICHIERS_ATTENDUS = 15;` : Animation d'attente (base commune js/chargement.js, scène css/chargement-metro.css) : une station de la ligne s'allume à chaque fichier reçu. FICHIERS_ATTENDUS fichiers lus avant l'affichage (la carte et BIXI se chargent ensuite).
- `console.warn("Section réseau indisponible:", e);` : Section facultative : une source manquante ne doit pas bloquer le reste du tableau de bord.
- `const optional = [` : Sections facultatives, chacune indépendante : une source manquante ne bloque pas les autres.

## Repris tels quels

Commentaires qui décrivent une structure de données, schémas en texte et code mis en commentaire : retirés des fichiers publiés, repris ici mot pour mot.

`css/hybride.css`, avant `` :

```
═══════════════════════════════════════════════════════════════════════════
   Style « dashboard détaillé » (hybride) — référence pour les portails de
   données denses (voir ~/Developer/DESIGN-PAGES.md, style D).

   Entre l                      artm-data et le style verre de
   compteurvelo.com :
   - garde : fond neutre chaud, barre du haut pleine largeur, cartes presque
     opaques, chiffres en noir, rayons modérés, aucune animation ;
   - prend du verre : accent vert, trait vert sous le titre, barre verte
     sur les KPI, léger verre dépoli, boutons pilules ;
   - sobriété (21 novembre 2026) : police IBM Plex Sans au lieu d                                                                                                                                                                                                                                                  appareil uniquement (pas de bouton de thème).
   ═══════════════════════════════════════════════════════════════════════════
```
