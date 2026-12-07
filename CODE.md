# Repères dans le code

Le code (pages et scripts) n'a pas de commentaires : tout ce qui est servi se
lit dans le code source, et le dépôt est public (règle du 5 décembre 2026, voir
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
- `function boroughLabel(name, maxLen = 22) {` : Sur mobile, les noms d'arrondissements (ex. « Villeray–Saint-Michel–Parc-Extension ») sont coupés sur plusieurs lignes plutôt que tronqués par l'axe du graphique.
- `const redrawCallbacks = [];` : Thème clair/sombre — sélectionné, pas un simple miroir du système
- `const darkQuery = window.matchMedia("(prefers-color-scheme: dark)");` : Le thème suit l'appareil (prefers-color-scheme), sans bouton : les graphiques lisent leurs couleurs dans le CSS, on les redessine si l'appareil change de thème pendant la visite.
- `window.addEventListener("beforeprint", () => { document.documentElemen` : Impression : toujours en clair (papier blanc), graphiques redessinés.
- `narrowQuery.addEventListener("change", () => { for (const fn of redraw` : Les étiquettes et graduations dépendent de la largeur : on redessine au passage du seuil mobile (rotation d'un téléphone, redimensionnement).
- `function renderTable(containerId, headers, rows) {` : Tableaux accessibles (repli pour chaque graphique)
- `const dTrips = d.parts_24h_par_nombre_deplacements["2023"];` : Trips vs distance (2023, 24h)
- `const BOROUGHS_CENTRAUX = [` : Arrondissements centraux cités dans la lecture du graphique — c'est là que la progression du vélo est la plus forte depuis 2018.
- `function computeCentralAggregate(rows, key18, key23) {` : Moyenne pondérée (par le volume réel de déplacements de chaque arrondissement, pas une simple moyenne des %) pour le sous-ensemble des arrondissements centraux — plus juste qu'une moyenne simple puisque les arrondissements n'ont pas tous le même poids démographique.
- `function initModeSecteurs(key, block, { colorVar, unitLabel }) {` : Rendu générique pour les cartes "part modale par arrondissement" (TC, auto, marche, actif) — même traitement que le vélo ci-dessus, sans dupliquer le code 4 fois. `block` est un des sous-objets de data/modes_secteurs.json (ex. d.tc, d.auto), avec la même forme que data/velo_secteurs.json.
- `function totalByAgencyMonth(rows) {` : 2) Achalandage (achalandage.json)
- `const map = new Map(); // agence -> Map(monthKey -> value)` : STM publie Bus / Métro / Métro-Bus (total) — ne garder que le total pour éviter de compter le bus et le métro deux fois. Les autres agences n'ont pas de ligne de total séparée : leurs sous-catégories (détail) s'additionnent.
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
- `const parts = d.comparaisons.filter((c) => c.variation_pct != null).ma` : Comparaisons à compteurs identiques : on affiche chaque variation avec le nombre de compteurs sur lequel elle repose, pour juger de sa solidité.
- `const colors = { "2019": "--series-autre", "2023": "--series-scolaire"` : trajets par mois, une ligne par année
- `let last = null;` : forward-fill so the line is continuous between price changes
- `async function initInfrastructure(meta, mesuresBus, rev) {` : 4) Infrastructures (mesures bus, REV, réseau cyclable Montréal)
- `const entries = Object.entries(mesuresBus.cumul_par_annee_km)` : cumulative bus lanes by year
- `async function initMap() {` : 5) Carte (API de Leaflet, composant vendor/carte/)
- `const typeColor = {` : Fond de carte : OpenFreeMap (Positron, ou Dark en mode sombre), posé par vendor/carte/carte.js
- `async function initBixi() {` : 6) BIXI — flux GBFS en direct
- `function renderSources(meta) {` : 7) Méthodologie / sources + hero KPIs + meta
- `const fresh = document.getElementById("hero-freshness");` : Fraîcheur des données, visible dès le haut de la page
- `const sameMonth2019Key = 2019-${lastMonth.slice(5)};` : Comparer au même mois civil de 2019 (et non à la moyenne annuelle 2019) pour ne pas comparer un mois potentiellement plus creux (ex. août) à une moyenne qui inclut des mois plus achalandés (ex. septembre-octobre).
- `const moisLong = (key) => new Date(${key}-15T12:00:00).toLocaleDateS` : Libellés courts (environ 6 mots) ; le détail va dans la note, plus pâle.
- `function baseLineOptions({ yTitle, yMax, beginAtZero, tooltipIsInt, to` : Chart.js option builders (styles alignés sur la palette du site)
- `const valueKey = indexAxis === "y" ? "x" : "y";` : When indexAxis is "y" (horizontal bars), the *value* scale is "x" and the category scale is "y" — yTitle/yMax/stacked must follow the value scale, not the literal "y" key, or they silently apply to the wrong axis.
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

# Scripts, tests et automatisation

Ancien texte d'en-tête de chaque fichier, puis les repères rattachés à une fonction
ou à une ligne de code.

## `.github/workflows/update-data.yml`

- `- cron: "0 9 * * 1"` : Tous les lundis à 09:00 UTC (05:00 heure de Montréal l'été, 04:00 l'hiver)
- `IFS=. read -r X Y Z < version.txt` : Version x.y.z : une mise à jour de données ajoute 1 à z (règle de ~/Developer/outils/version.py, appliquée ici sans ce script).

## `scripts/analyze_bixi.py`

```text
Statistiques détaillées des déplacements BIXI (historique ouvert publié par
BIXI Montréal) : nombre de trajets par mois, durée médiane, distance à vol
d'oiseau, heures de pointe, stations et arrondissements les plus actifs.

Comme scripts/analyze_velo_secteurs.py, ce script N'EST PAS exécuté chaque
semaine : les archives annuelles pèsent 300 à 500 Mo compressées (près de
3 Go de CSV pour 2025) et BIXI ne les publie que quelques fois par année.
On le relance à la main quand une nouvelle archive paraît :

    python3 scripts/analyze_bixi.py

Les archives sont mises en cache dans .scratch_bixi/ (ignoré par git) et lues
en flux, sans jamais charger un CSV complet en mémoire. Stdlib uniquement.

Source : https://bixi.com/fr/donnees-ouvertes/ (référencé dans le catalogue
ARTM : https://donnees.artm.quebec/catalogue/dataset/bixi-historique-des-deplacements)
```

- `YEARS = ["2019", "2023", "2024", "2025", "2026"]` : 2019 sert de référence pré-pandémie ; le détail fin (arrondissements, distances fiables) n'existe que dans le nouveau format, depuis 2023.
- `MAX_MIN = 180` : histogramme des durées, au pas d'une minute
- `urls[m.group(1)] = url` : le tri garde la publication la plus récente pour l'année
- `if coords and all(45.0 < la < 46.0 and -74.5 < lo < -73.0 for la, lo i` : Quelques lignes ont des coordonnées nulles ou aberrantes (stations temporaires, ateliers) : on ignore tout ce qui sort de la région ou donne une distance impossible pour un trajet BIXI.
- `last_year = max(par_annee)` : Dernier mois couvert par l'année la plus récente, pour comparer à période égale.

## `scripts/analyze_modes_secteurs.py`

```text
Calcule la part modale du transport collectif, de l'auto, de la marche et du
transport actif (vélo + marche) par arrondissement de Montréal, 2018 vs 2023
— même méthode que scripts/analyze_velo_secteurs.py (voir scripts/od_lib.py
pour la logique partagée).

Ne tourne pas dans le pipeline hebdomadaire (voir analyze_velo_secteurs.py
pour les raisons) : à relancer à la main à la prochaine édition de l'enquête.

Définition des groupes de modes (codes du dictionnaire ARTM) :
  - Transport collectif : Transport en commun (20) + TC et autre mode (30)
    — même regroupement que celui utilisé par l'ARTM dans ses propres
    tableaux de parts modales ("TC et TC+autres").
  - Auto : Auto-conducteur (10) + Auto-passager (11).
  - Marche : Marche (14), seule.
  - Actif : Vélo (13) + Marche (14).
```

## `scripts/analyze_velo_secteurs.py`

```text
Calcule la part modale du vélo par arrondissement de Montréal, 2018 vs 2023,
à partir des matrices de déplacements (OD) de l'ARTM — ainsi que le secteur
de pondération (intra-arrondissement) affichant la part vélo la plus élevée.

Voir scripts/od_lib.py pour la logique partagée avec
scripts/analyze_modes_secteurs.py (transport collectif, auto, marche, actif).

Contrairement à scripts/update_data.py, ce script N'EST PAS exécuté chaque
semaine : les enquêtes de mobilité ne paraissent que tous les ~5 ans, les
fichiers sources pèsent ~13 Mo chacun et nécessitent openpyxl (dépendance non
présente dans le pipeline hebdomadaire, stdlib-only). On le relance à la main
quand l'ARTM publie une nouvelle édition de l'enquête métropolitaine.

Les deux éditions utilisent le même découpage « secteurs de pondération
SP23 » (l'ARTM a reharmonisé les données 2018 sur les limites 2023), ce qui
rend la comparaison 2018->2023 par secteur authentiquement comparable.

Sources :
  PM23 (2023) : https://donnees.artm.quebec/catalogue/dataset/enquete-metropolitaine-2023-perspectives-mobilite
  EOD18 (2018): https://donnees.artm.quebec/catalogue/dataset/enquete-origine-destination-2018
```

## `scripts/od_lib.py`

```text
Fonctions partagées pour analyser les matrices de déplacements (OD) ARTM par
secteur de pondération / arrondissement de Montréal.

Utilisé par analyze_velo_secteurs.py et analyze_modes_secteurs.py. Pas de
dépendance stdlib-only ici : requiert openpyxl (voir README, section "sourcé
manuellement").
```

- `MIN_OBS_RELIABLE = 30` : En dessous de ce nombre d'observations brutes (non pondérées) cumulées sur un secteur, l'ARTM elle-même considère la cellule peu fiable (voir l'onglet "Documentation" des fichiers matrices : "volumes... en rouge... inférieur à 30 observations"). Même seuil utilisé ici pour exclure les secteurs trop petits de la recherche du "secteur le plus élevé".
- `SECTOR_TO_BOROUGH = {` : Mapping secteur de pondération (SP23) -> arrondissement officiel de la Ville de Montréal. Construit à la main à partir du dictionnaire des 68 secteurs montréalais de l'enquête (onglet "Dictionnaire" des fichiers matrices). Quelques secteurs chevauchent deux limites administratives (ex. 1098 Sud-Ouest/Ville-Marie, 4126 Lachine/Montréal-Ouest, 4135 Pierrefonds/Île-Bizard) : ils sont assignés à l'arrondissement principal nommé dans la description du secteur, pas additionnés deux fois.
- `ensure_matrices_cached()` : Télécharge (ou réutilise le cache) les deux fichiers matrices OD et retourne leurs chemins locaux (2023, 2018).
- `read_sector_names()` : Lit l'onglet Dictionnaire pour obtenir {code SP23: nom descriptif du secteur}.
- `sums_by_sector_multi()` : Un seul passage sur la feuille `donnees_matrices_plates` pour calculer, par secteur d'origine (SP23), la somme pondérée ('pond') et le nombre d'observations brutes ('obs') pour chaque groupe de modes demandé, ainsi que pour le total tous modes (mode 100). Motif = tous les motifs, période = 24h. mode_groups: {nom_groupe: {codes de mode à additionner}} ex. {"auto": {"10", "11"}, "tc": {"20", "30"}} Retourne: ({nom_groupe: (pond_par_secteur, obs_par_secteur)}, (total_pond_par_secteur, total_obs_par_secteur))
- `top_sector()` : Secteur montréalais (SP23) avec la plus haute part pour ce groupe de modes, en excluant les secteurs sous le seuil de fiabilité.
- `for code in SECTOR_TO_BOROUGH:` : restreint aux secteurs de la Ville de Montréal

## `scripts/update_data.py`

```text
Met à jour les données du portail à partir du Pôle de données en mobilité de l'ARTM
(https://donnees.artm.quebec), de Données Québec, de Données Montréal, de la SAAQ
et du flux GBFS de BIXI.

Ce script ne touche jamais data/parts_modales.json : ce fichier contient des
chiffres sourcés manuellement dans les rapports officiels d'enquête de l'ARTM
(publiés tous les ~5 ans), pas des données rafraîchies automatiquement.
```

- `SOURCES = []` : collects {name, dataset_url, fetched_at} for data/meta.json
- `find_resource()` : Return the first resource whose name contains name_contains (case-insens.) and/or whose format matches fmt. Raises if none found.
- `RIDERSHIP_DATASETS = [` : 1. Achalandage (ridership) — STM, RTL, STL, exo, navettes fluviales, régional
- `("achalandage-regional-lie-de-la-region-metropolitaine-de-montreal", "` : (ckan package id, agency label, csv resource name fragment, kind)
- `FARE_CHAINS = {` : 2. Titres de transport — évolution des tarifs Le jeu de données brut compte >1000 produits tarifaires (combinaisons de zones CIT historiques). On ne garde que les passes mensuelles "grand public" (tarif ordinaire), en chaînant les anciens titres TRAM1-4 (jusqu'à la refonte tarifaire de 2021-2022) avec leurs équivalents actuels Zone A/AB/ ABC/ABCD, pour obtenir une série continue 2018 -> aujourd'hui.
- `by_date[date] = montant` : later product name in the list wins on same date
- `TYPE_LABELS = {` : 3. Mesures préférentielles pour autobus (voies réservées, SRB, ...)
- `def build_rev():` : 4. Réseau express vélo (REV) — Montréal
- `def build_velo_mtl_stats():` : 5. Réseau cyclable de l'agglomération de Montréal — stats agrégées seulement (le GeoJSON complet est trop volumineux pour être servi tel quel ; on ne garde que les totaux calculés.)
- `def simplify_geojson(gj, keep_props):` : 6. Terminus métropolitains, stationnements incitatifs, zones tarifaires
- `METRO_LINES = ["Ligne verte", "Ligne orange", "Ligne jaune", "Ligne bl` : 7. Parc automobile — PAS récupéré automatiquement. Le jeu de données SAAQ "Véhicules en circulation" publié sur le Pôle ARTM n'existe qu'en fichiers province-entière par année (un par immatriculation, plusieurs centaines de Mo chacun) : inadapté à un robot hebdomadaire. Les chiffres de parc automobile affichés sur le site viennent plutôt de data/parts_modales.json (faits_saillants_2023), sourcés directement du rapport de l'ARTM, qui cite déjà la SAAQ pour sa propre comparaison.
- `METRO_LINES = ["Ligne verte", "Ligne orange", "Ligne jaune", "Ligne bl` : 8. Métro STM — kilométrage réel des voitures et incidents Fichiers CSV de la STM (séparateur ";", décimales à virgule, milliers avec espace insécable) référencés dans le catalogue ARTM. Le kilométrage est en km-voiture : un train de métro STM compte toujours 9 voitures (MR-73 en 3 éléments de 3, Azur en rame fixe de 9), d'où km-train = km-voiture / 9.
- `text = text[text.index(header_marker):]` : Le CSV des incidents commence par une ligne de note avant l'en-tête.
- `km_line_year = {}` : (ligne, année) -> km-voiture
- `km_mat_month = {}` : (matériel, "AAAA-MM") -> km-voiture
- `km_compo_year = {}` : (composition, matériel, année) -> km-voiture
- `weekday_km = {}` : année -> km-voiture en jour de semaine
- `weekday_dates = {}` : année -> set(dates "Semaine")
- `ytd_suffix = last_month[5:]` : Comparaison à période égale (janvier → dernier mois publié) pour l'année en cours.
- `pannes_par_mkm = {}` : Pannes attribuées au matériel roulant, rapportées au km parcouru sur la même période (les incidents peuvent être publiés avec un décalage).
- `cause_years = [y for y in inc_years if y < inc_last_month[:4]][-3:]` : Causes des incidents de 5 min et plus, sur les 3 dernières années complètes.
- `def build_rem():` : 9. REM — offre planifiée (GTFS)
- `def build_ventes_titres():` : 10. Ventes de titres ARTM (quantités et montants nets, quotidiens)
- `cutoff = last_date[5:]` : même période (1er janvier → dernier jour publié) chaque année
- `VELO_COMPTEUR_YEARS_FROM = 2019` : 11. Compteurs vélo permanents (Eco-Compteur, Ville de Montréal) Fichiers annuels au pas de 15 minutes (~80 Mo chacun). Pour ne pas tout retélécharger chaque semaine, les agrégats mensuels par compteur des années terminées sont gardés dans data/compteurs_velo_cache.json ; seule l'année en cours (et toute année absente du cache) est recalculée.
- `VELO_COMPTEUR_SKIP = {2020, 2021, 2022}` : années pandémiques : pas utiles aux comparaisons affichées
- `VELO_MAX_VARIATION = 60` : % — au-delà, rupture probable (compteur déplacé, en panne, piste refaite)
- `_compteurs_year()` : Agrège un fichier annuel en {compteur: {"mois": {MM: n}, "jours": {MM: nb jours avec données}, "record": [date, n]}}.
- `last_full_month = int(dernier_jour[5:7]) - (0 if dernier_jour[8:] == f` : Dernier mois complet de l'année en cours (pour comparer à période égale).
- `mois_complets()` : Vrai si le compteur a des données ≥ 90 % des jours de chacun des mois.
- `else:` : Don't fail the whole run for partial data — keep whatever succeeded.
