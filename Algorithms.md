## Registration page ##

User provides e-mail and a password. Only a **generated hash of the password** and a pseudo-randomly generated password md5 hash salt will be stored in the database.

### Password hashing algorithm ###
    1. Grab passwordfrom input form
       1.1 If the password has more than 7 characters, proceed.
       1.2 Exception flow - User has less than 8 characters, display error message. Exit flow.
       1.3 If both passowrd and password validation are the same, proceed.
       1.4 Exception flow - Passwords don't match, display error message. Exit flow.
    2. Hash the password with a sha256 algorithm.
    3. Generate a pseudo-random md5 salted hash.
    4. The password hash from step 2. is concatenated with the salt hash from step 3.:
       ```newPassword = sha256hashedPassword + md5SaçtedHash```
    5. The string from step 4. is hashed once more with sha256 to provide the **final password hash**.
    6. The resulting hash from step 5. is stored as **password** on the database.
    7. The salt from step 3. is stored as **salt** on the database.

** Login algorithm **
    1. 

**Note:** Command line in GNU/Linux for generating hash:

```echo -n mypassword | sha256sum (or md5sum)```