## Class Name: **RecipeStorage**
### Responsibilities:
- Create an object to represent a list of stored recipes.

### Collaborators:
- RecipeAdapter
- Recipe

---
## Class Name: **MealPlanStorage**
### Responsibilities:
- Create an object to represent a list of stored meal plans.

### Collaborators:
- MealPlanAdapter
- StoredIngredient
- MealPlan

---

## Class Name: **MealPlanDay**
### Responsibilities:
- Handle adding recipes
- Handles the deletion of recipes and ingredients 

### Collaborators:
- Recipe
- Ingredient

---
## Class Name: **DayIngredientListAdapter**
### Responsibilities:
- Allow ingredients to be viewed as a list for each day

### Collaborators:
- Ingredients

---
## Class Name: **DayListAdapter**
### Responsibilities:
- Allow days for each meal plan to be viewed as a list

### Collaborators:
- MealPlanDay

---
## Class Name: **DayRecipeListAdapter**
### Responsibilities:
- Allow users to view recipes for a specific day that has a meal plan 

### Collaborators:
- Recipe

---
## Class Name: **MealPlanDB**
### Responsibilities:
- INSERT TEXT HERE

### Collaborators:
- INSERT TEXT HERE

---
## Class Name: **MealIngredientStorageAdapter**
### Responsibilities:
- Allow meal plan ingredients to be viewed as a list

### Collaborators:
- MealPlan
- Ingredient

---
## Class Name: **ShoppingListAdapter**
### Responsibilities:
- Allow shopping list to be viewed as a list

### Collaborators:
- Ingredient

---
## Class Name: **MainBottomSheet**
### Responsibilities:
- Allow users to quick add recipes, meal plans, and ingredients

### Collaborators:
- RecipeChangeHandlerFragment
- MealPlanChangeHandlerFragment
- IngredientChangeHandlerFragment

---
## Class Name: **AddIngredientRecipeFragment**
### Responsibilities:
- allow users to add ingredients to a recipe

### Collaborators:
- Recipe
- Ingredients
---
## Class Name: **RecipeIngredientAdapter**
### Responsibilities:
- Allow recipe ingredients to be viewed in a list

### Collaborators:
- Recipe
- Ingredients

---
## Class Name: **MealPlanChangeHandlerFragment**
### Responsibilities:
- Create the view to edit or add meal plans.
- Create individual days for each meal plan is planning for.
- Allow users to insert relevant and necessary information.
- Error checking for user input.

### Collaborators:
- MealPlan
- MealPlanStorage
- MealPlanDay 
- MealPlanDB
- MealPlanAdapter
- MealIngredientStorageAdapter
---
## Class Name: **MealPlanAdapter**
### Responsibilities:
- Allow meal plans to be viewed in a list

### Collaborators:
- MealPlan

---
## Class Name: **SplashActivity**
### Responsibilities:
- First screen users see with animations and introduction to app logo

### Collaborators:
- MainActivity

---
## Class Name: **IngredientStorageAdapter**
### Responsibilities:
- Allow ingredients to be viewed in a list.

### Collaborators:
- StoredIngredient
- IngredientStorage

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
## Class Name: **Ingredient**
### Responsibilities:
- Model an ingredient.
- Have an associated description, cost, amount, and category.

### Collaborators:
- StoredIngredient
- IngredientDB

---
## Class Name: **IngredientStorage**
### Responsibilities:
- Create an object to represent a list of stored ingredients.

### Collaborators:
- StoredIngredient
- IngredientStorageAdapter

---
## Class Name: **StoredIngredient**
### Responsibilities:
- Represent a stored ingredient.
- Have an associated location and best-before date.

### Collaborators:
- Ingredient
- IngredientStorage
- IngredientStorageAdapter

---
## Class Name: **Recipe**
### Responsibilities:
- Represent a recipe.
- Have an associated name, preparation time, servings, category, comment, and photo.
- Contain a list of ingredients needed.
- Add, update, or delete ingredients.

### Collaborators:
- Ingredients
- RecipeDB

---
## Class Name: **ShoppingList**
### Responsibilities:
- Contain a list of ingredients to buy.
- Add, update, or delete ingredients.
- Add ingredients from recipes.

### Collaborators:
- Ingredients
- StoredIngredients
- Recipe

---
## Class Name: **MealPlan**
### Responsibilities:
- Represent a schedule of meals.
- Add, update, and delete recipes from the meal plan.
- Show the meal plan by day or week.

### Collaborators:
- Recipe

---
## Class Name: **HomeScreenFragment**
### Responsibilities:
- Create the view for the home screen.
- Show at-a-glance information.
- Allow quick-add options for ingredients, recipes, shopping lists, and meal plans.

### Collaborators:
- Ingredient
- Recipe
- Stored Ingredient
- ShoppingList
- MealPlan

---
## Class Name: **IngredientChangeHandlerFragment**
### Responsibilities:
- Create the view to edit or add ingredients.
- Allow users to insert relevant and necessary information.
- Error checking for user input.

### Collaborators:
- Ingredient
- StoredIngredient
- IngredientListFragment
- IngredientDB

---
## Class Name: **IngredientListFragment**
### Responsibilities:
- Show the list of all ingredients.
- Allow users to delete ingredients.
- Have various sorting options for the list.
- Allow users to add or edit ingredients.

### Collaborators:
- Ingredient
- StoredIngredient
- IngredientDB
- IngredientChangeHandlerFragment

---
## Class Name: **MealPlansFragment**
### Responsibilities:
- Create the view for the meal plans screen.
- Have different view options (daily, weekly).
- Select and edit meal plans.
- Delete meal plans.

### Collaborators:
- MealPlans
- Recipes

---
## Class Name: **RecipeChangeHandlerFragment**
### Responsibilities:
- Create the view to edit and add recipes.
- Allow users to insert relevant and necessary information.
- Allow users to add and delete ingredients.
- Error checking for user input.

### Collaborators:
- Recipe
- Ingredient
- StoredIngredient
- RecipeDB
- RecipeListFragment

---
## Class Name: **RecipeListFragment**
### Responsibilities:
- Show the list of all recipes.
- Allow users to delete recipes.
- Have various sorting options for the list.
- Allow users to add or edit recipes.

### Collaborators:
- Recipe
- RecipeDB
- RecipeChangeHandlerFragment

---
## Class Name: **ShoppingListFragment**
### Responsibilities:
- Show the user's shopping list.
- Allow users to delete ingredients.
- Have various sorting options for the list.
- Allow users to add ingredients.

### Collaborators:
- Ingredient
- StoredIngredient
- IngredientDB
- IngredientChangeHandlerFragment
- Recipe
- RecipeDB

---
## Class Name: **MainActivity**
### Responsibilities:
- Initialize and start the app.
- Add the navigation bar.
- Start the home screen fragment.

### Collaborators:
- IngredientListFragment
- HomeScreenFragment
- RecipeListFragment
- MealPlansFragment
- ShoppingListFragment

---
## Class Name: **MyAppGlideModule**
### Responsibilities:
- Register FirebaseImageLoader to handle StorageReference.

### Collaborators:
- 

---