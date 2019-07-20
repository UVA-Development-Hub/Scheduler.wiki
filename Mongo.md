### Mongo Database Interactions
- Here we will detail database interactions, how they're handled (with and without errors), and what to expect from returned data objects.
- To understand the return objects and/or how callback functions are handled, look for the <r>Return</r> block in a specific method.
- Operations which require access beyond what is granted by the API user are marked as <h>Privileged</h>. These cannot be used by those outside of the project's development.
___
<style>
h {
    background-color: yellow;
    color: black;
    padding: 2px;
    margin: 2px;
    font-family: monospace;
    font-size: 19px;
}
r {
    background-color: red;
    color: white;
    padding 2px;
    margin 2px;
    font-family: monospace;
    font-size: 19px;
}
</style>
1. **Interacting with course data**
    - The Course object
        - A course is a dictionary comprised of these attributes:
            | Field           | Description |
            | --------------- | ----------- |
            | \_id            | Randomly generated unique ID number |
            | sis_id          | ID of the course used by SIS |
            | subject         | The department to which the class belongs. Ex: _CS_, _BIOL_, etc. |
            | catalog_number  | Number of the course. For example, the _2150_ in _CS 2150_ . |
            | section         | Section of the course. Usually expressed as _001_, _002_, _101_, etc. |
            | type            | The type of class the course is. _Lecture_, _Discussion_, _Laboratory_, etc. |
            | credits         | The number credits for which the course can be counted as. |
            | title           | Course title. |
            | topic           | Course topic. |
            | status          | Current enrollment status of the course. Ex: _Open_, _Closed_, etc. |
            | desc            | Course description. Some courses use a title and topic, but no description -- some are the other way around; some use both. Take note of this. |
            | enrollment      | A dictionary containing 3 fields relevant to enrollment: `in` (number of people enrolled); `of` (maximum number of enrollments); `waiting` (number of people on the waitlist). |
            | instructors     | An array which contains all instructors involved in the course. Each different array element indicates an instructor, or set of instructors, who are responsible for the corresponding element in the meetings array. |
            | meetings        | An array of meeting objects. A meeting object is a dictionary consisting of 6 fields. `days` |
    - The Term object
        - A term is a dictionary comprised of the following fields:
            Field       | Description
            ------------|------------
            \_id        | The numerical ID of the term. Use this as input to the `searchTerm` method.
            name        | The English name of the term. Ex: _Fall 2019 Semester_
    - `searchTerm(id, specifiers, callback)`
        - Searches the term with id number `id`, filtering according to the provided `specifiers` dictionary. MongoDB has documentation which describes how these dictionaries are to be used. They are known as [queries](https://docs.mongodb.com/manual/tutorial/query-documents/). For reference, the `specifiers` dictionary is passed directly into Mongo's `find()` method.
        - <r>Return:</r>
            - `callback` is executed with any error or response code as the first parameter, and the search results (if any) as the second parameter. Search results are always delivered in the format of an array of course objects, even if the results are 0 or 1 objects.
    - `getTerms(callback)`
        - Retrieves the list of all valid terms in our database, formatted as term objects.
2. **Interacting with program data**
    - The Program object
        - A program, also known as a Major and/or Minor (some programs can be studied as both a major or a minor), is a dictionary made up from the following fields:
            | Field      | Description                                                                                              |
            | ---------- | -------------------------------------------------------------------------------------------------------- |
            | \_id       | A unique identifier for the program.                                                                     |
            | name       | The English name of the program. Ex: _Anthropology_.                                                     |
            | school     | The school which the program is based in. Ex: _CLAS_.                                                    |
            | type       | What type of program it is. Ex: _Major_, _Minor_. Note that most majors can also be minors.              |
            | desc       | A description of the program. If a description was not available, this field is set as _"Not Provided"_. |
            | link       | A URL which leads to the program's description page on the University Registrar's website.               |
    - `getPrograms(typelist, callback)`
        - Accepts `typelist` as an array of strings, which dictate what types of programs you'd like to retrieve. For example, retrieving all majors and minors could be achieved by passing in `['major', 'minor']`.
        - <r>Return:</r>
            - `callback` is executed with either an error status or a dictionary as the only parameter. Returned dictionaries will be formatted as follows: for each value you gave in the `typelist` array, a key will map that string to an array of Program objects of that type. Here's a code snippet to explain how this works:
            - <code>getPrograms(['major', 'minor'], data => {<br>
                &nbsp;&nbsp;<span style="color:green">// Print majors</span><br>
                &nbsp;&nbsp;console.log(data['major']);<br>
                &nbsp;&nbsp;<span style="color:green">// Print minors</span><br>
                &nbsp;&nbsp;console.log(data['minor']);<br>
                });
              </code>
    - `getprogramInfo(name, callback)`
        - Retrieves information about a program, given it's name. Ideal to use in a situation where you already have the name of a relevant program, but are looking to field more information about it
        - <r>Return:</r>
            - `callback` is executed with a Program object as first and only parameter.
3. **Interacting with grade data**

4. **Interacting with user data**
    - The User object
        - A user is a dictionary which consists of the following attributes:
            |Field           | Description                                                                                                                                          |
            |----------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
            |\_id            | Unique authentication ID                                                                                                                             |
            |firstName       | User's first name                                                                                                                                    |
            |lastName        | User's last name                                                                                                                                     |
            |displayName     | User's preferred name                                                                                                                                |
            |profileImg      | URL to the user's profile picture                                                                                                                    |
            |joined          | A date field set to the time when the user first registered with the site.                                                                           |
            |cart            | An array of course references pointing to courses which the user is considering scheduling. References are formatted TermID-SISID. Ex: 1198-10327    |
            |favorites       | An array of course references pointing to courses which the user has 'starred', indicating these courses are or were their favorites.                |
            |enrolled        | An array of references to classes which the user is currently enrolled in. Used to map their schedules onto calendars across the site.               |
            |school          | The school which the user is enrolled in (SEAS or CLAS as of writing). As of now, this is used purely as a statistical measurement.                  |
            |major           | The user's major field of study.                                                                                                                     |
            |double_major    | If applicable, the user's second major field of study.                                                                                               |
            |minor           | If applicable, the user's minor field of study.                                                                                                      |


    - <h>getOneUser(id, callback)</h>
        - Retrieves a user based on their authentication ID number, provided by the `id` parameter.
    - <h>createUser(profile, callback)</h>
        - Creates a new User object in the database, extracting as much information as possible from the given authentication profile object (usually name, ID, and profile photo).
        - <r>Return:</r>
            - `callback` is executed with the new User object as the only parameter.
    - <h>getUsers(callback)</h>
        - Retrieves all users in our Mongo database.
        - <r>Return:</r>
            - An array of user objects is passed as the second parameter to the callback function. The first parameter is an error, if one was encountered (or null).
    - <h>getOrCreateUser(profile, callback)</h>
        - Given an authentication profile, this method checks to see if a user exists. If it does, that User is returned; otherwise, a new User is created and that one is returned.
        - <r>Return:</r>
            - `callback` is executed with the retrieved or created User as the only parameter.
    - <h>updateUser(id, specifiers, callback)</h>
        - Using the provided `id`, a User is retrieved from the database and is updated according to the provided `specifiers` dictionary.
        - This dictionary is in the format of mapping User field names to their new values. For example, {'displayName': 'Bill'}.
        - <r>Return:</r>
            - `callback` is executed with a status message indicating the operation was successful.
