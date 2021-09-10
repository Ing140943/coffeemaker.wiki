|ID|Test Cases          | Requirement ID          | Description    | Expected Result  |
|-|-------------------|------------------------|---------------|-----------------|
|35| testTheUserPayWithEnoughMoney()|G| Test with mock object to pay beverage with enough money.| The user can get the beverage.|
|36| testTheUserPayWithEnoughMoneyRecipes()|G| Test with mock object to pay beverage with enough money which beverage has exist recipe.| The user can get the beverage that exist.|
|37| testTheUserPayWithNotEnoughMoney()|G| Test with mock object to pay beverage with not enough money.| The user can not get the beverage.|
|38| estTheUserPayWithNotEnoughMoneyRecipes()|G| Test with mock object to pay beverage with not enough money which beverage has exist recipe.| The user can not get the beverage.|
|39| testEnoughIngredientsForBeverages()|G| Test with mock object to make beverage with enough ingredients.| The user can get the beverage.|
|40| testNotEnoughIngredientsForBeverages()|G| Test with mock object to make beverage with not enough ingredients.| The user can not get the beverage.|
|41| testNullRecipe()|G| Test with mock object to make beverage with null recipe.| The user can not get the beverage and return the full amount of money that user pay.|
|42| testCalculateAmtSugar()|F| Test with mock object to subtract mount of sugar from total ingredients.| The number of sugar should be correctly.|
|43| testCalculateAmtMilk()|F| Test with mock object to subtract mount of milk from total ingredients.| The number of milk should be correctly.|
|44| testCalculateAmtCoffee()|F| Test with mock object to subtract mount of coffee from total ingredients.| The number of coffee should be correctly.|
|45| testCalculateAmtChocolate()|F| Test with mock object to subtract mount of chocolate from total ingredients.| The number of chocolate should be correctly.|
|46| testValidMakeCoffeeCallMethodCorrectly()|F| Verify that we call method correctly.| The number of call method should be correctly.|