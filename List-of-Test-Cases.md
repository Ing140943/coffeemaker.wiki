|ID|Test Cases          | Requirement ID          | Description    | Expected Result  |
|-|-------------------|------------------------|---------------|-----------------|
|1| testAddValidRecipe()|B| Test create valid recipe.| Can add valid recipe to the recipe book correctly.|
|2| testAddInvalidRecipe()|B| Test create invalid recipe.| Can not add invalid recipe to the recipe book correctly.|
|3| testAddRecipeMoreThan3()| B|The recipe book can contain only 3 recipes as the use case described.| The recipe book should not allow adding the 4th recipe.|
|4| testAddSameRecipe()| B|  Recipe book should have unique recipe.|The recipe book should not allow the addition of duplicate recipes.|
|5| testDeleteExistRecipe()| C| Delete the recipe from the user input.| The recipe book should remove the existing recipe.|
|6| testDeleteManyExistRecipes()| C| Delete the recipe from the user input.| The recipe book should remove the existing recipe even we remove many recipes.|
|7| testDeleteNonExistRecipe()| C| Delete the recipe from the user input.| The recipe book should not remove the non-existing recipe.|
|8| testEditExistRecipe| D| Edit the existing recipe in the recipe book.| The recipe that was edited should change.|
|9| testEditNonExistRecipe()| D| Edit the non-exist recipe in the recipe book.| The recipe book should not allow editing the non-exist book.|
|10| testEditMayNotChangeName()|D| The name of menu may not changed.| The name should not be changed.|
|11| testAddInventoryWithPositiveInteger| E| Test add CoffeeMaker ingredients to inventory| The number of kinds of stuff in inventory should increase as the user input.|
|12| testAddNegativeIntegerCoffee()| E| Try to add negative number input to the amount of coffee.| It should throw an exception.|
|13| testAddNegativeIntegerMilk()| E| Try to add negative number input to the amount of milk.| It should throw an exception.|
|14| testAddNegativeIntegerSugar()| E| Try to add negative number input to the amount of sugar.| It should throw an exception.|
|15| testAddNegativeIntegerChocolate()| E| Try to add negative number input to the amount of chocolate.| It should throw an exception.|
|16| testAddNonNumCoffee()| E| Try to add non-number input to the amount of coffee.| It should throw an exception.|
|17| testAddNonNumMilk()| E| Try to add non-number input to the amount of milk.| It should throw an exception.|
|18| testAddNonNumSugar()| E| Try to add non-number input to the amount of sugar.| It should throw an exception.|
|19| testAddNonNumChocolate()| E| Try to add non-number input to the amount of chocolate.| It should throw an exception.|
|20| testCheckInventory()| F| Checking the amount of each type in inventory.| The number of each type in inventory.|
|21| testMakeCoffeeWithSufficientResource()| E, F| Can make coffee if we have enough ingredients.| The beverage from order.|
|22| testMakeCoffeeWithInsufficientResource()| F| We can't make coffee if we don't have enough ingredients.| No beverage out from coffeeMaker.|
|23| testMakeCoffeeWithSufficientPay()|G| We can pay for the beverage if we have enough money.| The user gets the beverage.|
|24| testMakeCoffeeWithInsufficientPay()|G| We can not get the beverage if we don't pay.| The user can not obtain a beverage.|
|25| testMakeCoffeeWithNoneRecipe()|G| We can not get the beverage if it not exist.| The user can not obtain a beverage.|
|26| testMakeCoffeeWithNotEnoughIngredients()|G| We can not serve the coffee if we don't have ingredients even the user can pay| The user can not obtain a beverage.|
|27| testNotEnoughCoffee()|E|We can not make coffee if we don't have enough coffee.| It should throw a Recipe exception.|
|28| testNotEnoughMilk()|E|We can not make coffee if we don't have enough milk.| It should throw a Recipe exception.|
|29| testNotEnoughSugar()|E|We can not make coffee if we don't have enough sugar.| It should throw a Recipe exception.|
|30| testNotEnoughCoffee()|E|We can not make coffee if we don't have enough chocolate.| It should throw a Recipe exception.|
|31| testSetAmountCoffeeOfInventory()|E|We can not set the amount of coffee to negative value.| The inventory should not set the invalid value of coffee.|
|32| testSetAmountMilkOfInventory()|E|We can not set the amount of milk to a negative value.| The inventory should not set the invalid value of milk.|
|33| testSetAmountSugarOfInventory()|E|We can not set the amount of sugar to a negative value.| The inventory should not set the invalid value of sugar.|
|34| testSetAmountChocolateOfInventory()|E|We can not set the amount of chocolate to a negative value.| The inventory should not set the invalid value of chocolate.|

!note test case 35 - 46 are in mock test


