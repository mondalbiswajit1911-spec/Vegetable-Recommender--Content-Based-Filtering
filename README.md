# Nutrient-Specific Vegetable Recommendation System (Content-Based Filtering)

A data-driven machine learning project built in Python that quantifies nutritional similarity across 96 vegetables over 21 nutritional dimensions. 

---

## 🌟 Project Overview

While many people understand that vegetables are healthy, they often lack the technical insight to find direct nutritional substitutes. For example:
- A user might want a replacement for **"Beet greens"** that offers the same energy profile (**macronutrients**: calories, protein, fat, carbohydrates, fiber, sugars, water).
- Another user might want a substitute for **"Tomatoes"** that provides a similar vitamin and mineral boost (**micronutrients**: calcium, iron, magnesium, phosphorus, potassium, sodium, vitamins A, C, B1, B2, B3, B5, B6, E).

This project bridges that gap by building a mathematical content-based filtering model using **cosine similarity** on standardized nutrient vectors.

---

## 📂 Repository Structure

```text
Vegetable Recommender - Content Based Filtering/
├── vegetables.csv                                      # Raw nutritional dataset (96 vegetables, 21 dims)
├── Vegetable Recommender - Content Based Filtering.ipynb # Complete end-to-end Jupyter notebook (code + outputs)
└── README.md                                           # Project documentation
```

*(Per project requirements, everything is contained within a single executable `.ipynb` file and this README).*

---

## 📊 Dataset & Data Cleaning (`vegetables.csv`)

- **Shape:** 96 rows × 22 columns (Vegetable name + 21 nutritional features per 100g).
- **Data Quality Handling:**
  1. **Column Typos Fixed:** Corrected `"magnessium (mg)"` to `"magnesium (mg)"` and `"viatmin B3 (mg)"` to `"vitamin B3 (mg)"`.
  2. **Energy Parsing:** Split compound `"energy (kcal/kJ)"` (e.g. `"22/92"`) into separate numeric columns `energy_kcal` and `energy_kj`.
  3. **Missing Value Imputation:** Converted dash (`"-"`) missing markers in `fiber (g)`, `sugars (g)`, and `vitamin E (mg)` to `NaN` and imputed with column medians.
  4. **Deduplication:** Removed exact duplicate entries (`"Celery, raw"` and `"Celery, cooked"` appearing twice).

---

## 🔬 Methodology & Model Architecture

Content-based filtering relies on item feature vectors and cosine similarity:

1. **Feature Separation:**
   - **Macro View (8 features):** `energy_kcal`, `energy_kj`, `water (g)`, `protein (g)`, `total fat (g)`, `carbohydrates (g)`, `fiber (g)`, `sugars (g)`.
   - **Micro View (14 features):** `calcium (mg)`, `iron (mg)`, `magnesium (mg)`, `phosphorus (mg)`, `potassium (mg)`, `sodium (g)`, `vitamin A (IU)`, `vitamin C (mg)`, `vitamin B1 (mg)`, `vitamin B2 (mg)`, `vitamin B3 (mg)`, `vitamin B5 (mg)`, `vitamin B6 (mg)`, `vitamin E (mg)`.

2. **Standardization:**
   Features are standardized using `StandardScaler` ($\mu = 0, \sigma = 1$) so that features with larger absolute scales (e.g., Vitamin A in IU) do not dominate features with smaller scales (e.g., Iron in mg).

3. **Cosine Similarity:**
   Computed pairwise cosine similarity across all vegetable vectors:
   $$\text{Similarity}(u, v) = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\| \|\mathbf{v}\|}$$
   Produces a $95 \times 95$ similarity matrix for both macro and micro views.

---

## 🚀 How to Run the Notebook

1. Ensure Python 3.x, Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn, and Jupyter are installed.
2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open **`Vegetable Recommender - Content Based Filtering.ipynb`** and run cells sequentially, or view the pre-executed outputs directly in the notebook.

---

## 💡 Quick Usage Example (Python / Notebook)

```python
# Import the recommendation function or run the notebook cells
from recommend import recommend, lookup

# Get top 5 macro-nutrient substitutes for Beet greens
recs_macro, ref = recommend("Beet greens, raw", view="macro", top_n=5)
print(f"Macro substitutes for {ref}:")
display(recs_macro)

# Get both macro and micro recommendations interactively
lookup("Tomatoes, raw")
```

---

## ✅ Model Evaluation & Sanity Checks

- **Symmetry Check:** Verified that similarity matrices are symmetric ($|\text{sim} - \text{sim}^T| < 10^{-9}$).
- **Self-Similarity:** Confirmed diagonal values equal $1.0$.
- **Exclusion Check:** Confirmed reference vegetable is correctly excluded from its own recommendations.
- **Sorting Check:** Verified similarity scores are strictly descending and bounded in $[0, 1]$.

---

## 📝 Author & Attribution

Developed with [Claude Code](https://claude.ai/code).
Generated with Claude Code
Co-Authored-By: Claude Code <noreply@anthropic.com>
