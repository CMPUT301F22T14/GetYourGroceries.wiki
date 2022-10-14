## Classname: **MealPlan**
### Responsibilities:
- Add Recipe
- Delete Recipe
- List Recipies
- Edit Recipe
- Scale Recipe

### Collaborators:
- Recipe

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

## Classname: **ShoppingListActivity**
### Responsibilities: 
- List all shopping list ingredients and their information
- Click on ingredient completion to "pick up" ingredient

### Collaborators:
- HomeScreenActivity