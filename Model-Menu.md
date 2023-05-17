# Model: Menu

Menu data is assigned to an [Event](./Model-Event) to include the [Recipes](./Model-Recipe) in the calculations for that event.

## Shape

Field | Type
---|----
event | [Event](./Model-Event)
date | string
mealType | string
recipe | [Recipes](./Model-Recipe)

## Example

```json
{
  "event":  1,
  "date": "2023-01-01T08:00:00AEST",
  "mealType": "breakfast",
  "recipe":  4
}