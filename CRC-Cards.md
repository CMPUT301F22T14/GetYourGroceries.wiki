## Class Name: **RecipeStorage**
### Responsibilities:
- Follows the Singleton Design Pattern
- Encapsulates the RecipeDB class
- Allows access to adding, editing, deleting, and accessing all Recipes in the database


### Collaborators:
- RecipeAdapter
- Recipe
- RecipeDB

---
## Class Name: **MealPlanStorage**
### Responsibilities:
- Follows the Singleton Design Pattern
- Encapsulates the MealPlanDB class
- Allows access to adding, editing, deleting, and accessing all Meal Plans in the database

### Collaborators:
- MealPlanAdapter
- MealPlanDB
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
- Ingredient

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
- Initialize the firebase instance.
- Initialize the meal plan collection.
- Listen for changes in the data.
- Add meal plans to the database.
- Update existing meal plans in the database.
- Delete meal plans from the database.

### Collaborators:
- MealPlanStorage
- MealPlan

---
## Class Name: **MealIngredientStorageAdapter**
### Responsibilities:
- Allow meal plan ingredients to be viewed as a list

### Collaborators:
- MealPlan
- StoredIngredient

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
- Allow users to add/edit ingredients to a recipe

### Collaborators:
- OnFragmentInteractionListener
- DayListAdapter
- DayIngredientListAdapter
- Ingredient

---

## Class Name: **RecipeIngredientAdapter**
### Responsibilities:
- Allow recipe ingredients to be viewed in a list

### Collaborators:
- Ingredient

---
## Class Name: **MealPlanChangeHandlerFragment**
### Responsibilities:
- Create the view to edit or add meal plans.
- Create individual days for each meal plan is planning for.
- Allow users to insert relevant and necessary information.
- Error checking for user input.

### Collaborators:
- MealPlan
- DayListAdapter
- MealPlanStorage
- MealPlanDay 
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
- Model an ingredient
- Have an associated description, cost, amount, and category

### Collaborators:
- N/A

---
## Class Name: **IngredientStorage**
### Responsibilities:
- Follows the Singleton Design Pattern
- Encapsulates the IngredientDB class
- Allows access to adding, editing, deleting, and accessing all Stored Ingredients in the database

### Collaborators:
- StoredIngredient
- IngredientDB

---
## Class Name: **StoredIngredient**
### Responsibilities:
- Represent a stored ingredient.
- Have an associated location and best-before date.

### Collaborators:
- Ingredient

---
## Class Name: **Recipe**
### Responsibilities:
- Represent a recipe.
- Have an associated name, preparation time, servings, category, comment, and photo.
- Contain a list of ingredients needed.
- Add, update, or delete ingredients.

### Collaborators:
- Ingredient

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
- Add, update, and delete ∂ays from the meal plan.

### Collaborators:
- MealPlanDay

---
## Class Name: **HomeScreenFragment**
### Responsibilities:
- Allow quick-add options for ingredients, recipes, shopping lists, and meal plans.
- Animation introduction

### Collaborators:
- MainBottomSheet

---
## Class Name: **IngredientChangeHandlerFragment**
### Responsibilities:
- Create the view to edit or add ingredients.
- Allow users to insert relevant and necessary information.
- Error checking for user input.

### Collaborators:
- Ingredient
- StoredIngredient
- IngredientStorage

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
- IngredientStorage
- IngredientChangeHandlerFragment

---
## Class Name: **MealPlansFragment**
### Responsibilities:
- View for the seeing all meal plans.
- Add new meal plans
- Select and edit meal plans.
- Delete meal plans.

### Collaborators:
- MealPlan
- MealPlanStorage
- MealPlanAdapter

---
## Class Name: **RecipeChangeHandlerFragment**
### Responsibilities:
- Create the view to edit and add recipes.
- Allow users to insert relevant and necessary information.
- Allow users to add, edit, and delete ingredients.
- Error checking for user input.

### Collaborators:
- Recipe
- Ingredient
- RecipeStorage
- RecipeListFragment
- RecipeIngredientAdapter
- AddIngredientRecipeFragment

---
## Class Name: **RecipeListFragment**
### Responsibilities:
- Show the list of all recipes.
- Allow users to delete recipes by long pressing a recipe.
- Have various sorting options for the list.
- Allow users to add new or edit existing recipes.

### Collaborators:
- Recipe
- RecipeStorage
- RecipeChangeHandlerFragment

---
## Class Name: **ShoppingListFragment**
### Responsibilities:
- Show the user's shopping list.
- Have various sorting options for the list.
- Generates needed ingredients based on meal plan ingredient storage
- Allows users to collect ingredients as they get them

### Collaborators:
- Ingredient
- StoredIngredient
- IngredientDB
- IngredientChangeHandlerFragment

---
## Class Name: **MainActivity**
### Responsibilities:
- Initialize and start the app.
- Add the navigation bar.
- Sets up the Ingredient, Recipe, and Meal Plan Storage Singletons
- Start the home screen fragment.

### Collaborators:
- IngredientListFragment
- HomeScreenFragment
- RecipeListFragment
- MealPlansFragment
- ShoppingListFragment
- BottomNavigationView

---
## Class Name: **MyAppGlideModule**
### Responsibilities:
- Register FirebaseImageLoader to handle StorageReference.

### Collaborators:
- N/A

---