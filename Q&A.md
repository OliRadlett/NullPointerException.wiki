# NullPointerException
## Q&A
_Last updated 04/03/18 - 17:14_


### qa.php
**Includes:**
* [connect.php](https://github.com/OliRadlett/NullPointerException/wiki/connect.php)
* header.html


**Scripts**
* [filterQuestions.js](https://github.com/OliRadlett/NullPointerException/wiki/filterQuestions.js)


**Stylesheets**
* External bootstrap stylesheet
* index.css


**URL parameters:**
 
NONE

**Functions**

NONE


**Description:**

qa.php is the main page for the Q&A system. It's main feature is the "Featured Questions" table in the centre of the page, which can be filtered via a dropdown. It allows users to filter questions by three catagories: "Top" (Highest voted questions), "New" (Newest questions asked) and "Hot" (Questions sorted by a combination of age and votes based of the content aggregation algorithm used by Reddit). The questions in the table are all links to question.php using a URL parameter to show the specific question. It also features a button to ask a question and a search bar for searching questions (_soon..._).