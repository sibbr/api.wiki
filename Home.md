Welcome to the SiBBr API wiki!

Here you will find informations about approach, logic, architecture, requirements, configuration, instantiation and implementation details about this project.

The purpose of this tool is to provide a simplified public access to the data that feeds the [SiBBr Biodiversity Explorer](http://gbif.sibbr.gov.br/explorador), from a PostgreSQL database. The database schema is provided by the [liger-data-access](https://github.com/WingLongitude/liger-data-access/) tool.

The API has a basic **authentication and authorization** system that depends on a user/password login. Each user may access a dashboard once properly identified, and the dashboard always displays a valid token for the user to access data. 

The tokens expire after 7 days. After that, the next time the user logs in to its dashboard, a new valid token will be available.

Therefore, in order to access data the users MUST provide their valid token as a parameter for the query.

There is a registration page, where anyone can register for an account in the system. After registration, your account will be created without permission to data access. This permission must be manually granted by the system administer.

There is a simple administrative procedure that provides a default admin user with administrative permissions. This user should have his account updated with a new password to replace the default one and avoid obvious security reasons. This user is basically responsible for evaluating the new users.

So, the admin can list all users, authorized and unauthorized, and given a user id, he can grant access to such user. The idea is to insert a human factor that can evaluate and manage the users requesting access to the API.

After authorization granted to the user, the system will provide the user with a valid token every time the user logs in.

**Note: the token expiring rules apply to both regular and admin users.**