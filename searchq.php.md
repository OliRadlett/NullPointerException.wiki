# NullPointerException
## Searchq
_Last updated 13/03/18 - 09:44_


### searchq.php
**Includes:**
* [connect.php](https://github.com/OliRadlett/NullPointerException/wiki/connect.php)
* header.html


**Scripts**
* [filterSearchQuestions.js](https://github.com/OliRadlett/NullPointerException/wiki/filterSearchQuestions.js)


**Stylesheets**
* External bootstrap stylesheet
* index.css


**URL parameters:**
 
NONE

**Functions**

NONE


**Description:**

searchq.php is used to search for questions on a particular topic, or about a specific error or problem. It's design is similar to qa.php, featuring a central table populated by downloaded questions. Searching for questions does not require a page reload, as the act of searching triggers an asynchronous GET request in filterSearchQuestions.js, which gets downloaded questions from downloadsearchq.php.