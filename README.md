# 🗺️ Vector Map Server

A portable, Docker-based local vector tile server, powered by **TileServer GL** and **Planetiler**. Designed for developers who need an offline or local map infrastructure.

![Map Preview](images/sample_html.png)

## 🚀 Features

*   **Fast Generation:** Converts Turkey's OSM data to MBTILES in minutes using the Planetiler engine.
*   **Vector Tile Support:** Fully compatible with Mapbox GL JS and MapLibre GL JS.
*   **Plug & Play:** Runs entirely within Docker containers.
*   **Portable:** No system-wide dependencies. Move the project folder to any machine with Docker and start serving.

## 🛠️ Setup Instructions

### 1. Prerequisites
*   **Docker** must be installed and running.
*   Download your OSM data from [Geofabrik](https://download.geofabrik.de/) and place the `.osm.pbf` file in the `asset/` directory.

### 2. Data Conversion (OSM PBF to MBTILES)
To serve the map, you must first convert the raw OSM data into vector tiles. Run the following command from the project root:

```powershell
docker run --rm -v "${PWD}:/data" ghcr.io/onthegomap/planetiler:latest --osm_path=/data/asset/turkey-260326.osm.pbf --output=/data/data/turkey.mbtiles --download
```
*Note: This process may take between 5 to 45 minutes depending on your hardware.*

### 3. Start the Server
Once the conversion is complete, launch the TileServer GL using Docker-Compose:

```bash
docker-compose up -d
```

Your local map server will be available at:
👉 **[http://localhost:8090](http://localhost:8090)**

## 🖥️ Implementation for Developers

You can easily integrate these vector tiles into your web applications using **MapLibre GL JS**:

```javascript
const map = new maplibregl.Map({
    container: 'map',
    style: 'http://localhost:8090/styles/basic-preview/style.json',
    center: [29.0106, 41.0508], // Istanbul
    zoom: 10
});
```

## 📸 Screenshots

| Home Page | Styles Preview |
| :---: | :---: |
| ![Home](images/homepage.png) | ![Styles](images/stylepage.png) |

## 📦 Project Structure

```text
├── asset/          # Source .osm.pbf files
├── data/           # Generated .mbtiles files
├── images/         # Documentation screenshots
├── config.json     # TileServer GL configuration
├── docker-compose.yml
└── index.html      # Sample implementation page
```

## 📄 License
This project is for development purposes. OpenStreetMap data is licensed under [ODbL](https://www.openstreetmap.org/copyright).
