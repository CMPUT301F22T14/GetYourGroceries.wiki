## Class Name: **IngredientStorageAdapter**
### Responsibilities:
- Allow ingredients to be viewed in a list.

### Collaborators:
- StoredIngredient

---
## Class Name: **RecipeAdapter**
### Responsibilities:
- Allow recipes to be viewed in a list.

### Collaborators:
- Recipe

---
## Class Name: **IngredientDB**
### Responsibilities:
- Initialize the firebase instance.
- Initialize the ingredient collection.
- Listen for changes in the data.
- Add ingredients to the database.
- Update existing ingredients in the database.
- Delete ingredients from the database.

### Collaborators:
- Ingredient
- StoredIngredient

---
## Class Name: **RecipeDB**
### Responsibilities:
- Initialize the firebase instance.
- Initialize the recipe collection.
- Listen for changes in the data.
- Add recipes to the database.
- Update existing recipes in the database.
- Delete recipes from the database.

### Collaborators:
- Recipe

---
## Classname: **MealPlan**
### Responsibilities:
- Add Recipe
- Delete Recipe
- List Recipes
- Edit Recipe
- Scale Recipe

### Collaborators:
- Recipe

---
## Classname: **MealPlanStorage**
### Responsibilities:
- Contains an array list of MealPlans
- add/edit meal plan

## Collaborators:
- MealPlan
---

## Classname: **Recipe**
### Responsibilities:
- Title
- Preparation Time
- Number of Servings
- Recipe Category
- Comments
- Photograph
- Add Ingredient
- Delete Ingredient
- List Ingredients

### Collaborators:
- PlannedIngredient


---
## Classname: **RecipeStorage**
### Responsibilities:
- Contains an array list of Recipes
- add/edit recipe

## Collaborators:
- Recipe
---


## Classname: **ShoppingList**
### Responsibilities:
- Add Ingredient
- Remove Ingredient
- Sort List(by description or category)
- Mark shopping ingredient as picked up

### Collaborators:
- StoredIngredient
- PlannedIngredient

---

## Classname: **PlannedIngredient**
### Responsibilities:
- Add/Edit Description
- Add/Edit Amount
- Add/Edit Unit
- Add/Edit Ingredient Category

### Collaborators:
- N/A

---

## Classname: **StoredIngredient**
### Responsibilities:
- Add/Edit Location
- Add/Edit Best Before Date

### Collaborators:
- Inherits from PlannedIngredient

---

## Classname: **IngredientStorage**

### Responsibilities: 
- List all stored ingredients
- Sort Storage(by description or best before or location or category)

### Collaborators:
- StoredIngredient

---

## Classname: **HomeScreenActivity**
### Responsibilities: 
- Quick Add button
- View summary of ingredient storage, recipes, meal plan, shopping list

### Collaborators:
- Add Activites for all
- List View Activities for all

--- 

## Classname: **ListIngredientsActivity**
### Responsibilities: 
- List all ingredients and their information
- Click on ingredient to edit it
- Click on add button to add new ingredient

### Collaborators:
- HomeScreenActivity

---

## Classname: **ListRecipesActivity**
### Responsibilities: 
- List all recipes and their information
- Click on recipe to view it
- Click on edit button to edit it
- Click on add button to add new recipe

### Collaborators:
- HomeScreenActivity

---

## Classname: **ListMealsActivity**
### Responsibilities: 
- List all meals and their information
- Click on meal to view it
- Click on edit button to edit it
- Click on add button to add new meal

### Collaborators:
- HomeScreenActivity

---

## Classname: **EditMealsActivity**
### Responsibilities: 
- Makes attributes of selected Meal editable
- option to delete meal

### Collaborators:
- HomeScreenActivity
- Meal

---

## Classname: **AddMealActivity**
### Responsibilities: 
- display fields of attributes needed for new recipe

### Collaborators:
- HomeScreenActivity
- Meal
---

## Classname: **ShoppingListActivity**
### Responsibilities: 
- List all shopping list ingredients and their information
- Click on ingredient completion to "pick up" ingredient

### Collaborators:
- HomeScreenActivity

---

## Classname: **ViewRecipeActivity**
### Responsibilities: 
- List all of the selected recipes attributes
- Provide an option to edit the recipe

### Collaborators:
- ListRecipeActivity
- Recipe

---

## Classname: **AddRecipeActivity**
### Responsibilities: 
- allow input for all attributes of a new recipe

### Collaborators:
- ListRecipeActivity
- Recipe

---

## Classname: **EditRecipeActivity**
### Responsibilities: 
- allow all attributes of a selected recipe to be editable
- allow option to delete recipe

### Collaborators:
- ListRecipeActivity
- Recipe

---

## Classname: **EditIngredientActivity**
### Responsibilities: 
- Option to edit all of the selected recipes attributes
- Provide an option to delete the recipe

### Collaborators:
- ListIngedientsActivity
- Ingredient

---

## Classname: **AddIngredientActivity**
### Responsibilities: 
- Option to input all of a new recipes attributes
- Provide an option to delete the recipe

### Collaborators:
- ListIngedientsActivity
- Ingredient