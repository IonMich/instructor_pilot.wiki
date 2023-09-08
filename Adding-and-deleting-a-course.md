# Adding a course

On the home page of the app, `127.0.0.1:8000`, click on the `+` button:

<img width="547" alt="add_course_button" src="https://github.com/IonMich/instructor_pilot/assets/19315384/afdb0d46-9493-4a4d-a55c-679c861db2d5">

A new window will appear with fields for the course code and the course term.

<img width="512" alt="add_course_modal" src="https://github.com/IonMich/instructor_pilot/assets/19315384/eff251d8-e9fb-4035-9104-ac51117d3c2e">

If you enable the option `Sync from Canvas`, the course will be created only if a course with the same course code and semester is found in the connected canvas account.

# Deleting a Course

While there is no option to delete a course from the regular user interface, as with most other database tasks, this can be achieved from the app's admin panel at `127.0.0.1:8000/admin`. Navigate to the list of courses at `http://127.0.0.1:8000/admin/courses/course/` and select the course that you want to delete. In the `actions` dropdown menu, select `Delete selected courses` and click the `Go` button. In the verification page click on `Yes, I'm sure`.

<img width="455" alt="delete_course_admin" src="https://github.com/IonMich/instructor_pilot/assets/19315384/19554bbb-7524-4196-9b42-e3a504788a09">




