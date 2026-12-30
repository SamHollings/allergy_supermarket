# AGENTS.md

This file provides context, workflows, and engineering guardrails for AI agents (such as GitHub Copilot) operating in the `allergy_supermarket` repository.

## 1. Project Overview & Tech Stack
* **Project Name:** allergy_supermarket
* **Purpose:** A web application enabling users to search and filter products from popular Italian supermarkets (currently Coop) by allergens (e.g., filtering out products containing nuts), displaying product images, ingredients, and allergen details.
* **Language:** Python 3.11+
* **Frontend Framework:** Streamlit (`app.py`)
* **Testing Framework:** Pytest (`tests/`, including `streamlit.testing.v1.AppTest`)
* **Data Source:** Coop Shop API (`https://coopshop.it`)

## 2. Repository Layout
* `app.py`: Main Streamlit entry point for searching, filtering, and rendering products.
* `scripts/`: Core data ingestion and transformation logic:
  * `scripts/download_coop_products.py`: API configuration and product fetching.
  * `scripts/coop_data_process.py`: Cleans and structures raw API JSON into frontend-ready data.
* `data/`: Local data storage. Contains `data/products.json` (sample/dev extract). Do not commit large or dynamic scrapes here.
* `tests/`: Pytest suite covering `scripts/` logic and Streamlit UI flows.
* `tmp/`: Scratch/temporary workspace (ignored in git).

## 3. Environment & Build Commands
Agents must use these exact commands to verify changes before concluding any task:
* **Install dependencies:** `pip install -r requirements.txt`
* **Run data pipeline (if modifying ingestion):** 
  * `python scripts/download_coop_products.py`
  * `python scripts/coop_data_process.py`
* **Run Streamlit app locally:** `streamlit run app.py`
* **Run linter & formatter:** `ruff check . && ruff format --check .`
* **Run all tests:** `pytest`

## 4. Agile & Issue Workflow
When picking up one of the open GitHub Issues or user stories:
1. **Understand Acceptance Criteria:** Read the linked issue thoroughly. Clarify ambiguities before writing code.
2. **Small, Iterative Changes:** Break features into small, atomic commits representing one logical change (e.g., separating data-processing changes from Streamlit UI changes).
3. **Branch Naming:** `<type>/<issue-number>-<short-description>` (e.g., `feat/12-nut-allergen-filter`, `fix/14-coop-api-pagination`).
4. **Commit Messages:** Follow [Conventional Commits](https://conventionalcommits.org) (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `ci:`).
5. **Definition of Done (DoD):**
   * All Acceptance Criteria are met.
   * New and existing `pytest` unit and Streamlit UI tests pass.
   * `README.md` is updated if scripts, config, or repo layout change.

## 5. Domain & Architecture Standards
* **Allergen Data Integrity (Critical):** Because users rely on this app for allergy safety, allergen filtering must default to **fail-safe / conservative behavior**. If allergen data is missing, unparsed, or ambiguous for a product, never mark it as "allergen-free"—flag it clearly as unknown/unverified.
* **Italian Language & Normalization:** Product ingredients and allergen labels from Coop are in Italian (e.g., *frutta a guscio*, *arachidi*, *glutine*, *latte*). Maintain clear mapping dictionaries in `scripts/coop_data_process.py` when normalizing Italian allergen terms.
* **Separation of Concerns:** Keep API fetching, JSON parsing, and allergen filtering logic inside `scripts/`. `app.py` should only import processed data/functions and handle Streamlit layout, state, and rendering.
* **Caching & Offline Dev:** Use `@st.cache_data` in `app.py` when loading processed product data. Ensure `app.py` and `pytest` can run offline against `data/products.json` without hitting live Coop endpoints.

## 6. DevOps, Testing & Security Guardrails
* **Testing Requirements:**
  * Unit tests in `tests/` must test `coop_data_process.py` against edge cases (e.g., missing ingredient lists, "may contain traces of" / *può contenere tracce di*, malformed JSON).
  * Mock all external HTTP requests to `coopshop.it` during `pytest` runs.
  * Use `streamlit.testing.v1.AppTest` to verify allergen filter toggles and product card rendering in `app.py`.
* **Data Hygiene:** Never commit large scraped datasets into `data/` or `tmp/`. Keep `data/products.json` lightweight for fast local testing.
* **Polite Scraping / API Usage:** Include rate-limiting (`time.sleep`) and a descriptive `User-Agent` header in `scripts/download_coop_products.py` when querying `coopshop.it`.
* **Secrets:** Never commit API keys, `.env`, or `.streamlit/secrets.toml`.

## 7. Pull Request Guidelines
When generating a Pull Request description, include:
1. **Summary:** What changed and why.
2. **Linked Issue:** `Closes #<issue-number>`
3. **Testing Performed:** Summary of `pytest` results and verification against `data/products.json`.
4. **UI/Data Impact:** Note any changes to processed JSON schema or Streamlit UI components.
