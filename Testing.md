![JUnit 5 Banner](http://junit.org/junit4/images/junit5-banner.png)

***

JUnit was used for all of the test classes in this project. Currently, only the object relational mapping classes, which interface between model classes and database records, have test classes. I do realize, however, that it's incredibly important for all methods throughout a program to have tests written for them.

In the beginning of this project, I completed a course on JUnit through Lynda.com. Unfortunately, it didn't cover how to test methods dealing with JavaFX GUI features. At the time, I didn't believe it was necessary to concern myself with writing tests for the FXML controllers because I didn't believe this program would grow to be as large as it is today.

Contrary to my original thought, this project has grown to a point where it's becoming difficult to introduce new code at the same rate without accidentally introducing new bugs along the way. Because of this, I've decided to introduce more unit tests with the release of Version 4. Version 4 will include unit tests for classes wherever applicable.

[JUnit Course Completion Certificate from Lynda.com](https://www.lynda.com/ViewCertificate/90959FB65EEF4D55B76680303A8EE3DE?utm_source=directlink&utm_medium=sharing&utm_campaign=certificate)