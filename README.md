# Cluster Workbench — Spatial Segmentation

[![Windows app](https://img.shields.io/badge/Windows-desktop%20app-blue.svg)](../../releases)
[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

> A focused application for clustering two-dimensional observations and inspecting their geometry.

A **complete desktop application** from the StatLab family. It merges 4 analysis
workflows into one local browser dashboard: choose a module, paste or upload data, run the
analysis, and open a printable HTML report. Everything runs on your machine — no cloud,
no account, no internet connection required.

**Author:** S M Nazmuz Sakib · **Email:** sakibpedia@gmail.com

## Use cases

1. **Customer segmentation** — cluster behavioural features and review the resulting centres.
2. **Spatial planning** — compute a full pairwise distance matrix for depots or sites.
3. **Projection** — find the dominant axis with PCA before visualising the clusters.
4. **Data description** — summarise each coordinate column to check scale differences.

## Download and run

1. Download `cluster-workbench.exe` from the [Releases](../../releases) page.
2. Double-click it. A terminal window prints the dashboard address.
3. Open **http://127.0.0.1:8765** in your browser (or run `cluster-workbench.exe -open` to launch it automatically).
4. Pick a module, paste data into the input box, press **Run analysis**, then **Open report**.

The app is a native Windows executable with an embedded web interface — no Python, no
installer, no external DLLs.

## Included modules

| `kmeans` | K-means clustering — Two clusters from x,y CSV rows |
| `distances` | Distance matrix — Pairwise Euclidean distances |
| `pca` | Principal component — Dominant direction of the point cloud |
| `summary` | Coordinate summary — Descriptive statistics of all numbers |

## Sample data

Each module ships with sample data that loads automatically when selected, so the
application is usable immediately after download.

## Screenshot

![Cluster Workbench — Spatial Segmentation dashboard](docs/preview.png)

## Demo

[StatLab demo video](docs/demo.mp4)

## Build from source

```bash
go test ./...
go build -o cluster-workbench.exe .
```

## Testing

`main_test.go` verifies every bundled module end to end through the JSON API, plus core
statistical functions. Run `go test ./...`.

## License and contact

MIT © S M Nazmuz Sakib (2026) · sakibpedia@gmail.com

