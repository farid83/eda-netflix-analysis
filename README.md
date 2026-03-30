# Analyse exploratoire du catalogue Netflix 🎬

> Exploration et visualisation de 8790 titres Netflix
> pour identifier les tendances du catalogue mondial.

## Objectif

Analyser la composition du catalogue Netflix : répartition films/séries,
pays producteurs, évolution temporelle, genres dominants et classifications.

## Résultats clés

- 📊 **70% de films** vs 30% de séries dans le catalogue
- 🌍 **Les États-Unis dominent** avec 3681 titres (3,5x plus que l'Inde)
- 📈 **Pic d'ajouts en 2019** avec 2016 nouveaux titres
- 🎭 **International Movies** est le genre le plus représenté (2752 titres)
- 🔞 **70% du catalogue est classifié adulte** (TV-MA, TV-14, R)

## Visualisations

![Répartition Films vs Séries](images/01_films_vs_series.png)
![Top 10 pays producteurs](images/02_top_pays.png)
![Évolution annuelle](images/03_evolution_annuelle.png)
![Top 10 genres](images/04_top_genres.png)
![Classifications](images/05_ratings.png)

## Stack technique

- Python 3.13
- Pandas — nettoyage et analyse
- Matplotlib / Seaborn — visualisations
- Jupyter Notebook — environnement d'analyse

## Structure du projet
```
projet_eda_netflix/
├── data/
│   └── netflix_titles.csv
├── notebooks/
│   └── 01_eda_netflix.ipynb
├── images/
│   ├── 01_films_vs_series.png
│   ├── 02_top_pays.png
│   ├── 03_evolution_annuelle.png
│   ├── 04_top_genres.png
│   └── 05_ratings.png
└── README.md
```

## Lancer le projet
```bash
pip install pandas matplotlib seaborn notebook
jupyter notebook notebooks/01_eda_netflix.ipynb
```