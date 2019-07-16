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
    -
2. **Interacting with program data**

3. **Interacting with grade data**

4. **Interacting with user data**
    - The User object
        - A user is a dictionary which consists of the following attributes:
            Field           | Description
            ----------------|------------
            \_id            | Unique authentication ID
            firstName       | User's first name
            lastName        | User's last name
            displayName     | User's preferred name
            profileImg      | URL to the user's profile picture
            cart            | An array of course references pointing to courses which the user is considering scheduling. References are formatted TermID-SISID. Ex: 1198-10327
            favorites       | An array of course references pointing to courses which the user has 'starred', indicating these courses are or were their favorites.
            enrolled        | An array of references to classes which the user is currently enrolled in. Used to map their schedules onto calendars across the site.
            school          | The school which the user is enrolled in (SEAS or CLAS as of writing). As of now, this is used purely as a statistical measurement.
            major           | The user's major field of study.
            double_major    | If applicable, the user's second major field of study.
            minor           | If applicable, the user's minor field of study.  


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
    -
