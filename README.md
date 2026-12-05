# Détection du travail du sol par Sentinel-1 en Île-de-France

> Mini-projet exploratoire : dater le travail du sol après la moisson et estimer son intensité à partir de séries temporelles radar Sentinel-1 (VV/VH), en séparant l'effet de la pluie.

**Autrice :** Hildegarde EDIMA BIYENDA, élève ingénieure statisticienne économiste (ENSAE Pierre Ndiaye, Dakar), option data science

**Statut :** première version terminée (décembre 2026)

---

## Pourquoi ce projet

Mes cours de statistique exploratoire spatiale, de data science spatiale et de SIG à l'ENSAE m'ont initiée à l'analyse de données géolocalisées. En m'intéressant ensuite au suivi des pratiques agricoles par télédétection, j'ai voulu comprendre comment un satellite radar pouvait « voir » le travail du sol. J'ai alors suivi la formation *Echoes in Space* (ESA, DLR, Université de Iéna), où j'ai appris que la rétrodiffusion en bande C est très sensible à la rugosité de surface, mais aussi à l'humidité du sol. Cela m'a amenée à lire des travaux sur la sensibilité du signal Sentinel-1 aux caractéristiques des sols agricoles [2, 4], sur la détection des irrigations, où le travail du sol apparaît comme une source de fausses détections [1], et sur la détection du travail du sol en Wallonie [3]. Ce mini-projet en prend le contre-pied : faire du travail du sol le signal recherché, et de la pluie le facteur de confusion à écarter.

## 1. Question

À partir des séries temporelles Sentinel-1 (VV et VH) de parcelles de blé en Seine-et-Marne :

1. **peut-on dater le travail du sol entre la moisson et le semis d'automne, en distinguant les hausses de rétrodiffusion dues à la rugosité de celles dues à la pluie ?**
2. **l'ampleur et la forme de ces hausses permettent-elles de distinguer différents niveaux d'intensité du travail du sol entre les parcelles ?**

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
3. **Détection :** saut de σ⁰ entre deux acquisitions retenues successives d'une parcelle, moins la médiane des sauts de toutes les parcelles à la même date [1, 3]. Une hausse est retenue quand ce résidu dépasse 2 écarts-types robustes en VV et en VH à la fois.
4. **Filtre pluie :** exclusion des acquisitions précédées de plus de 1 mm de pluie le jour même ou la veille, l'humidité faisant elle aussi monter le signal [3, 4].
5. **Niveaux d'intensité :** amplitude du saut en VV et en VH et persistance de la hausse sur 30 jours, puis regroupement non supervisé (k-means) de 2 à 4 groupes, 3 étant le minimum de classes de rugosité utile selon [2].

## 5. Résultats

### Données retenues

| | |
|---|---|
| Acquisitions Sentinel-1 | 36, sur 3 orbites (59, 110, 161) |
| Parcelles de blé tendre | 50 |
| Acquisitions sans pluie (≤ 1 mm le jour même et la veille) | 14 sur 36 |
| Observations en sol nu et sans pluie | 351, sur 49 parcelles |

### Datation du travail du sol

<p align="center"><img src="figures/residus_vv_vh.png" width="420" alt="Sauts de VV et de VH propres à chaque parcelle"></p>

*Figure 1. Saut de σ⁰ entre deux acquisitions retenues successives, moins le saut médian de toutes les parcelles à la même date, en VV et en VH. Les tirets marquent ±2 écarts-types robustes (2,6 dB en VV, 2,4 dB en VH) ; en orange, les hausses qui dépassent le seuil dans les deux polarisations.*

- **13 hausses** propres à une parcelle, sur **12 parcelles**, entre début août et fin octobre.
- Le même critère appliqué aux baisses en trouve **7**. Si ces baisses mesurent le bruit, environ la moitié des hausses pourraient aussi en relever.
- La date n'est connue qu'à l'intervalle près entre deux acquisitions retenues : de **3 jours à près de deux mois** selon la parcelle, la pluie écartant la plupart des dates.

<p align="center"><img src="figures/exemples_detection.png" width="760" alt="Séries de VV pour trois parcelles avec les hausses détectées"></p>

*Figure 2. VV normalisé à 40° pour trois parcelles. En gris, toutes les acquisitions ; en bleu, celles en sol nu et sans pluie ; la bande orange couvre l'intervalle où se situe la hausse détectée.*

### Niveaux d'intensité

<p align="center"><img src="figures/groupes_intensite.png" width="420" alt="Amplitude et persistance des hausses par groupe"></p>

*Figure 3. Amplitude du saut de VV et persistance de la hausse (écart de VV à la médiane régionale sur les 30 jours suivants, moins le même écart sur les 30 jours précédents), par groupe issu du k-means.*

| Groupe | Hausses | Saut VV (dB) | Saut VH (dB) | Persistance VV (dB) | Profil |
|---|---|---|---|---|---|
| 2 | 7 | 3,1 | 3,4 | 2,4 | modéré et durable |
| 0 | 3 | 4,1 | 3,4 | 2,4 | fort en VV et durable |
| 1 | 3 | 3,1 | 4,6 | 0,0 | fort en VH et passager |

Les groupes sont peu séparés (silhouette de 0,26 à 0,35 pour 2 à 4 groupes). Le profil « passager » peut venir d'un travail du sol léger comme d'un effet d'humidité : avec 13 hausses, ce regroupement reste exploratoire.

### En résumé

Sentinel-1 laisse voir des hausses de rugosité datables à quelques jours près quand des acquisitions sans pluie se suivent. En automne, la pluie fréquente limite beaucoup cette datation, et la distinction de niveaux d'intensité reste fragile sur un échantillon de cette taille. Le détail des calculs est dans `notebooks/02_detection.ipynb` et `notebooks/03_classification.ipynb`.

## 6. Limites et incertitudes

- Pas de vérité terrain sur les dates de travail du sol : la validation reste indirecte (cohérence avec le NDVI et le calendrier agricole).
- La bande C sature au-delà d'environ 3 cm de rugosité [2].
- Le labour, le hersage et le roulage ne sont pas distingués [3].
- La cohérence interférométrique, utile pour détecter le travail du sol, n'est pas disponible dans Google Earth Engine (données SLC).

## 7. Perspectives

- Avec des données d'enquête sur les pratiques agricoles, passer à une classification supervisée et évaluable.
- Ajouter la cohérence interférométrique calculée à partir des images SLC.
- Transférer la méthode à d'autres contextes, par exemple le bassin arachidier au Sénégal.

## 8. Reproduire

```bash
pip install -r requirements.txt
```

Puis exécuter les notebooks du dossier `notebooks/` dans l'ordre : `01_donnees`, `02_detection`, `03_classification`.

## 9. Références

[1] Bazzi H., Baghdadi N., Fayad I., Zribi M., Belhouchette H., Demarez V. (2020). Near Real-Time Irrigation Detection at Plot Scale Using Sentinel-1 Data. *Remote Sensing*, 12(9), 1456.

[2] Baghdadi N., El Hajj M., Choker M., Zribi M., Bazzi H., Vaudour E., Gilliot J.-M., Ebengo D. M. (2018). Potential of Sentinel-1 Images for Estimating the Soil Roughness over Bare Agricultural Soils. *Water*, 10(2), 131.

[3] Baladi (2025). *Soil tillage detection performances using Sentinel time series and Copernicus product in Wallonia*. Mémoire de master, UCLouvain.

[4] Bousbih S., Zribi M., Lili-Chabaane Z., Baghdadi N., El Hajj M., Gao Q., Mougenot B. (2017). Potential of Sentinel-1 Radar Data for the Assessment of Soil and Cereal Cover Parameters. *Sensors*, 17(11), 2617.
