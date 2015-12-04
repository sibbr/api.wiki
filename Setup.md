##In order to build and run the API, you need to fill the basic requirements:

- Create a database using [lontra-harvester instructions](https://github.com/WingLongitude/lontra-harvester/wiki/Command-Line-usage#database-creation), based on Liquibase and [liger-data-access](https://github.com/WingLongitude/liger-data-access);
- Populate your database using lontra-harvester tool connected to IPT instances in order to harvest and index DwC-A data;
   - Clone this project's repository

   ```git clone https://github.com/sibbr/api/```
- [Generate authentication database structure](https://github.com/sibbr/api/wiki/Authentication-database-setup)
- Configure database connection
   - Edit [DatabaseConnection.java](https://github.com/sibbr/api/blob/dev/src/main/java/br/gov/sibbr/api/db/DatabaseConnection.java#L31) file to provide connection information to the database
- Configure certificate information for SSL
   - Edit application.properties file to provide ssl server information

** Note: ** the default SSL port used is 8444.

- Build the project. On the command line:

   ```mvn clean package```
- Run the application. On the command line:

   ```java -jar api-{version}.jar```