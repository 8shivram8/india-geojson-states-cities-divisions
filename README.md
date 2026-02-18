# 🇮🇳 India Administrative Boundaries GeoJSON Dataset

This repository provides a comprehensive GeoJSON dataset of India's administrative boundaries, including country, states, cities, and divisions. The dataset is designed for GIS analysis, cartography, web mapping, and geospatial applications.

---

## 📌 Features

- Full India country boundary
- State boundaries with state names
- City locations with city names
- Administrative division boundaries
- Clean and structured GeoJSON format
- Ready to use in GIS and web mapping applications

---

---

## 🖼 Preview

![India Map Preview](preview/india_preview.png)

---

## 🛠 Compatibility

These GeoJSON files are compatible with:

- QGIS
- ArcGIS
- Leaflet
- Mapbox
- OpenLayers
- Python (GeoPandas)
- Web GIS applications

---

## 🌐 Coordinate Reference System (CRS)

- EPSG:4326 — WGS 84 (Latitude/Longitude)

---

## ▶ How to Use

### In QGIS:

1. Open QGIS
2. Go to Layer → Add Layer → Add Vector Layer
3. Select any GeoJSON file from the `geojson` folder
4. Click Open

### In Web Maps (Leaflet example):

```javascript
L.geoJSON(indiaGeoJson).addTo(map);
