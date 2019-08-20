### To start "Snack: Learning Software for Nutrition" on linux follow the steps below 

1. Clone Snack
> git clone https://github.com/x-jrga/snack2.git
2. Build and package Snack
> cd snack2 <br>
> mvn package
3. Start database
> cd data <br>
> chmod 700 *.sh <br>
> ./startDatabase.sh &
4. Run snack2 application
> cd ../../Snack2-1.0-SNAPSHOT/ <br>
> java -jar Snack2-1.0-SNAPSHOT.jar
5. Exit snack2 application
> Click on Exit
6. Stop database
> cd ../snack2/data <br>
> ./stopDatabase.sh

You would only follow these steps during development. If you download snack from sourceforge you would just need to run jar file (double click on windows).