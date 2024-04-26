# MySQL and PHP Integration Lab

## `Lab Preparation`

Start your rocky VM

Make sure that httpd and mariadb services are running

Connect to your mysql configuration (mysql -u root -p)

Check to see that the pets database is present

First, we need to create a new MySQL user that Apache/PHP will use to access the DB. (Easy look up)
* Then, replace user and password with your values:

```
GRANT ALL PRIVILEGES ON pets.* To 'lily'@'localhost' IDENTIFIED BY 'lily123';
```

Exit MySQL - and then log back in as your new user (mysql -u user -p) to verify the account works and can access the pets database
* `mysql -u lily -p`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/5b310549-f898-4b14-814a-ccc84ceab831)


***
## `Challenge 1 - Cat birthday lookup form and script`

For this challenge, you will create an html form to look up a cat's birthday from the 'pets' database.  To do this, you can create two files in your /var/www/html directory:

* birthday.html: this file has the form that users can browse to and enter a cat's name
* birthday.php: the php script that the birthday.html form calls and performs a query in the mysql database

Sample birthday.html:

```
<html>
<body>
<form action="birthday.php" method="post">
Look up your cat's birthday! </br>
Cat's Name: <input type="text" name="name" id="name"></br>
<input type="Submit">
</form>
</body>
</html>
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/8008260d-acb8-49d4-98b9-7b67be0b7fec)

Sample birthday.php (Remember: // are comments and not needed)

```
<?php
// Set the vars used for your DB connection, using new acct creds
// Replace the values with your values below
  $username="lily";
  $password="lily123";
  $database="pets";

//Acquire the Cat's name from your html POST
  $name=$_POST['name'];

//Establish MySQL connection called $mysqli
  $mysqli=new mysqli('localhost', $username, $password, $database);


//Define your query - pay close attention to ' and "!
  $query="SELECT * FROM cats WHERE name='".$name."'";

//Run query - result is reurned as a resource id
//If query has error, _LINE_ will print the error from mysql
  $result=$mysqli->query($query) or die($mysqli->error.__LINE__);


//Resource id results must be interpreted
//This while loop will run thru the results row by row & echo name & birth fields
if ($result->num_rows > 0) {
  while($row=$result->fetch_assoc()) {
  echo $row['name']."'s birthday is ".$row['birth']."</br>";
  }
  }
  else {
  echo 'NO RESULTS';
  }
?>
```

***
## `Submit: Screenshot of successful birthday lookup (through browser)`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/484fc8a8-ec2a-4578-8a1f-ef5cec23ef16)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/c71a27b9-5dac-4e4e-a990-53e5b03b9fd0)

***
## `Challenge 2 - Form and script so owner can access their cat's record`

It is easiest to modify the birthday page/script for this challenge so make copies of `birthday.html and birthday.php as owner.html and owner.php`
* `cp birthday.php owner.php`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/057b23cf-6162-4c4a-8bde-e4fe5e3216b8)

Modify owner.html so that the form asks for owner's last name and then calls owner.php
* in addition to the text changes, update name="name" to name="owner" for the input box.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ac4b734a-cc52-47a4-ac53-0579a3c60765)

Modify owner.php so it looks up and displays the cat record for that owner.
* The POST parameter is now called "owner"
* Update the echo line to have the different fields from the database display for the cat's record.
* "</br>" adds a line break if you want them on different lines.

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/c3a07a4f-cc63-4744-8793-2e85ef5a1886)

***
## `Submit: Screenshot of a successful lookup (through browser)`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/5c230c33-a372-48a8-a92d-d1766b63af10)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/11738199-202a-42a5-ba9b-bbf034b93e84)


***
## `Challenge 3 - SQL Injection`

The forms and scripts we have created are vulnerable to SQL injection!  The challenge is to see if you can display all cat's birthdays (birthdate form) and/or records (owner form) using SQL injection.

Hints:
* The key is closely reviewing the "$query = syntax" section.  Spend some time writing out what the query would look like as it is passed to the database.
* You will want to add an OR statement to the WHERE clause that is always true.
* Pay attention to the single quotes!

I was paying attention to the example in the lecture from today and was playing around with the options to see what I could come up with 

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/5d3de191-d150-4b08-acd8-ce61d677dee7)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/397893af-f9ee-457f-9c85-cded4ff1780a)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/34bc1588-0efa-4b8a-85d2-76e7d08f2581)

***
## `Submit: Screenshot with returned records (SQL Injection through browser)`

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/f24ab5d0-9318-4449-8d66-954b2d7e46ac)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/336b3c35-33cf-4698-a584-08f00e260ae3)





