# MySQL Prepared Statements Lab

## `Lab Prep`

Set up MySQL and PHP Server from recent modules

Make sure pets database is loaded 

***
## `Connect to MySQL and the pets database`


***
## `Create a html script with a prepared statement`

Using the birthday html and scripts as a template, you will create a version using prepared statements.Copy birthday.html to birthday-sec.html. Update the new html file to point to birthday-sec.php

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/87d3d5da-f315-460a-b3d7-52dbc45ca756)

***

## Create birthday-sec.php using prepared statements:

* The first part of the php script with the database variables, $name=$_POST['name'] and "$mysqli = new ..." will be the same.

* Then it gets different:

  * Create statements:
    * Example:  $stmt=$mysqli->prepare("SELECT birth from cats where name=?");

  * Bind the parameter to the ? - in our example, what is the cat's name:
    * $stmt->bind_param('s',$variable that you set from the $_POST);

  * Execute with $stmt->execute();

  * Bind the results - you need to set variables for the result of the query - in our example the birthdate + cat's name.
    * $stmt->bind_result($birth);   //This creates the variable with the birthday result

  * To use a If...Else 'No results', you need to use:
    * $stmt->store_result();  //After the bind_result so the script knows how many rows are returned.
    * Then a if ($stmt->num_rows >0) {

  * To fetch the results in a While loop
    * while ($stmt->fetch()) {

  * And then echo the results
    * Example: echo $name."'s birthday is ".$birth;

  * And the Else to close the logic, in case there's nothing matching ... including SQL injection attempts!
    * example: else {
    * echo 'No Results';
    * }

```
<?php
  $username="apache_php";
  $password="password";
  $database="pets";

  $name=$_POST['name'];

  $mysqli=new mysqli('localhost', $username, $password, $database);

  $stmt=$mysqli->prepare("SELECT birth FROM cats WHERE name=?");

  $stmt->bind_param('s', $name);

  $stmt->execute();

  $stmt->bind_result($birth);

  $stmt->store_result();

  if ($stmt->num_rows > 0) {
    while ($stmt->fetch()) {
      echo $name . "'s birthday is " . $birth . "</br>";
    }
  } else {
    echo 'NO RESULTS';
  }

  $stmt->close();
  $mysqli->close();
?>
```

*** 
## `Submissions`

### Submit screenshot of .php file and successful web result

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ad05c45f-5da3-4743-a7fe-80bd662271be)



### Submit screenshot of SQLi attempt & web results using new .php file


