# Sting-Sense: bus route ride and traffic mapping

Sting-Sense maps ride quality and traffic congestion on Georgia Tech Stinger
bus routes. This repository is the analysis half of the project: a Streamlit
app and scripts that turn per-route CSV telemetry into Folium maps, and the
web map behind the live demo. The data comes from companion Zephyr RTOS
firmware on Actinius Icarus (nRF9160) boards mounted on the buses, which
samples accelerometer and GPS readings and uploads them over LTE
([kpatherya/bus-rtos](https://github.com/kpatherya/bus-rtos)). The same fleet
telemetry is the deployment used to evaluate
[Flash-Fusion](https://github.com/kpatherya/flash-fusion)
([arXiv:2511.11885](https://arxiv.org/abs/2511.11885)).

Kausar Patherya built both halves of Sting-Sense with Prof. Ashutosh Dhekne
(WiSciTech Lab, Georgia Tech), starting as a CS 8903 Special Problems project.

Live demo: [sting-sense.vercel.app](https://sting-sense.vercel.app/) ·
Project page: [kausarpatherya.com](https://kausarpatherya.com/projects/sting-sense/index.html) ·
Write-up: [MCI bus analytics](https://kausarpatherya.com/2024/12/13/mci-bus-analytics/index.html)

## Install

Python 3.11 or newer (pandas 3 needs 3.11). The route CSVs in `real_data/`
are stored with [Git LFS](https://git-lfs.com/); without it they are small
pointer files and the app fails with `KeyError: 'latitude'`.

```bash
git lfs install
git clone https://github.com/kpatherya/sting-sense.git
cd sting-sense
git lfs pull                 # fetches real_data/*.csv
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The pip install was verified on Python 3.11. `git lfs pull` was not: the
audit machine could not reach GitHub's LFS storage.

## Minimal run

```bash
streamlit run bus_routes_app.py
```

Run it from the repository root (the CSV paths are relative). Open
`http://localhost:8501`, pick a route and an hour, and the map shows route
segments coloured by congestion (1 none to 5 heavy, grey for no data) with the
point count and mean, max and min congestion below it. This was verified with
synthetic CSVs in the same format, not with the LFS data.

Each `real_data/*_traffic_*.csv` needs the columns `time`, `latitude`,
`longitude`, `est_time` (`HH:MM:SS`) and `traffic_congestion`.

## Web map (live demo)

`map/` is an Express server that serves `map/public/index.html` (a Leaflet map
over `bus_route_with_clusters.geojson`) and two endpoints that ask Groq's
`groq/compound` model for route summaries. It is deployed on Vercel with
`map/vercel.json`.

```bash
cd map
npm ci                                # Node 22
echo "GROQ_API_KEY=..." > .env        # optional; without it the AI panels return an error
npm start                             # http://localhost:3000
```

Verified without a key: the map page, the GeoJSON and `/api/health` load; the
AI summaries were not tested. `sdk/groq-sdk/index.js` is a one-off Groq test
script (`cd sdk/groq-sdk && npm ci && node index.js`, needs `GROQ_API_KEY`).

## Static map scripts

These write a timestamped HTML map to `bus_maps/` (override with
`BUS_MAPS_DIR`). Their input files are not in the repository:

| Script | Reads |
| --- | --- |
| `all_routes_viz.py` | `real_data/{blue,red,green,gold}_road_all.csv` (`time`, `latitude`, `longitude`, `road_condition`) |
| `all_routes_traffichourfilter.py` | `real_data/{blue,red,green,gold}_traffic.csv` |
| `all_routes_timeseries.py` | `condensed/{blue,red,green,gold}_timeseries.csv` |

`all_routes_viz.py` was run on synthetic input; the other two were not run.

## Repository layout

```
bus_routes_app.py        Streamlit app (route and hour filter)
all_routes_*.py          static Folium map generators
real_data/               per-route congestion CSVs (Git LFS)
map/                     Express + Leaflet web map deployed on Vercel
sdk/groq-sdk/            Groq API test script
index.html               a previously generated Folium map
```

## Citation

See [CITATION.cff](CITATION.cff).

## License

MIT. See [LICENSE](LICENSE).
