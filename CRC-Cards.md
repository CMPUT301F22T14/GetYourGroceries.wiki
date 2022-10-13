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

## Classname: 
### Responsibilities: **StoredIngredient**
- Add/Edit Location
- Add/Edit Best Before Date

### Collaborators:
- Inherits from PlannedIngredient

---

## Classname: 
### Responsibilities: **IngredientStorage**
- List all stored ingredients
- Sort Storage(by description or best before or location or category)

### Collaborators:
- StoredIngredient

