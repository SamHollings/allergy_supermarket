# allergy_supermarket
Making it easier to find products at the super market which contain allergens.

## Aim
- Produce a site where people can see for popular italian supermarkets the products organised by allergens.
- Specifically, you should be able to search and filter by allergens and return products which do not contain, for example nuts.
- Ideally, a picture of the product and its packaging, alongside its name, details, allergen information, ingredients, etc.

## Plan
- populate database with the product information for the chosen supermarkets
- enable regular update of the data
- build frontend to dynamically display this information, filter, search etc.
- get this properly hosted


## Configuration
- The API config is found in "scripts/download_coop_products.py"
- The main API currently is: https://www.coopshop.it/ebsn/api/products
- The intial categories we will focus on are:
    - "Colazione, dolci e snack salati (Breakfast, sweets & savory snacks)"

## Data Storage
- Initially, there is no persistent data storage
- For development purposes an old extract from the API is saved as: "data/products.json"

## Data Processing
- Prior to use in the front-end, the data from the API needs to be processed - this is done using "scripts/coop_data_process.py"

## Repo Layout

repo
├── data/ # will contain very little within the repo, but whilst the app is running locally, it will be used for storage of data files
├── scripts/ # the main scripts for the app
├── tests/ # tests for the code found in "scripts/"
├── tmp/
├── RWADME.md # explains the purpose of the repo
├── LICENSE # the license for the repo
├── .gitignore # to ensure nothing unwanted is committed
├── app.py # the main entry point for the app - initially this uses streamlit
└── requirements.txt # contains the dependencies to allow installation in new environments
