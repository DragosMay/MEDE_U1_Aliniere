# MEDE · U1 · Subgrupuri fenologice în aceeași cultură (porumb, Brașov)

**Întrebare (Q1.3):** parcelele cu aceeași cultură au același calendar fenologic sau se împart în subgrupuri explicate de climă și sol?

**Unitate:** parcelă × an (porumb, 2021–2024). **Pas de timp:** decadă (10 zile), sezon 1 iunie – 28 octombrie.

## Surse
- **DACIA5** (Zenodo 14915950): imagini Sentinel-2 L2A cu 12 benzi la 10 m și poligoane de parcele cu etichete de cultură, 2020–2024. NDVI mediu pe parcelă (buffer −10 m, filtru de nori pe banda albastră). Corecție de offset: din 2022-01-25 se scade 1000 din DN (baseline de procesare 04.00).
- **ERA5 / ERA5-Land** via Open-Meteo: temperatură, precipitații, umiditatea solului (0–7 cm), zilnic 2020–2024, agregat pe decade. Precipitațiile vin din ERA5 (celulă 0,25°), restul din ERA5-Land (~9 km).

## Fișiere
- `U1_notebook_CP4.ipynb` — pipeline complet: extragere NDVI → aliniere pe decade → trăsături (S2, meteo, combinat) → CP3 (PCA vs. UMAP) → CP4 (clustering, anomalii, ablații).
- `meteo_brasov_clean.csv` — meteo zilnic curățat (`date, temp_C, temp_max, temp_min, soil_m3m3, precip_mm`).
- `cp3_tabel_principal.csv`, `cp4_*.csv`, `cp4_raport.txt`, `cp4_figura_centrala.png` — rezultate.

## Cum se rulează
1. Pe Kaggle: adaugă datasetul DACIA5 și `meteo_brasov_clean.csv`; setează `ROOT` în celula 0a.
2. Rulează celulele în ordine. `MAX_IMAGES = None` (toate imaginile).
3. Setări folosite: `CROP='Corn'`, `SEASON=range(16,31)`, `MIN_OBS=6`, `MAX_GAP=60`, `K=3`, `NN=3`, `NC=3`, 5 seed-uri, bootstrap 200.

## Limite declarate
Număr mic de observații (44 parcele-an), un singur sit, meteo grosier (aceeași valoare pentru toate parcelele dintr-un an), interpolare liniară pe pauze de până la 60 de zile.
