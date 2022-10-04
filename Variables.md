Variables are a key part of programming. In Dern, variable types are inferred by default.<br>
You declare a variable by the following syntax `var <name> = <expression>;`.<br>
Dern currently only support 2 data types: Text and Number. Number is currently only Integer type but will be floating point later.<br>

## Examples
The basic assignment is very simple:
```dern
var name = "Foo";
var number = 5;
var numberTwo = 7;
var numberThree = 5 + 7;
```
Variables support reassignment by the following example
```dern
var name = "Foo";
name = "Bar";
```
Variables currently also support reassignment of data type, although this is subject to change later
```dern
var foo = "Bar";
foo = 5;
```
