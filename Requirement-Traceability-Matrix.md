|ID| Use Case| Briefly Description | Tested Case ID| Result|
|-|---------------|------------|-----------|------|
|A| Waiting Stage|It should have only 6 different options.|-|-|
|B| Add a Recipe| It should contain only 3 recipes.|1,2,3,4|1: pass, 2: pass, 3: fail, 4: pass|
|C| Delete a Recipe| Delete the existing recipe in the list of CoffeeMaker.|5,6,7|5: fail, 6: fail, 7: pass|
|D| Edit a Recipe| Edit the existing recipe in the list of CoffeeMaker.|8,9,10|8: pass, 9: pass, 10: fail |
|E| Add Inventory| Add the amount of coffee, milk, sugar, and chocolate to inventory in CoffeeMaker.|11-19,21|11: fail,12: pass, 13: fail, 14-19: pass|
|F| Check Inventory| Check the amount of 4 ingredients in inventory.|20,21,22|20: pass, 21: fail, 22: pass|
|G| Purchase Beverage| Pay for the selected recipe from the user.|23,24|23: pass, 24: pass|