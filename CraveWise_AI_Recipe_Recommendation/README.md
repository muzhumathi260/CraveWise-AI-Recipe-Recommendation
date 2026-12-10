# CraveWise — AI Recipe Recommendation System

A colourful, responsive front-end prototype for **Designing a Recipe Recommendation System Using Association Rule Mining**.

## Run in VS Code
1. Extract the ZIP.
2. Open the `Recipe_Recommendation_AI_Prototype` folder in VS Code.
3. Open `index.html` in a browser, or install the **Live Server** extension and choose **Open with Live Server**.
4. Select pantry ingredients, set filters and click **Generate my recipes**.

No API key, database, Python installation or internet connection is required for the core prototype (Google Fonts are optional).

## Features
- Ingredient selection with search and clear-all.
- Smart recipe ranking using ingredient overlap and pantry coverage scores.
- Preference filters: vegetarian, vegan, high-protein, gluten-free.
- Cooking time, difficulty and meal-type filters.
- Recipe cards with match percentage, preparation time and difficulty.
- Step-by-step recipe modal.
- Save/remove favourite recipes.
- Responsive colourful dashboard and interactive feedback.
- Offline sample recipe dataset.

## Algorithm used
This demo uses a lightweight association-inspired scoring method:
- **Ingredient overlap** = number of selected ingredients found in a recipe.
- **Recipe coverage** = overlap / total recipe ingredients.
- **Pantry coverage** = overlap / number of selected ingredients.
- **Match score** = 70% recipe coverage + 30% pantry coverage.
Recipes are ranked by score after dietary and meal filters are applied.

For an academic full-scale version, FP-Growth or Apriori can mine frequent ingredient itemsets from a larger recipe/transaction dataset. Association rules can then be evaluated using support, confidence and lift. This prototype demonstrates the recommendation workflow locally; it does not claim to train a real generative AI model or mine a large live dataset.

## Project files
- `index.html` — page structure
- `style.css` — visual design and responsive layout
- `app.js` — sample recipes, recommendation logic and interactions
- `PROMPT_FOR_VSCODE_AI.txt` — prompt to extend this project with a genuine ML/API backend
