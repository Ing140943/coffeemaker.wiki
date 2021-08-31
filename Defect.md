From the test cases, by test 6 requirements. This is our result:

* Total number of bugs: 5    


  *  The bug in ``` Recipe class ```. The bug is we can add the recipe more than 3, but in the requirement, we should add only 3 recipes.
  *  The bug in ```Recipe class```. The bug is even we delete the specific recipe from the ```Recipe book class```, but it still exists in the recipe book.
  *  The bug in ```Recipe class```. The bug is editing the name of the recipe. When we choose the `edit recipe` option. It can't change the recipe name with the new name.
  *  The bug in ```Inventory class```. The bug is about the amount of adding sugar. We can not add positive value for sugar, but it can add the negative integer instead.
  * The bug in ```Inventory class```. The bug is about the amount of coffee when we make the coffee. The amount of coffee should decrease but in this case, it increases. 