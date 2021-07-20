![](https://github.com/sanikaj/Telecomm/blob/master/src/resources/Screenshot%202021-07-20%20at%201.28.50%20PM.png)

Welcome to the Telecomm wiki!
Functions of the Customers UI

1. Insert New Records into the Customers Table 
   1. Name
   2. Email
   3. Phone Number 

2. View All Records 
   1. View All Inserted Records in the DB 
   


Commands to run this code 

HTTP CLient is ReactJS (Port : 3000)

COMMAND
 projectdir> npm start 

Browser: http://localhost:3000 

COMMAND
HTTP Server (GOlang Server)
projectdir> cd src/go
projectdir/src/go> go run main.go

View Client on localhost:3000

1. Enter Name, Email, PhoneNumber

View Server on localhost:8080


MySql DB Schema 
/*MYSql DB Script to Create Tables*/


/*Create Customers Table*/
CREATE TABLE db_telecomm.Customers(
customer_id INT NOT NULL AUTO_INCREMENT,
full_name VARCHAR(100)  NOT NULL, 
email VARCHAR(100) NOT NULL,
create_date DATE,
PRIMARY KEY(customer_id)
) ;

/*Create Telephone Table*/

/*With Foreign Key*/
Create TABLE db_telecomm.Telephone(
 telephone_id INT NOT NULL AUTO_INCREMENT, 
 customer_id INT NOT NULL,  
 phone_number VARCHAR(20), 
 PRIMARY KEY(telephone_id),
 FOREIGN KEY (customer_id) REFERENCES  Customers(customer_id)
);
