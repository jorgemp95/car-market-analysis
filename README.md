# car-market-analysis
System design and architecture for a scalable SaaS solution in the secondary vehicle market sector. Features automated data ingestion, SQL normalization, and dynamic KPI visualization using Python and Flask.

# Intelligent car valuation & Market analysis platform

## Overview
This project is a comprehensive data-driven platform designed to provide accurate, real-time valuations for the used car market in Spain. By applying advanced statistical modeling and machine learning techniques on large datasets of market listings, the system offers precise price estimations and ranges, market trend analysis, and SEO-optimized content for thousands of vehicle make/model/year combinations of the Spanish market.

The platform distinguishes itself by moving beyond simple average-based pricing, using a robust outlier detection and regression analysis with log-lin modelling to understand the non-linear depreciation curves of vehicles based on mileage, age, and specifications.

## Key Features

### Valuation engine
- **Algorithmic Pricing**: Utilizes Log-Linear Regression models tailored to specific car segments to predict fair market value.
- **Outlier Rejection**: Implements Interquartile Range (IQR) and Tukey Fences to filter out anomalous listings (e.g., salvage cars or pricing errors) before training models.
- **Dynamic Segmentation**: Automatically groups vehicles by critical attributes (Horsepower, Fuel Type, Year) to ensure "apples-to-apples" comparisons.

### SEO-Driven Market intelligence
- **Automated content generation** for landing pages targeting specific Makes, Models, and Years.
- **Statistical summaries**: Provides instant market insights such as price distribution by fuel type, regional availability, and depreciation curves.
- **High-performance serving**: Optimized to deliver thousands of unique market report pages with low latency.

### Data ingestion pipeline
- **Continuous scrapers**: Automated bots politely monitor major automotive marketplaces with a reduced requests rate to keep the database fresh following robots.txt guidelines.
- **Data Standardization**: Robust cleaning pipelines to normalize inconsistent naming conventions for makes, models, and trim levels across different sources.

## Technical architecture

The system is built with a focus on performance, maintainability, and data integrity.

### Backend & API
- **Language**: Python 3.10+
- **Framework**: **FastAPI** for high-performance, asynchronous API endpoints.
- **Server-Side rendering**: **Jinja2** templates are used for generating dynamic, SEO-friendly HTML content directly from the backend.

### Data Science & Core logic
- **Pandas & NumPy**: For high-speed in-memory data manipulation and vectorization of cleaning operations.
- **Scikit-Learn**: For implementing regression models and statistical analysis.
- **Custom Analysis Modules**: `core/analysis_web.py` contains the proprietary logic for filtering, cleaning, and modeling the car data.

### Database
- **SQLite**: Enhanced with custom optimization strategies for read-heavy workloads. The database schema is designed to support complex filtering queries efficiently without the overhead of a heavy database server for this specific deployment scale.

### Architecture Diagram
```mermaid
graph TD
    A[Data Sources] -->|Scrapers| B(Raw Data Ingestion)
    B -->|Cleaning & Normalization| C{SQLite Database}
    C -->|Query & aggregation| D[Analysis Engine]
    D -->|Regression & Stats| E[FastAPI Backend]
    E -->|JSON API| F[Client Apps]
    E -->|SSR HTML| G[Web Browsers / SEO Bots]
```

## Setup & usage
*Note: This repository contains the source code for the platform. Confidential configuration files and raw datasets are not included.*

### Prerequisites
- Python 3.10 or higher
- `pip` package manager

### Installation
Currently not available for installation


## License
Jorge Maldonado - All rights reserved.
