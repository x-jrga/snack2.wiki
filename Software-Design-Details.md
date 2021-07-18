### Snack: Learning Software For Nutrition

***
### Entity Relational Diagram

![Entity Relational Diagram](https://xjrga.github.io/snack/images/snack_idef1x.png)

* Database Design for Snack Software Expressed in Idef1X Language
* It shows relationships between database tables
* Source code was generated with PotatoSql and diagram with Dia

***
### Building Project

1. git clone https://github.com/xjrga/snack.git
2. cd snack
3. mvn clean package
4. cd target
5. unzip Snack-650-app.zip
6. cd Snack-650
7. java -jar Snack-650.jar

***
### Looking At Data in Database While Snack is Running

1. cd snack/resources
2. nano connection.properties and comment out jdbc.url (file) and remove comment mark on jdbc.url (localhost)
3. cd ../data
4. $ ./startDatabase.sh
5. java -jar Snack-650.jar
6. Use your favorite database software to connect to database server
> * driver -> org.hsqldb.jdbc.JDBCDriver (found in hsqldb.jar)
> * url -> jdbc:hsqldb:hsql://localhost/database
7. Shutdown Snack (On menu: Program -> Exit)


