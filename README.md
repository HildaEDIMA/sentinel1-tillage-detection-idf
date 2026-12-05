# Détection du travail du sol par Sentinel-1 en Île-de-France

> Mini-projet exploratoire : dater le travail du sol après la moisson et estimer son intensité à partir de séries temporelles radar Sentinel-1 (VV/VH), en séparant l'effet de la pluie.

**Autrice :** Hildegarde EDIMA BIYENDA, élève ingénieure statisticienne économiste (ENSAE Pierre Ndiaye, Dakar), option data science

**Statut :** en cours (décembre 2026)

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
3. **Détection :** saut local de σ⁰ (parcelle) moins saut régional (ensemble des parcelles de sol nu), pour isoler les événements propres à la parcelle [1, 3].
4. **Filtre pluie :** exclusion des dates précédées de plus de 1 mm de pluie, l'humidité faisant elle aussi monter le signal [3, 4].
5. **Niveaux d'intensité :** caractéristiques des séries (amplitude du saut, variance, rapport VH/VV, date de rupture), puis regroupement non supervisé (k-means). Le nombre de groupes est fixé à 3, le minimum de classes de rugosité utile selon [2], la bande C ne permettant pas une estimation continue fiable.

## 5. Résultats

*À compléter : figures et tableaux.*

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
