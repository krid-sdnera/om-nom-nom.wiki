Welcome to the om-nom-nom wiki!

This software package allows a user to plan, track and optimise the menu aspects of event style catering.

## Relationships

[Events](./Model-Event) [M-M] [Recipe](./Model-Recipe): relationship provided by [Event_Recipe](./Model-Event_Recipe)  
1 [Events](./Model-Event) can be associated with many [Recipe](./Model-Recipe)s  
1 [Recipe](./Model-Recipe) can be associated with many [Events](./Model-Event)s

[Recipe](./Model-Recipe) [M-M] [Equipment](./Model-Equipment): relationship provided by [Recipe_Equipment](./Model-Recipe_Equipment):  
1 [Recipe](./Model-Recipe) can be associated with many [Equipment](./Model-Equipment)  
1 [Equipment](./Model-Equipment) can be associated with many [Recipe](./Model-Recipe)s

[Recipe](./Model-Recipe) [M-M] [Ingredients](./Model-Ingredient): relationship provided by [Recipe_Ingredients](./Model-Recipe_Ingredient):  
1 [Recipe](./Model-Recipe) can be associated with many [Ingredients](./Model-Ingredient)s  
1 [Ingredients](./Model-Ingredient) can be associated with many [Recipe](./Model-Recipe)s
