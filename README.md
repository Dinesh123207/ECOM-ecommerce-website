<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="ECOM-ecommerce-website — Project Banner" />
</p>

# Multi-Vendor E-Commerce Site & Recommendation System

## Detailed Summary

Combined repository containing a Django multi-vendor e-commerce site (`simple-multivendor-site-main/` with `core`, `product`, `vendor`, `cart`, `order` apps) alongside a product recommendation Jupyter notebook (`RECOMMENDATION SYSTEM.ipynb`) using `ratings_Beauty.csv`, plus presentation and report docs (`ECOM.pptx`, `Explanation.docx`).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  USER["Shopper / Vendor Browser"] --> DJ["Django Multi-Vendor App"]
  DJ --> APPS["core / vendor / product / cart / order"]
  APPS --> DB["SQLite (db.sqlite3) & media/"]
  DATA["ratings_Beauty.csv"] --> NB["RECOMMENDATION SYSTEM.ipynb"]
  NB -.->|"Product Recommendations"| APPS
```

## Process Flow

```mermaid
flowchart TD
  A["1. Vendors publish products with images in vendor/ & product/"] --> B["2. Shoppers browse catalog & add items to cart/"]
  B --> C["3. Checkout creates order records in order/"]
  C --> D["4. Notebook analyzes ratings_Beauty.csv for recommendations"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Web App** | Python, Django (`simple-multivendor-site-main/`) |
| **ML / Analytics** | Jupyter Notebook, Python (`RECOMMENDATION SYSTEM.ipynb`) |
| **Data & DB** | `ratings_Beauty.csv`, SQLite (`db.sqlite3`) |
| **Frontend** | HTML, CSS, JavaScript templates |

> **Note:** Repository currently includes `~$planation.docx` (MS Office temp file) and `db.sqlite3`; safe to exclude via `.gitignore`.
