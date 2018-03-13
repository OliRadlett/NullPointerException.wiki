# NullPointerException
## Download Questions
_Last updated 13/03/18 - 09:36_


### downloadquestions.php
**Includes:**
* [connect.php](https://github.com/OliRadlett/NullPointerException/wiki/connect.php)


**Scripts**

NONE


**Stylesheets**

NONE


**URL parameters:**
 
NONE

**Functions**
* hot($result) - Uses the "hot" algorithm on the data requested from the database, and outputs it in the format used by qa.php. Not 100% sure how this algorithm works, "adapted" it from Reddit's content aggregation algorithm.
* notHot($result) - Outputs the data requested from the database in the format used by qa.php. Does not use any algorithm as "top" and "new" filtering is done in the MySQLi query.
* sortOrder($a, $b) - Custum sorting function used in the PHP built-in method "usort". Used to sort the multidimensional question data array by the question score.

**Description:**

downloadsquestions.php is the backend to qa.php. It downloads and filters the questions from the database to match the specified parameters (hot, top, new). The downloaded questions are got via filterQuestions.js, and are then used to populate the questions table on qa.php. filtering the questions on qa.php doesn't require a page reload.