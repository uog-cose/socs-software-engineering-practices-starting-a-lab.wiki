Class

Class names PascalCase

Variables and Method

Method and variables is snake_case
Avoid single letter x, y, i
Short sentence handIsBust is better than h1
The name should explain what it is doing
Boolean is_found is_a_winner
Integer current_age, age_at_application
String first_name

Code

Aim for high cohession, a method and class should do one thing, SOLID
Aim for low coupling outside of package, it is a blancing act
Remove unused import statements
Removed unused variables
Comments smell, only use of the code is confusing
A complex line of code can be a method, with the name of the method describing what is done
DRY - Don't Repeat Yourself

Working Memory

Your working memory is around five items tops seven
Try to keep to a max seven variables in a method or class level variables
Try to keep to a max of seven methods to call in a class

Unit Tests

Use unittest
Only use assertTrue to test functions returning a boolean
assertEqual to compare two items don't use assertTrue( 1 == 1)
assertEqual(expected, actual) - The first parameter is what you expect, the second is the result from the executed code

Checks

PyCharm/Code/Inspect Code or PyCharm/Code/Code Cleanup