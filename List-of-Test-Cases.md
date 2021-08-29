|ID|Test Cases          | Requirement ID          | Description    | Expected Result  |
|:-|:-------------------|:------------------------|:---------------|:-----------------|
|1| testActiveSixOptionsInConsole()|A| There are 6 exist options in console.||
|2| testAddValidRecipe()|B| Test create valid recipe.| Can add valid recipe to the recipe book correctly.|
|3| testAddRecipeMoreThan3()| B|The recipe book can contain only 3 recipes as the use case described.| The recipe book should not allow adding the 4th recipe.|
|4| testAddSameRecipe()| B|  Recipe book should have unique recipe.|The recipe book should not allow the addition of duplicate recipes.|
|5| testDeleteExistRecipe()| C| Delete the recipe from the user input.| The recipe book should remove the existing recipe.|
|6| testDeleteNonExistRecipe()| C| Delete the recipe from the user input.| The recipe book should not remove the non-existing recipe.|
|7| testEditExistRecipe| D| Edit the existing recipe in the recipe book.| The recipe that was edited should change.|
|8| testEditNonExistRecipe| D| Edit the non-exist recipe in the recipe book.| The recipe book should not allow editing the non-exist book.|
|9| testAddInventoryWithPositiveInteger| E| Test add CoffeeMaker ingredients to inventory| The number of kinds of stuff in inventory should increase as the user input.|
|10| testAddNegativeIntegerCoffee()| E| Try to add negative number input to the amount of coffee.| It should throw an exception.|
|11| testAddNegativeIntegerMilk()| E| Try to add negative number input to the amount of milk.| It should throw an exception.|
|12| testAddNegativeIntegerSugar()| E| Try to add negative number input to the amount of sugar.| It should throw an exception.|
|13| testAddNegativeIntegerChocolate()| E| Try to add negative number input to the amount of chocolate.| It should throw an exception.|
|14| testAddNonNumCoffee()| E| Try to add non-number input to the amount of coffee.| It should throw an exception.|
|15| testAddNonNumMilk()| E| Try to add non-number input to the amount of milk.| It should throw an exception.|
|16| testAddNonNumSugar()| E| Try to add non-number input to the amount of sugar.| It should throw an exception.|
|17| testAddNonNumChocolate()| E| Try to add non-number input to the amount of chocolate.| It should throw an exception.|
|18| testCheckInventory()| F| Checking the amount of each type in inventory.| The number of each type in inventory.|
|19| testMakeCoffeeWithSufficientResource()| E, F| Can make coffee if we have enough ingredients.| The beverage from order.|

 


