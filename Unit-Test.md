# Unit Test — Unit testing framework
## PHP Unit Test Module 

### Overview:

PHPUnit provides a simple framework for creating a test suite to automate the testing of functions and classes. PHPUnit is inspired by JUnit which was created by Kent Beck and Erich Gamma as a tool for eXtreme Programming. One of the rules of XP is to test small software components as often and early as possible, this way you will not have to fix bugs and errors in the API while setting up and testing larger applications that depend on the class. While unit testing is one of the fundamental rules in XP, you don't have to switch to XP to benefit from PHPUnit. PHPUnit stands alone as a good tool for testing classes or a set of functions and will ease your development cycle and help you to avoid endless debug sessions.

### Actoin:
Normally, you would write a class, do some unsystematic tests using echo() or var_dump(). After this, you use the class in your application and hope everything is ok. To benefit from PHPUnit you should rethink the flow. The best way is to do this:

1. design your class/API

2. create a test suite

3. implement the class/API

4. run the test suite

5. fix failures or errors and go to again

It may seem that this will require a lot of time, but this impression is wrong. Creating the test suite using PHPUnit needs only a few minutes and running the test suite only seconds.

### Design a class:

Let's start with a small example: a string class. First, we create a bunch of functions declarations to work on a string:

<?php

***
class String
{
 //contains the internal data
 var $data;

 // constructor
 function String($data) {
 $this->data = $data;
 }
 // creates a deep copy of the string object
 function copy() {
  }

  // adds another string object to this class
  function add($string) {
  }

 // returns the formated string
 function toString($format) {
  }
  }
?>