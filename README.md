# DS-07: E-commerce Product Recommendation Engine

**Track:** Data Science  
**Brief ID:** DS-07  
**Title:** E-commerce Recommender  
**Difficulty:** Beginner–Intermediate  
**Dataset:** Myntra Products Catalog (`myntra_products_catalog.csv`)

## 1. Problem Statement

Online stores often show customers irrelevant products. This leads to poor discovery, lower conversion rates, and frustrated users.

**Goal (MVP):** Build a working content-based product recommendation engine that suggests similar items from a product catalogue using product attributes (name, description, brand, colour, gender, and price).

This project is scoped as a Minimum Viable Product that a beginner-to-intermediate Data Science Fellow can complete in 3–4 weeks.

## 2. Dataset

**Source:** `myntra_products_catalog.csv`

**Key columns used:**
- ProductID
- ProductName
- ProductBrand
- Gender
- Price (INR)
- Description
- PrimaryColor
- NumImages

**Note:** The dataset contains only product information (no user interaction or purchase history). A content-based approach is therefore the natural and appropriate MVP solution.

## 3. Exploratory Data Analysis

I explored the catalogue to understand key patterns before building the recommender:

- Distribution of products across Gender
- Most popular brands overall and by Gender
- Most popular Primary Colors overall and by Gender
- Price distribution and basic summary statistics

These insights helped confirm that brand, colour, and gender are useful signals that can support or filter recommendations.

## 4. Solution Approach

### 4.1 Data Cleaning & Preprocessing
- Handled missing values in Description, PrimaryColor, ProductBrand, and other columns
- Combined ProductName and Description into a single cleaned text field
- Normalised text (lowercase, removed special characters, basic stop-word removal)


### 4.2 Feature Engineering
- Created a combined text column from ProductName + Description
- Applied TF-IDF vectorisation to the cleaned text
  

### 4.3 Recommendation Model (MVP)
**Primary method:** Content-based filtering using TF-IDF + Cosine Similarity

Given a product (by ProductID or ProductBrand):
1. Compute (or look up) its TF-IDF vector
2. Calculate cosine similarity against all other products
3. Return the top-N most similar products with similarity scores

This approach works well with a pure product catalogue and is fully reproducible.

## 5. How to Run

**Requirements**
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

**Steps**
1. Place `myntra_products_catalog.csv` in the same folder as the notebook
2. Open `Ecommerce Recommender.ipynb`
3. Run the cells in order:
   - Import libraries and load data
   - Perform EDA (gender, brand, colour analysis)
   - Clean and combine text fields
   - Build TF-IDF matrix and cosine similarity
   - Define and test the recommendation function
4. Call the recommender, for example:
   ```python
   recommendations("DKNY")
   ```

## 6. Project Structure

```
├── myntra_products_catalog.csv
├── Ecommerce Recommender.ipynb
├── README.md
└── demo_video.mp4          # 2–3 min walkthrough (required)
```

## 7. Evaluation

Because no user interaction data is available, evaluation focuses on:

- Qualitative checks: Do the recommended products look sensible (similar style, colour, brand, or category)?
- Basic quantitative checks: Average similarity of the top-N results and overall coverage of the catalogue
- Reproducibility: Clear code so anyone can re-run the notebook and obtain the same recommendations

## 8. Nigerian Context Fit

Although the catalogue comes from Myntra (India), the same content-based techniques can be applied directly to Nigerian e-commerce platforms such as Jumia, Konga, or local fashion and marketplace inventories. Using product descriptions, brand, colour, and gender to drive recommendations is domain-agnostic and immediately useful for stores that currently rely on generic or random product suggestions.

## 9. Limitations and Future Improvements

**Current limitations**
- Pure content-based approach (no collaborative filtering possible without user data)
- Performance depends on the quality and completeness of product descriptions
- No real-time personalisation or handling of completely new users

**Possible next steps**
- Add user interaction data (synthetic or real) for collaborative or hybrid models
- Build a simple interactive interface (for example with Streamlit)
- Incorporate Nigerian product catalogues and local language (including Pidgin) product text
- Experiment with sentence embeddings instead of classic TF-IDF


## 10. Author

**Fellow Name:** Adeyemi Omotola Rachael 
**Fellow ID:** FE/23/8494481 
**Track:** Data Science  
**Brief:** DS-07 – E-commerce Recommender

Built as part of the 3MTT NextGen Cohort – Project & Portfolio Phase.
