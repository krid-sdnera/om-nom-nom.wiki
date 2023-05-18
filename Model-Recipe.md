# Model: Recipe

Recipe data is referenced by [Menus](./Model-Menu) to record the method, [Equipment](./Model-Equipment), and [Ingredients](./Model-Ingredient) which are needed to prepare and serve this recipe.

Equipment items and Ingredients are joined in linking models: [Recipe_Equipment](./Model-Recipe_Equipment), and [Recipe_Ingredients](./Model-Recipe_Ingredient)

## Shape

Field | Type
---|----
name | string
method | string
mealType | string

## Example

```json
{
  "name": "Baked Beans on Toast",
  "method": "1. Open can of baked beans\n2. Cook baked beans in pan\n3. Serve",
  "mealType": "breakfast"
}