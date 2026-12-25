# Daniel Minaya

**Data Engineer** · Santiago, Chile

Civil Mathematical Engineer and Master's in Data Science graduate from [University of Chile](https://uchile.cl/english). I design data systems that are modular, maintainable and solve real problems, whether that's a production pipeline integrating a dozen sources into a consolidated database, a spatial query engine for territorial analysis, or an open source tool for the remote sensing community.

---

## Experience

**[Nubox](https://www.nubox.com/)** · Data Engineer · Dec 2026 – present

**[In-Data](https://in-data.cl/)** · Data Engineer · Dec 2024 – Nov 2026

Built end-to-end data infrastructure with a high degree of autonomy, from multi-source ingestion pipelines and Airflow orchestration to relational modeling and geospatial data with PostGIS.

- Integrated heterogeneous data sources (REST APIs, AJAX scraping, public datasets, satellite imagery) into consolidated, production-ready databases across multiple projects
- Built a PostgreSQL + PostGIS database to consolidate real estate transactions in Chile, enabling spatial queries
- Developed a configurable data observability system with automated HTML reports and role-based alerting, backed up to AWS S3
- Built time-series deep learning models for construction state classification from satellite imagery: three variants sharing a common architecture (image encoder → LSTM → CRF), differing in their encoder (pixel statistics, Pixel Set Encoder, CNN), unified under a base class with pluggable encoders and a shared training pipeline
- Built production scrapers combining REST APIs, Playwright interception, and stateful AJAX scraping (ASP.NET ViewState parsing via `requests`) for sources with no public API

---

## Tech Stack

- **Languages:** Python, SQL, R, Julia
- **Data engineering:** Airflow, dbt, dbt-core, Apache Iceberg, DuckDB, Harlequin, Docker, Git
- **Data formats & validation:** Parquet, JSON, CSV, Pydantic
- **Databases:** PostgreSQL + PostGIS, MySQL, MongoDB, SQLAlchemy, Firestore
- **AWS:** S3, Glue, Glue Data Catalog, Lambda, Athena, EventBridge, Step Functions, CloudWatch, SageMaker Unified Studio, boto3
- **Google Cloud:** BigQuery, Cloud Run, Cloud Scheduler, Cloud Storage
- **Geospatial & remote sensing:** GeoPandas, Shapely, Rasterio, QGIS, Copernicus, STAC, Google Earth Engine
- **Ingestion & scraping:** Playwright, Selenium, REST APIs, stateful AJAX scraping (ASP.NET ViewState)
- **ML:** PyTorch, scikit-learn, NumPy, pandas
- **Visualization & BI:** Power BI, Streamlit, Plotly, Matplotlib, Grafana
- **Engineering practices:** GitHub Actions, pytest, pre-commit, Ruff, Poetry, Linux, Bash

---

## Projects

**[Sentinel Images Downloader](https://github.com/DanielMinaya1/Sentinel-Images-Downloader)**: Python toolkit for retrieving Sentinel-1 and Sentinel-2 imagery from the Copernicus Data Space ecosystem, built around one question: what is the clearest recent image of this exact polygon? Cloud cover is measured from Sentinel-2 SCL pixels directly under the area of interest instead of tile-wide, so a mostly cloudy tile can still return a clean image. Only the SCL band is downloaded per candidate date, and true-color imagery is fetched for the winning date alone. Supports tile-based bulk downloads (band selection, date ranges, Sentinel-1 polarization and orbit filters), a CLI and a Python API. Open source, built with Poetry, pre-commit and Ruff, and used in production pipelines as a third-party library.

---

## Contact

[Email](mailto:dminaya@dim.uchile.cl) · [LinkedIn](https://www.linkedin.com/in/daniel-minaya-aa0674246/) · [Instagram](https://www.instagram.com/DanielMinayaVargas)

<div align="center">
  <img alt="Anime" height="300" src="https://raw.githubusercontent.com/DanielMinaya1/DanielMinaya1/main/static/gifs/winter.gif" />
  <img alt="K-pop" height="300" src="https://raw.githubusercontent.com/DanielMinaya1/DanielMinaya1/main/static/gifs/kita.gif" />
</div>
