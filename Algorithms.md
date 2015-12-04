## Registration page ##

User provides e-mail and a password. The password will not be stored in the database, only a **generated hash of the password** and a pseudo-randomly generated password md5 hash salt.

###Password hashing algorithm###
   1. Grab passowrd from input form
     1.1 If the password has more than 7 characters, proceed.
     1.2 Exception flow - User has less than 8 characters, display error message. Exit flow.
   2. Hash the password with a sha256 algorithm.
   3. The system will generate and store a pseudo-random md5 salted hash.
   4. The password hash from step 2. is concatenated with the salt hash from step 2
   ``` newPassword = sha256hashedPassword + md5SaçtedHash```
   5. The string from step 4. is hashed once more with sha256 to provide the **final password hash**.
   6. The resulting hash from step 5. is stored as password, and the salt from step 3. is stored as salt on the database.

**Note:** Command line in GNU/Linux for generating hash:

```echo -n mypassword | sha256sum (or md5sum)```