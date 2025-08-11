# Recipe Ingredient Analysis with PCA

This project collects and processes recipe data from [TheMealDB API](https://www.themealdb.com/api.php), standardizes ingredient quantities, and applies **Principal Component Analysis (PCA)** to visualize and explore relationships between recipes. It also includes a simple recommendation system that suggests recipes based on available ingredients.

## Features
- Fetch recipes and ingredients from TheMealDB API.
- Standardize ingredient measurements to common units.
- Build an ingredient-recipe matrix for analysis.
- Apply PCA for dimensionality reduction and visualization in 2D and 3D.
- Identify outlier recipes based on ingredient composition.
- Recommend recipes from the dataset based on user-provided available ingredients.

## Technologies
- **Python 3**
- `requests` – API data collection  
- `pandas` – Data manipulation  
- `numpy` – Matrix operations and PCA  
- `matplotlib` / `plotly` – Data visualization  
