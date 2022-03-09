### Cloning and Building Project

1. git clone https://github.com/xjrga/snack.git
2. cd snack
3. mvn clean package
4. cd target
5. unzip snack-745-app.zip
6. cd snack-745
7. java -jar snack-745.jar

***
*If you want to build Snack, it needs looks-02 library which I have not been able to upload to maven repository for some strange reason but you can build it (looks-02) from github until problem is fixed*
***
### Looking At Data in Database While Snack is Running
1. cd snack/resources
2. nano connection.properties and comment out jdbc.url (file) and remove comment mark on jdbc.url (localhost)
3. cd ../data
4. $ ./startDatabase.sh
5. java -jar snack-745.jar
6. Use your favorite database software to connect to database server
* driver -> org.hsqldb.jdbc.JDBCDriver (found in hsqldb.jar)
* url -> jdbc:hsqldb:hsql://localhost/database
7. Shutdown Snack (On menu: Program -> Exit)
***
### Snack Screenshot: Food Journal Model Tab
![Snack Screenshot](https://raw.githubusercontent.com/xjrga/xjrga.github.io/master/snack/images/snack650_foodjournal_model.png)
* This is the linear programming model. 
* If you are interested you can run this on [lpsolve](https://sourceforge.net/projects/lpsolve/) to double check results.
***
### Current Environment: Software
*  [netbeans](https://netbeans.apache.org/)
*  [sqlworkbench](https://www.sql-workbench.eu/)
*  [smartgit](https://www.syntevo.com/smartgit/)
*  [lpsolve](https://sourceforge.net/projects/lpsolve/)
*  [maven](https://maven.apache.org/)
*  [hsqldb](http://hsqldb.org/)

### Other Food and Nutrition Software
*  [International Network of Food Data Systems (INFOODS)](http://www.fao.org/infoods/infoods/software-tools/en/)



