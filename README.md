<p align="center"><img src="figures/logo.svg" width="110" alt=""></p>

# Détection du travail du sol par Sentinel-1 en Île-de-France

> Mini-projet exploratoire : dater le travail du sol après la moisson à partir de séries temporelles radar Sentinel-1 (VV/VH), en séparant l'effet de la pluie.

**Autrice :** Hildegarde EDIMA BIYENDA, élève ingénieure statisticienne économiste (ENSAE Pierre Ndiaye, Dakar), option data science

---

## Pourquoi ce projet

Mes cours de statistique exploratoire spatiale, de data science spatiale et de SIG à l'ENSAE m'ont initiée à l'analyse de données géolocalisées. En m'intéressant ensuite au suivi des pratiques agricoles par télédétection, j'ai voulu comprendre comment un satellite radar pouvait « voir » le travail du sol. J'ai alors suivi la formation *Echoes in Space* (ESA, DLR, Université de Iéna), où j'ai appris que la rétrodiffusion en bande C est très sensible à la rugosité de surface, mais aussi à l'humidité du sol. Cela m'a amenée à lire des travaux sur la sensibilité du signal Sentinel-1 aux caractéristiques des sols agricoles [2, 4], sur la détection des irrigations, où le travail du sol apparaît comme une source de fausses détections [1], et sur la détection du travail du sol en Wallonie [3]. Ce mini-projet en prend le contre-pied : faire du travail du sol le signal recherché, et de la pluie le facteur de confusion à écarter.

## 1. Question

À partir des séries temporelles Sentinel-1 (VV et VH) de parcelles de blé en Seine-et-Marne, **peut-on dater le travail du sol entre la moisson et le semis d'automne, en distinguant les hausses de rétrodiffusion dues à la rugosité de celles dues à la pluie ?**

## 2. Zone et période d'étude

- **Zone :** Seine-et-Marne (77), Île-de-France, l'une des grandes régions céréalières françaises
- **Parcelles :** 50 parcelles de blé tendre d'hiver d'au moins 5 ha, tirées au hasard dans une fenêtre de 11 × 11 km de la Brie (RPG 2024)
- **Période :** 1er juillet au 30 novembre (moisson → semis d'automne)

## 3. Données

| Donnée | Source | Usage |
|---|---|---|
| Sentinel-1 GRD, σ⁰ VV et VH | Google Earth Engine (COPERNICUS/S1_GRD) | signal radar ; trois orbites relatives (59, 110, 161), soit une acquisition tous les 4 jours environ |
| Sentinel-2, NDVI | Google Earth Engine (COPERNICUS/S2_SR_HARMONIZED) | périodes de sol nu (NDVI < 0,3) |
| ERA5-Land, précipitations journalières | Google Earth Engine (ECMWF/ERA5_LAND/DAILY_AGGR) | filtre pluie |
| RPG | IGN, Géoplateforme (WFS) | contours et cultures des parcelles |

## 4. Méthode

1. **Extraction par parcelle :** moyenne de σ⁰ en valeurs linéaires sur les pixels de la parcelle (marge intérieure de 10 m), puis conversion en dB [1]. Pour combiner les trois orbites, σ⁰ est ramené à 40° d'incidence par une correction en cos²θ.
2. **Sol nu :** sélection des dates où le NDVI est inférieur à 0,3 [3].
3. **Filtre pluie :** exclusion des acquisitions précédées de plus de 1 mm de pluie le jour même ou la veille, l'humidité faisant elle aussi monter le signal [3, 4].
4. **Détection :** saut de σ⁰ entre deux acquisitions retenues successives d'une parcelle, moins la médiane des sauts de toutes les parcelles à la même date [1, 3]. Une hausse est retenue quand ce résidu dépasse 2 écarts-types robustes en VV et en VH à la fois.

## 5. Résultats

### Données retenues

| | |
|---|---|
| Acquisitions Sentinel-1 | 36, sur 3 orbites (59, 110, 161) |
| Parcelles de blé tendre | 50 |
| Acquisitions sans pluie (≤ 1 mm le jour même et la veille) | 14 sur 36 |
| Observations en sol nu et sans pluie | 351, sur 49 parcelles |

### Hausses détectées

| | |
|---|---|
| Sauts calculés | 302, séparés de 5 jours en médiane |
| Seuils (2 écarts-types robustes) | 2,6 dB en VV, 2,4 dB en VH |
| Hausses retenues | 13, sur 12 parcelles |
| Période des hausses | début août à fin octobre |
| Baisses de même amplitude | 7 |
| Précision de la date | 3 à 53 jours selon la parcelle |

<p align="center"><img src="figures/residus_vv_vh.png" width="420" alt="Sauts de VV et de VH propres à chaque parcelle"></p>

*Figure 1. Saut de σ⁰ entre deux acquisitions retenues successives, moins le saut médian de toutes les parcelles à la même date, en VV et en VH. Les tirets marquent ±2 écarts-types robustes ; en orange, les hausses qui dépassent le seuil dans les deux polarisations.*

<p align="center"><img src="figures/exemples_detection.png" width="760" alt="Séries de VV pour trois parcelles avec les hausses détectées"></p>

*Figure 2. VV normalisé à 40° pour trois parcelles. En gris, toutes les acquisitions ; en bleu, celles en sol nu et sans pluie ; la bande orange couvre l'intervalle où se situe la hausse détectée.*

### Réponse à la question

Oui, en partie. Une fois retirés l'effet de la pluie et ce qui touche toute la zone à la fois, Sentinel-1 fait apparaître des hausses de rétrodiffusion propres à certaines parcelles, simultanées en VV et en VH comme on l'attend d'une hausse de rugosité, et concentrées entre août et octobre, période des déchaumages et de la préparation des semis.

Deux limites pèsent sur ce résultat. Les baisses de même amplitude, que le travail du sol n'explique pas, sont presque deux fois moins nombreuses que les hausses : une part importante des détections peut relever du bruit. Et la pluie fréquente de l'automne écarte la plupart des acquisitions, si bien que la date n'est connue qu'à quelques jours près pour certaines parcelles et à près de deux mois pour d'autres.

Le détail des calculs est dans `notebooks/02_detection.ipynb`.

## 6. Limites et incertitudes

- Échantillon restreint : sur 50 parcelles, 12 seulement présentent une hausse détectée. C'est trop peu pour distinguer, par une classification, des niveaux d'intensité du travail du sol.
- Pas de vérité terrain sur les dates de travail du sol : la validation reste indirecte (cohérence avec le NDVI et le calendrier agricole).
- La bande C sature au-delà d'environ 3 cm de rugosité [2].
- Le labour, le hersage et le roulage ne sont pas distingués [3].
- La cohérence interférométrique, utile pour détecter le travail du sol, n'est pas disponible dans Google Earth Engine (données SLC).

## 7. Perspectives

- Valider les dates détectées avec des données d'enquête sur les pratiques agricoles.
- Caractériser l'intensité du travail du sol (amplitude et persistance des hausses) sur un échantillon plus large.
- Ajouter la cohérence interférométrique calculée à partir des images SLC.
- Transférer la méthode à d'autres contextes, par exemple le bassin arachidier au Sénégal, sous réserve de disposer de contours de parcelles comparables au RPG, d'informations sur les cultures et de relevés de terrain pour valider les dates détectées.

## 8. Reproduire

```bash
pip install -r requirements.txt
```

Puis exécuter les notebooks du dossier `notebooks/` dans l'ordre : `01_donnees`, qui demande un compte Google Earth Engine, puis `02_detection`, qui lit les données directement dans ce dépôt.

## 9. Références

[1] Bazzi H., Baghdadi N., Fayad I., Zribi M., Belhouchette H., Demarez V. (2020). Near Real-Time Irrigation Detection at Plot Scale Using Sentinel-1 Data. *Remote Sensing*, 12(9), 1456.

[2] Baghdadi N., El Hajj M., Choker M., Zribi M., Bazzi H., Vaudour E., Gilliot J.-M., Ebengo D. M. (2018). Potential of Sentinel-1 Images for Estimating the Soil Roughness over Bare Agricultural Soils. *Water*, 10(2), 131.

[3] Baladi (2025). *Soil tillage detection performances using Sentinel time series and Copernicus product in Wallonia*. Mémoire de master, UCLouvain.

[4] Bousbih S., Zribi M., Lili-Chabaane Z., Baghdadi N., El Hajj M., Gao Q., Mougenot B. (2017). Potential of Sentinel-1 Radar Data for the Assessment of Soil and Cereal Cover Parameters. *Sensors*, 17(11), 2617.
