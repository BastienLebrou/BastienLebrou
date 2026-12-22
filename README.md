<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Bastien Lebrou. Géomatique, Python et IA, à Lyon. Trois couches réelles de ScruTech empilées : vitesse du NDVI, tendance significative, priorité écologique." width="100%">
</picture>

Je conçois des outils qui répondent à une question de territoire : où installer, où agir, qu'est-ce qui change. Je pose la méthode, j'écris le code et j'affiche les limites du résultat.

## Réalisations

<table>
<tr>
<td width="48%"><a href="https://github.com/BastienLebrou/portefolio_project"><img src="assets/scrutech.jpg" alt="Carte des tendances de végétation en Isère : hausse en vert, déclin en bordeaux"></a></td>
<td>

### [ScruTech](https://github.com/BastienLebrou/portefolio_project)

**Une zone en entrée, des cartes prêtes pour QGIS en sortie.** Végétation, sécheresse, continuités écologiques, risque incendie : un outil par question, sur un socle commun.

16 algorithmes dans l'extension QGIS, plus de 200 tests, code ouvert.

`Sentinel-2` `STAC` `GeoPandas` `DuckDB` `PyQGIS`

</td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/radar-bess-dark.svg"><img src="assets/radar-bess-light.svg" alt="19 313 parcelles interrogées, 894 sites candidats, 5 sites retenus par l'optimisation"></picture></td>
<td>

### Radar BESS

**Où installer un stockage d'électricité par batteries ?** Cadastre, contraintes, réseau et accès sont croisés dans un score explicable, puis une optimisation choisit le portefeuille de sites.

Test sur cadastre IGN réel, avec des postes électriques de démonstration. Dépôt privé.

`Shapely` `rasterio` `PuLP` `API IGN` `Géorisques`

</td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ia-locale-dark.svg"><img src="assets/ia-locale-light.svg" alt="Un agent local propose, des règles testées calculent, un humain valide ou refuse"></picture></td>
<td>

### Application métier et IA locale

**L'IA propose, un humain valide.** Une application de bureau, huit agents aux droits limités et des modèles qui tournent sur le poste : les données n'en sortent pas vers une IA distante.

Plus de 2 000 tests, base partagée entre postes, mises à jour signées. Dépôt privé.

`Python` `Ollama` `RAG` `MariaDB` `JavaScript`

</td>
</tr>
</table>

## Ce que je sais faire, avec le code

| | Méthode | À voir |
|---|---|---|
| **Télédétection** | Séries Sentinel-2, tendances de Mann-Kendall, pente de Sen, ruptures | [VegeVigie](https://github.com/BastienLebrou/portefolio_project/tree/main/scrutech/packages/vegevigie) |
| **Aide à la décision** | Exclusions, pondération, score lisible par un non-spécialiste | [Écobuage](https://github.com/BastienLebrou/portefolio_project/tree/main/scrutech/packages/ecobuage) |
| **Analyse spatiale** | Maille H3, croisement d'enjeux, priorisation | [Biotrame](https://github.com/BastienLebrou/portefolio_project/tree/main/scrutech/packages/biotrame) |
| **Détection de changement** | Empreintes satellite annuelles, distance cosinus, forêt aléatoire | [AlphaEarth](https://github.com/BastienLebrou/portefolio_project/tree/main/scrutech/packages/alphaearth) |
| **Outils pour les équipes** | Extension QGIS, interface en un clic | [Extension ScruTech](https://github.com/BastienLebrou/portefolio_project/tree/main/scrutech/plugins/qgis) |

## Ma façon de travailler

- **Une question par outil.** Si la question n'est pas claire, le code attend.
- **Un résultat se vérifie.** Sources, tests et chiffres datés, y compris quand ils déçoivent.
- **L'IA accélère, je contrôle.** Je développe avec Claude Code, je relis et je corrige. Sur Radar BESS, la première carte notait à l'identique des parcelles voisines : j'ai revu les critères.

Master GEOÏDES, Université Grenoble Alpes. Du terrain naturaliste au code, en passant par l'urbanisme et l'énergie.

[LinkedIn](https://www.linkedin.com/in/bastien-lebrou-9b5aa2226) · [E-mail](mailto:bastien.lebrou1@gmail.com)

<sub>Couches de l'accroche : sorties de ScruTech sur une zone test en Isère, données Sentinel-2, recadrées pour l'illustration.</sub>
