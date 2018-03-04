# NullPointerException
## Filter Questions
_Last updated 04/03/18 - 17:13_


### filterQuestions.js
**Includes:**

NONE


**Scripts**

NONE


**Stylesheets**

NONE


**URL parameters:**
 
NONE

**Functions**
* Download() - Gets the value of the select dropdown and creates an XMLHttpRequest object to send a GET request to fetch the questions downloaded in downloadquestions.php
* Output() - Deletes all questions in the questions table on qa.php and adds the questions fetched from downloadquestions.php.
* createElements(questionArray, table) - Loops through the array of downloaded questions and appends them to the table on qa.php
* appendChildren(parent, ...children) - Helper function used to append multiple children to an parent element


**Description:**
filterQuestions.js is used to asynchronously fetch the questions downloaded from the database from downloadquestions.php. It is called from qa.php.