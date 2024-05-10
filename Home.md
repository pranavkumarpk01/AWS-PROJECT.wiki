# AWS PROJECT END TO END WORKFLOW WITH DESCRIPTION!

NOTE - LET THE CREATION OF DB AND EC2 BE IN THE SAME REGION!!

1. WE HAVE USED TWO SERVICES ONE IS RDS AND EC2 INSTANCE, WE WILL BE INTEGRATING BOTH THE SERVICES, EC2 IS USED FOR HOSTING A SIMPLE WEBSITE AND RDS IS TO STORE THE DATA ENTERED IN THE WEBSITE!

2. INORDER TO KNOW  ABOUT THIS PROJECT REFER THIS LINK - [PROJECT PART 1](https://www.instagram.com/reel/C6hVWqzSAcx/?igsh=MWo4c21zbzR2aGZ0MQ==)

3. LETS CONFIGURE THE RDS INSTANCE, INSIDE OF THAT WE WILL BE USING SQL DATABASE, INORDER TO STORE ALL THE DATA - [PROJECT PART 2](https://www.instagram.com/reel/C6trEWtSs2D/?igsh=cmwxa2t5MXFleGls)

4. ONCE THE SQL DATABASE IS CREATED WE WILL BE CHECKING WHETHER THE CONNECTION BETWEEN TWO IS SUCCESSFULLY CONFIGURED OR NO, BEFORE PROCEEDING TO IT, WE HAVE INSTALL CERTAIN LIBRARIES! BUT WHY? LIBRARIES WHICH ARE USED ARE 

* **sudo apt-get install python3-flask**  // Installs Flask, a lightweight and versatile Python web framework used for building web applications with ease and flexibility.
* **sudo apt-get install python3-pymysql**  // Installs PyMySQL, a Python library that provides a pure-Python MySQL client for interacting with MySQL databases efficiently and seamlessly.
* **sudo apt-get install python3-boto3** // Installs Boto3, the Python SDK for AWS (Amazon Web Services), enabling developers to interact with various AWS services programmatically and integrate AWS functionalities into Python applications.
* **sudo apt-get install mysql-client**// Installs the MySQL client for managing database connections and executing queries.
* **sudo apt-get install python3**// Installs Python 3, a versatile and powerful programming language used for various applications, including web development, data analysis, and automation.

5.NEXT STEP IS TO CLONE THIS PROJECT WHERE YOU WOULD GETTING THE HTML FILES FOR THE PROJECT, AS WE WANT TO HAVE A GOOD USER INTERFACE, THIS HTML FILES ARE USED. 

6.INORDER TO WRITE THE LOGIC OF API, WE HAVE PYTHON CODE ALSO READY UNDER THE NAME EMPAPP.PY, THIS FILE HANDLES THE LOGIC HITTING THE API AND ACCESSING ANF FETCHING THE INFO FROM THE DATABASE.

7.INORDER TO UNDERSTAND THE COMPLETE CODE DO DM ME AT, WE CAN HAVE A DEDICATED VIDEO FOR THIS TOO, THE ONLY PURPOSE OF NOT COVERING IT HERE, BECAUSE WE ARE MUCH CONCERNED ABT THE SERVICES!

8.AFTER YOU COMPLETE CLONING THE CODE, SO NOW YOU HAVE HTML FILES, WHICH HELPS YOU IN A GOOD INTERFACE AND ALSO YOU HAVE THE LOGIC READY! NOW LETS CONNECT TO THE DATABASE AND START CREATING THE DATABASE AND LETS CREATE THE TABLE FOR IT!

* INORDER TO CONNECT TO THE MYSQL DATABASE THE COMMAND WHICH YOU HAVE TO USE IS** mysql -h (endpoint) -u (your username) -p** (INORDER TO FIND THIS GO TO RDS, THEIR CLICK ON U R INSTANCE, ONCE U CLICK U WILL BE FINDING THE CONNECTION AND SECURITY SECTION , DOWN BELOW JUST COPY THE ENDPOINT AND PASTE IT HERE!)

ONCE THIS IS DONE YOU ARE INSDIE YOUR SQL AND FOLLOW THE BELOW COMMANDS!

* **CREATE DATABASE your_database_name;**

* **USE your_database_name;**

* ****CREATE TABLE employees (****
    **employeeID INT PRIMARY KEY,**
    **fname VARCHAR(20),**
    **lname VARCHAR(20),**
    **primarySkill VARCHAR(20),**
    **location VARCHAR(20)**
**);**

* **show tables**; 

* You can see the tabe which you have created!, lets not use insert command to insert the values, We will be entering the details from the user interface.

TASK 2
1. NOW WE ARE DONE WITH THE DATABSE, GO THE CLONED FOLDER IN THAT YOU WOULD FIND A FILE BY NAME CONFIG.PY, THE ROLE OF THIS FILE IS TO DEFINE THE CONNECTION STRING, DB NAME, DB PASSWORD, EACH AND EVERYTHING WILL BE MENTIONED HERE, SO THE PYTHON CODE WILL TAKE UP THE VALUES FROM HERE AND ESTABLISH THE CONNECTION BETWEEN THE EC2 AND RDS!! 

customhost = ""// INORDER TO FIND THIS GO TO RDS, THEIR CLICK ON U R INSTANCE, ONCE U CLICK U WILL BE FINDING THE CONNECTION AND SECURITY SECTION , DOWN BELOW JUST COPY THE ENDPOINT AND PASTE IT HERE!

customuser = ""// USERNAME GIVEN AT THE TYM OF DB CREATION 

custompass = ""//PASSWORD GIVEN AT THE TYM OF DB CREATION 

customdb = ""//DB NAME  GIVEN AT THE TYM OF DB CREATION 

customregion = ""// REGION AT WHICH YOU HAVE CREATED THE DB

TASK 3
INORDER TO ACCESS THE APPLICATION RUN THE COMMAND  - **sudo python3 (name of the python file)**
Just enter the values and , again go to the database, and use u r database, and use the command **select * from (table name)**.





