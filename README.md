# Deezer Social Network: Graph Analysis

**GEMSEC Dataset Exploration** - PySpark & GraphFrames

## Overview

Comprehensive analysis of the GEMSEC Deezer social network dataset using Apache Spark and GraphFrames. This project explores friendship graphs and music genre preferences for users from three European countries (Romania, Croatia, Hungary).

## Contents

### Notebooks

- **DEEZER_GRAPH_ANALYSIS.ipynb** - Main analysis pipeline
  - Data loading (edges and genres)
  - GraphFrame construction
  - User analysis (degree, triangles, clustering, PageRank)
  - Genre analysis
  - Combined user & genre analysis

### Datasets

Located in `datasets/gemsec_deezer/`:

- `RO_edges.csv`, `HR_edges.csv`, `HU_edges.csv` - Friendship pairs per country
- `RO_genres.json`, `HR_genres.json`, `HU_genres.json` - User genre preferences
- `dataset_descriptions.txt` - Dataset metadata

**Source:** Rozemberczki et al. (2018) — *GEMSEC: Graph Embedding with Self Clustering*

## Requirements

- Python 3.10+
- Apache Spark 3.5+
- See `requirements.txt` for all dependencies

## Installation

```bash
# Install dependencies
pip install -r requirements.txt

# Start Jupyter
jupyter notebook
```

## Usage

Open `notebooks/DEEZER_GRAPH_ANALYSIS.ipynb` in Jupyter and run all cells sequentially.

**Note:** The first run may take several minutes as Spark initializes and processes the datasets.

## Project Info

- **Course:** Big Data Analytics (2025/2026)
- **Institution:** Master in Data Science and Advanced Analytics - Nova Information Management School
- **Dataset:** GEMSEC - Graph Embedding with Self Clustering
