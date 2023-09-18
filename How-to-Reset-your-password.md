# Method 1
- In the login page, click at the "Forgot Password?" link.

  <img src="https://github.com/IonMich/instructor_pilot/assets/19315384/e4d52e4b-2f03-43de-921e-e42532530b61" width="400" />
- Enter your email and click the "Reset Password" button. In you didn't add your email while setting up the program, follow Method 2.

  <img src="https://github.com/IonMich/instructor_pilot/assets/19315384/6840a7ad-9468-4fc6-b908-e47dd9546201" width="400" />
- You will receive a message _**in the terminal**_, which will include a link to the password reset page.


# Method 2 (for admins)
- If you are an admin user and you remember your username, you can run:
  ```shell
  python manage.py changepassword <user_name>
  ```

# Method 3 (for admins)
- If you are an admin user but you don't remember your username, you can run:
  ```shell
  python manage.py createsuperuser
  ```
  This will create a new (secondary) admin account.
- Finally, navigate to the admin panel for users, at `http://127.0.0.1:8000/admin/auth/user/` to find your old username. Then follow method 2 to complete the password reset.