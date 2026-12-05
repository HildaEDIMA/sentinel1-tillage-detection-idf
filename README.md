# Détection du travail du sol par Sentinel-1 en Île-de-France

> Mini-projet exploratoire : dater et caractériser le travail du sol après la moisson à partir de séries temporelles radar Sentinel-1 (VV/VH), en séparant l'effet de la pluie.

**Autrice :** Hildegarde EDIMA BIYENDA, élève ingénieure statisticienne économiste (ENSAE Pierre Ndiaye, Dakar), option data science
**Statut :** en cours (décembre 2026)

---

## 1. Question

Peut-on repérer, parcelle par parcelle, les dates de travail du sol entre la moisson et le semis d'automne à partir de la rétrodiffusion Sentinel-1, en écartant les hausses du signal dues à la pluie, puis regrouper les parcelles en classes d'intensité de travail du sol ?

## 2. Zone et période d'étude

- **Zone :** Seine-et-Marne (77), Île-de-France
- **Parcelles :** 30 à 50 parcelles de blé tendre d'hiver du Registre parcellaire graphique (RPG)
- **Période :** 1er juillet au 30 novembre (moisson → semis d'automne)

## 3. Données

| Donnée | Source | Usage |
|---|---|---|
| Sentinel-1 GRD, σ⁰ VV et VH | Google Earth Engine (COPERNICUS/S1_GRD) | signal radar, une seule orbite relative |
| Sentinel-2, NDVI | Google Earth Engine (COPERNICUS/S2_SR_HARMONIZED) | périodes de sol nu (NDVI < 0,3) |
| ERA5-Land, précipitations journalières | Google Earth Engine (ECMWF/ERA5_LAND/DAILY_AGGR) | filtre pluie |
| RPG | IGN (data.gouv.fr) | contours et cultures des parcelles |

## 4. Méthode

1. **Extraction par parcelle :** moyenne de σ⁰ en valeurs linéaires sur les pixels de la parcelle (marge intérieure de 10 m), puis conversion en dB (Bazzi et al., 2020).
2. **Sol nu :** sélection des dates où le NDVI est inférieur à 0,3.
3. **Détection :** saut local de σ⁰ (parcelle) moins saut régional (ensemble des parcelles de sol nu), pour isoler les événements propres à la parcelle (Bazzi et al., 2020).
4. **Filtre pluie :** exclusion des dates précédées de plus de 1 mm de pluie, l'humidité faisant elle aussi monter le signal.
5. **Classification exploratoire :** caractéristiques des séries (amplitude du saut, variance, rapport VH/VV, date de rupture), puis k-means en 3 classes, le nombre minimal de classes de rugosité utile selon Baghdadi et al. (2018).

## 5. Résultats

*À compléter : figures et tableaux.*

## 6. Limites et incertitudes

- Pas de vérité terrain sur les dates de travail du sol : la validation reste indirecte (cohérence avec le NDVI et le calendrier agricole).
- La bande C sature au-delà d'environ 3 cm de rugosité (Baghdadi et al., 2018).
- Le labour, le hersage et le roulage ne sont pas distingués.
- La cohérence interférométrique, utile pour détecter le travail du sol, n'est pas disponible dans Google Earth Engine (données SLC).

## 7. Perspectives

- Avec des données d'enquête (par exemple le réseau SCARABEE), passer à une classification supervisée et évaluable.
- Ajouter la cohérence interférométrique calculée à partir des images SLC.
- Transférer la méthode à d'autres contextes, par exemple le bassin arachidier au Sénégal.

## 8. Reproduire

```bash
pip install -r requirements.txt
```
Puis exécuter les notebooks dans l'ordre : `01_donnees`, `02_detection`, `03_classification`.

## 9. Références

- Bazzi H., Baghdadi N., Fayad I., Zribi M., Belhouchette H., Demarez V. (2020). Near Real-Time Irrigation Detection at Plot Scale Using Sentinel-1 Data. *Remote Sensing*, 12(9), 1456.
- Baghdadi N. et al. (2018). Potential of Sentinel-1 Images for Estimating the Soil Roughness over Bare Agricultural Soils. *Water*, 10(2), 131.
- Baladi (2025). *Soil tillage detection performances using Sentinel time series and Copernicus product in Wallonia*. Mémoire de master, UCLouvain.
