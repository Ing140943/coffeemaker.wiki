The Computer Science department at NCSU has a new building on Centennial Campus. We all know that computer scientists love caffeine,
so the CSC department is planning on installing a CoffeeMaker in a lounge across the hall from the 24-hour computer lab. Our job is to test
and model the functionality of the CoffeeMaker. We are only working with the logic code behind the hardware, so only a command-line
the interface is used for manual testing. Here is a partial listing of requirements for the CoffeeMaker system. Use this as a reference when
completing the CSC 326 tutorials.

### Waiting State
* When the Coffee Maker is not in use it waits for user input. There are six different options of
user input: 1) add a recipe, 2) delete a recipe, 3) edit a recipe, 4) add inventory, 5) check
inventory, and 6) purchase beverage.

### Add a Recipe
* Only three recipes may be added to the CoffeeMaker. A recipe consists of a name, price,
units of coffee, units of milk, units of sugar, and units of chocolate. Each recipe name must
be unique in the recipe list. The price must be handled as an integer. A status message is
printed to specify if the recipe was successfully added or not. Upon completion, the
The coffeeMaker is returned to the waiting state.

###  Delete a Recipe
* A recipe may be deleted from the CoffeeMaker if it exists in the list of recipes in the
CoffeeMaker. The recipes are listed by their name. Upon completion, a status message is
printed and the Coffee Maker is returned to the waiting state.

### Edit a Recipe
* A recipe may be edited in the CoffeeMaker if it exists in the list of recipes in the
CoffeeMaker. The recipes are listed by their name. After selecting a recipe to edit, the user
will then enter the new recipe information. A recipe name may not be changed. Upon
completion, a status message is printed and the Coffee Maker is returned to the waiting
state.

###  Add Inventory
* Inventory may be added to the machine at any time from the main menu and is added to
the current inventory in the CoffeeMaker. The types of inventory in the CoffeeMaker are
coffee, milk, sugar, and chocolate. The inventory is measured in integer units. Inventory
may only be removed from the CoffeeMaker by purchasing a beverage. Upon completion, a
status message is printed and the CoffeeMaker is returned to the waiting state.

###  Check Inventory
* Inventory may be checked at any time from the main menu. The units of each item in the
inventory are displayed. Upon completion, the Coffee Maker is returned to the waiting state.

###  Purchase Beverage
* The user selects a beverage and inserts an amount of money. The money must be an
integer. If the beverage is in the recipe book and the user paid enough money the
beverage will be dispensed and any change will be returned. The user will not be able to
purchase a beverage if they do not deposit enough money into the CoffeeMaker. A user's
money will be returned if there is not enough inventory to make the beverage. Upon
completion, the Coffee Maker displays a message about the purchase status and is
returned to the main menu.




