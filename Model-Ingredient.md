# Model: Ingredient

Ingredient data is referenced by [Recipes](./Model-Recipe) to help plan for what an individual recipe might need.

## Shape

Field | Type
---|----
name | string
supplier | string
packetSize | int
packetUnit | string
packetCost | decimal(2)
isPerishable | boolean
storage | string

## Example

```json
{
  "name": "Baked Beans",
  "supplier": "Preparation Utensil",
  "packetSize": 425,
  "packetUnit": "g",
  "packetCost": 1.5,
  "isPerishable": false,
  "storage": "Den: Shelf 3",
}