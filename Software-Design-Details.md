### Snack: Learning Software For Nutrition

***
### Entity Relational Diagram

![Entity Relational Diagram](https://xjrga.github.io/snack/images/snack_idef1x.png)

* Database Design for Snack Software Expressed in Idef1X Language
* It shows relationships between database tables
* Source code was generated with PotatoSql and diagram with Dia

***
### Building Project

git clone https://github.com/xjrga/snack.git
cd snack
mvn clean package
cd target
unzip Snack-650-app.zip
cd Snack-650
java -jar Snack-650.jar
