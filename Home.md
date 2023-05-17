Welcome to the om-nom-nom wiki!

This software package allows a user to plan, track and optimise the menu aspects of event style catering.

## Relationships

[Events](./wiki/Model-Event) [M-M] [Recipe](./wiki/Model-Recipe): relationship provided by [Event_Recipe](./wiki/Model-Event_Recipe)  
1 [Events](./wiki/Model-Event) can be associated with many [Recipe](./wiki/Model-Recipe)s  
1 [Recipe](./wiki/Model-Recipe) can be associated with many [Events](./wiki/Model-Event)s

[Recipe](./wiki/Model-Recipe) [M-M] [Equipment](./wiki/Model-Equipment): relationship provided by [Recipe_Equipment](./wiki/Model-Recipe_Equipment):  
1 [Recipe](./wiki/Model-Recipe) can be associated with many [Equipment](./wiki/Model-Equipment)  
1 [Equipment](./wiki/Model-Equipment) can be associated with many [Recipe](./wiki/Model-Recipe)s

[Recipe](./wiki/Model-Recipe) [M-M] [Ingredients](./wiki/Model-Ingredient): relationship provided by [Recipe_Ingredients](./wiki/Model-Recipe_Ingredient):  
1 [Recipe](./wiki/Model-Recipe) can be associated with many [Ingredients](./wiki/Model-Ingredient)s  
1 [Ingredients](./wiki/Model-Ingredient) can be associated with many [Recipe](./wiki/Model-Recipe)s
