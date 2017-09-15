![JUnit Logo](http://www.swtestacademy.com/wp-content/uploads/2015/11/Junit_Logo.png)

***

JUnit was used to test classes in this project. Currently, only the object relational mapping classes, which interface between model classes and database records, have test classes. I do realize, however, that it's incredibly important for all methods throughout a program to have tests written for them.

In the beginning of this project, I didn't believe it was necessary to concern myself with writing tests for the FXML controllers because I didn't believe this program would grow to be as large as it is today. Contrary to my original thoughts, this project has grown to a point where it's becoming difficult to introduce new code at the same rate without accidentally introducing new bugs along the way. Because of this, I've decided to introduce unit tests for more classes with the release of Version 4.