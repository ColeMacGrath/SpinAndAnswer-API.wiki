1. Go to folder path by terminal
2. Initialize the application by `node app.js` if you're running only local, by `heroku web local` if you are already logged in Heroku or by nodemon if you prefer it
## Local testing
* For local testing you need to change the postman URL for your local one, then run
* Ensure [database](https://1drv.ms/u/s!ArVWVB2r2uzhgpFrh58BmGmSjAYh4A) is created with the correct parameters
## Online testing
* For online testing just run [postman collection](https://1drv.ms/u/s!ArVWVB2r2uzhgpFqcXVkW3q5PrZjHA)
## Types of tests
### Postive
In these test cases you will always get affirmative response codes, that is, they will always be supposed to be executed correctly
### Negative
In these test cases you will always get negative response codes, they will always be supposed to be executed incorrectly
## Folders distribution
* Admin: The tests within this folder will be executed as a user with administrator privileges and will have access to all routes without restrictions
* User: The tests within this folder will be executed as a user without administrator privileges and will be restricted in several requests
* Expired Session: The tests within this folder will be executed as a user without administrator privileges, in addition the session will be expired so it won't have access to almost any site except login, start screen and password recovery
## Token structure
If you want to create a custom token, you must use the following structure:
### Token example
* {"token_id":5,"user_id":5,"created_at":"2018-10-29T21:42:18.000Z","expires":168,"type":"s","active":1}
#### Where:
* token_id: Token's ID stored in database
* user_id: User's ID to which the token refers
* created_at: Date on which the token was created in timestamp format
* expires: Number of hours it will take the token to expire since its creation
* type: "s" = session (168 hours by default), "r" restore password (6 hours by default)
* active: Indicates if the token is still valid
## Users for test
### Admin
* Mail: rolesaji@gmail.com
* Password: rosa
### User (without admin privileges)
* Mail: Dianagac97@gmail.com
* Password: diana
### User (with expired session)
* Mail: juan@gmail.com
* Password: juanito