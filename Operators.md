# Assignment Operator
The equal (=) sign is used for assigning a value to a variable.

## Compound Assignment Operator
+=, -=, *=, /=

```java
x = x + 5;
x += 5;
```

# Relational Operators 
* **>** Greater than 
* **>=** Greater than or equal to
* **<** Less than
* **<=** Less than or equal to

# Equality Operators
* **==** Equal
* **!=** Not equal

## Equality for primitives
Use equals (==) sign

## Equality for Strings
Use equals() method

## Equality for Reference Variables
```java
JButton a = new JButton("Button A");
JButton b = new JButton("Button B");
JButton c = a;
```

> a == b -> false  
> a == c -> true  

## Equals for Object class
The equals() method in class Object works the same way that the operator == does with reference variables
 
# instanceOf 
Used for object references variables only, you can use it to check whether an object is of a particular type

# Arithmetic Operators
* **\+** addition
* **\-** substraction
* **\*** multiplication
* **\/** division
* **\%** remainder (modulus)

#String Concatenation Operator
The plus (+) sign can also be used to concatenate two strings together

```java
String name = "Jesus " + "Serrato";
```

# Increment and Decrement Operators
* **++** Increment (prefix and postfix)
* **--** Decrement (prefix and postfix)

# Conditional Operator (Ternary)
x = (boolean expression) ? value to assign if true : value to assign if false
```java
String status = (language.equals("Java")) ? "What a great language!" : "It is not Java :(";
```

# Logical Operators

## Short-Circuit Logical Operators
* **&&** And
* **||** Or

## Logical Operators (not Short-Circuit)
* **&** And
* **|** Or

```java
int z = 5;
if (++z > 5 || ++z > 6) z++; // z = 7 after this code
```
```java
int z = 5;
if (++z > 5 | ++z > 6) z++; // z = 8 after this code
```