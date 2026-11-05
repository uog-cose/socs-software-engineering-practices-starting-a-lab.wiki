Class

Class names PascalCase

Variables and Method

Method and variables is camelCase
Avoid single letter x, y, i - counter
Short sentence handIsBust is better than h1
The name should explain what it is doing
Boolean isAWinner
Integer currentAge, ageAtApplication
String firstName
If it does not change use final
Default private for usage
Public only if it is the way into the class or to get information
Protected to use in sub classes
Class level instance and static variable should always use this.
constants should be final static and in UPPERCASE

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

Use Java org.junit.jupiter.api.testand org.junit.jupiter.api.Assertions
Only use assertTrue to test functions returning a boolean
Java assertEquals to compare two items don't use assertTrue( 1 == 1)
assertEquals(expected, actual) - The first parameter is what you expect, the second is the result from the executed code

Checks

Eclipse/Source/Format or Eclipse/Source/Clean Up
IntelliJ/Code/Inspect Code or IntelliJ/Code/Code Cleanup