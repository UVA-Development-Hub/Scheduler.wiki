Some notes on behavior:
* /course/[sis_id] will return a course page
    * If no course exists, will send to blank page.
    * If no grades exist, grades will be **false**. Otherwise, is a list.
* /course/[mid] will return a generalized course page
    * If no course exists, will send to blank page.
    * If no grades exist, grades will be **false**. Otherwise, is a list.