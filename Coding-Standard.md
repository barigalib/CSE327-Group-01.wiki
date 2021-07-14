**# Coding Standards: (PHP)**

**## Naming Conventions:**
Variable Name:
In PHP a variable name starts with a $ sign, for example:
$value = 5 ;
$text = “Hi there!”;

**## Constants Name:**
The constants name starts with a letter or underscore and does not change during the script. The define() function is used to declare constants, for example:
define(“H”, “Hello”);

**## Functions name:**
Functions name starts with the word “function”. For example:
Function Name_of_function(){
// Code;
}

**## Class Name:**
Class names are declared with the keyword “class”. Example:
class class_name(){
 //Code;

}
**##  **
**## Exception Name:**
Exception is used to describe an error and is thrown by PHP functions and classes. A ”throw” statement allows to throw an exception. Example:
function Func_name($variable1, $variable2){
if (conditions_match){
throw new Exception(“Error”);
}
}  
**##  Indentation:**
Indentation reflects logical structure. Real tabs should be used instead of spaces.
[tab]$fur = ‘value1’;
[tab]$fur2 = ‘value2’; 


