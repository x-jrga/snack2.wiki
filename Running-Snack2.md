### To run:

1. Package compiled code in jar distributable format and zip project files up

   mvn package

2. Change to package directory

   cd /opt/repo/Test/Snack2-1.0-SNAPSHOT

3. Start database

   cd data

   ./startDatabase.sh (It will start HSQLDB server 2.5.0 on port 9001)

4. Run snack2 application packaged as a jar file

   java -jar Snack2-1.0-SNAPSHOT.jar

### To exit:

1. Exit snack2 application

2. cd data

   ./stopDatabase.sh

