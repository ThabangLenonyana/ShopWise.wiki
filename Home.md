# ShopWise Wiki

Welcome to the ShopWise Wiki! This wiki serves as the single source of truth for the ShopWise project, providing comprehensive information about the platform, its architecture, components, and guidelines for contributing.

## Table of Contents

1. Overview
2. [System Architecture](#system-architecture)
3. Components
4. [Setup and Installation](#setup-and-installation)
5. Usage
6. Contributing
7. License
8. Acknowledgements

## Overview

ShopWise is a platform that allows users to browse and compare products from different stores and receive personalized product recommendations. The platform integrates web scraping, RESTful APIs, Azure cloud services, and machine learning algorithms to collect and process product data, manage user interactions, and deliver recommendations.

### Features

- **Web Scraping**: Collect product data (name, price, availability) from multiple online stores.
- **RESTful API**: Expose endpoints to fetch product categories, store information, product comparisons, and recommendations.
- **Frontend UI**: User-friendly interface for browsing products, comparing prices, and viewing recommendations.
- **Machine Learning**: Provide personalized recommendations based on user behavior and product attributes.
- **Cloud Integration**: Use Azure services for hosting, data storage, API management, and monitoring.

## System Architecture

### High-Level Architecture Diagram

![High-Level Architecture](Documentation/Diagrams/High%20Level%20Architecture.svg)

### Key Components

| **Component**                          | **Function**                                                                                              | **Technology**                                                                                                                                   | **Additional Details**                                                                                                                                                                                       |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Web Scraping Module**                | Scrapes product data (name, price, availability) from multiple online stores.                             | - Scrapy or Puppeteer for scraping<br>- Azure Functions for scheduling and running scraping tasks                                                | - Data Storage: Azure SQL Database or Cosmos DB<br>- Frequency: Periodic (e.g., daily or weekly)                                                                                                             |
| **Backend (API Layer)**                | Provides RESTful APIs for frontend interactions (product listings, price comparisons, recommendations).   | - Python (Django Rest Framework)                                                                                                                 | - Endpoints: <br> • `GET /categories` <br> • `GET /products` <br> • `GET /product` <br> • `POST /compare-prices` <br> • `GET /recommendations`<br>- Security: OAuth 2.0 or JWT for authentication            |
| **Frontend (UI Layer)**                | User interface for browsing product categories, viewing price comparisons, and receiving recommendations. | - React (web) or React Native (mobile)                                                                                                           | - Components: <br> • Product category browsing & filtering <br> • Price comparison display <br> • Recommendation display <br> • User authentication & profile management <br> - API Integration with backend |
| **Machine Learning Pipeline**          | Provides personalized recommendations based on user interactions (viewed products, previous purchases).   | - Azure Machine Learning Service or Databricks for model training and deployment<br>- Python for model building                                  | - Recommendation Logic: <br> • Collaborative Filtering (user behavior)<br> • Content-Based Filtering (product attributes)                                                                                    |
| **Cloud Integration (Azure Services)** | Hosts platform infrastructure, databases, APIs, and monitoring tools on Azure.                            | - Azure SQL Database or Cosmos DB<br>- Azure API Management<br>- Azure Functions<br>- Azure Monitor & Prometheus<br>- Azure Application Insights | - Services:<br>• Data Storage: Product, store, user data<br>• API Security & Management<br>• Performance monitoring & tracking                                                                               |

## Components

### Web Scraping Module

- **Description**: Collects product data from external websites (e.g., pricing, availability).
- **Technology**: Scrapy
- **Location**: [`scraper`](scraper )
- **Key Files**:
  - middlewares.py
  - settings.py
  - pipelines.py
  - spiders/groceryspider.py

### Backend (API Layer)

- **Description**: Exposes RESTful APIs to handle requests from the frontend and serve data such as product listings, price comparisons, and recommendations.
- **Technology**: Django Rest Framework
- **Location**: [`backend`](backend )
- **Key Files**:
  - Placeholder for key files

### Frontend (UI Layer)

- **Description**: User interface where users can browse categories, view product prices across stores, and receive recommendations.
- **Technology**: React
- **Location**: [`frontend`](frontend )
- **Key Files**:
  - Placeholder for key files

### Machine Learning Pipeline

- **Description**: Analyzes user behavior and product attributes to generate personalized recommendations.
- **Technology**: Python, Azure Machine Learning
- **Location**: [`machine-learning`](machine-learning )
- **Key Files**:
  - Placeholder for key files

### Cloud Integration (Azure Services)

- **Description**: Use Azure services for hosting the system, including databases, APIs, and monitoring.
- **Technology**: Azure
- **Location**: [`azure`](azure )
- **Key Files**:
  - Placeholder for key files

## Setup and Installation

### Prerequisites

- Python 3.7, 3.8, or 3.9
- Node.js
- Azure account

### Backend Setup

1. Clone the repository:
   ```sh
   git clone https://github.com/ThabangLenonyana/shopwise.git
   cd shopwise/backend```

2. Create a virtual environment and activate it:
   ```sh
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate```

3. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
4. Run migrations:
   ```sh
   python manage.py migrate
   ```

5. Start the development server:
   ```sh
   python manage.py runserver
   ```
### Frontend Setup

1. Navigate to the frontend directory:
   ``` 
   cd ../frontend
   npm install
   ```

2. Start the development server:
   ``` npm start ```

### Web Scraper Setup

1. Navigate to the scraper directory:
   ```
   cd ../scraper
   pip install -r requirements.txt
   ```

2. Run the scraper:
   ``` scrapy crawl groceryspider ```

## Usage 

### API Endpoints

- `GET /categories`: Fetch a list of product categories.
- `GET /products` : Fetch products within a selected category, with optional filters for - price range.
- `GET /product`: Fetch detailed information for a specific product.
- `POST /compare-prices`: Compare prices for a selected product across multiple stores.
- `GET /recommendations`: Fetch personalized product recommendations for the user

### Frontend Features

- Browse and filter products by category.
- View product details, including pricing, availability, and store information.
- Compare prices of a selected product across multiple stores.
- View personalized recommendations based on browsing history or preferences.

## Contributing 

We welcome contributions from the community! Please read the [CONTRIBUTING.md] file for guidelines on how to contribute.

### How Can I Contribute?

- **Reporting Bugs:** Open an issue on the [GitHub repository] with detailed information.

- **Suggesting Features:** Open an issue on the [GitHub repository] with a detailed description of your idea.

- **Submitting Pull Requests:** Follow the steps in the [CONTRIBUTING.md] file to fork the repository, create a new branch, make your changes, and submit a pull request.

## Code Style

Please follow the existing code style and conventions used in the project. This helps maintain consistency and readability throughout the codebase.

## Testing 

Ensure that your changes do not break existing tests and, if applicable, add new tests to cover your changes. Run the tests locally before submitting your pull request.
