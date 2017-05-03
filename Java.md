# Java Keywords

Complete list of Java keywords

abstract | boolean | break | byte | case | catch
:--- | :--- | :--- | :--- | :--- | :---
**char** | **class** | **const** | **continue** | **default** | **do**
**double** | **else** | **extends** | **final** | **finally** | **float**
**for** | **goto** | **if** | **implements** | **import** | **instanceof**
**int** | **interface** | **long** | **native** | **new** | **package**
**private** | **protected** | **public** | **return** | **short** | **static**
**strictfp** | **super** | **switch** | **synchronized** | **this** | **throw**
**throws** | **transient** | **try** | **void** | **volatile** | **while**
**assert** | **enum** | | | |

# Data Types

1. **byte**: 8-bit, minimum value of -128 and a maximum value of 127 (inclusive). Useful for saving memory in large arrays, where the memory savings actually matters.
2. **short**: 16-bit, minimum value of -32,768 and a maximum value of 32,767 (inclusive). You can use a short to save memory in large arrays, in situations where the memory savings actually matters.
3. **int**: 32-bit, minimum value of -2^31 and a maximum value of 2^31-1.
4. **long**: 64-bit, minimum value of -2^63 and a maximum value of 2^63-1.
5. **float**: Single-precision 32-bit IEEE 754 floating point. Use a float (instead of double) if you need to save memory in large arrays of floating point numbers. This data type should never be used for precise values, such as currency. For that, you will need to use the java.math.BigDecimal class instead.
6. **double**: Double-precision 64-bit IEEE 754 floating point. For decimal values, this data type is generally the default choice. As mentioned above, this data type should never be used for precise values, such as currency.
7. **boolean**: Two possible values: true and false. Use this data type for simple flags that track true/false conditions. This data type represents one bit of information, but its "size" isn't something that's precisely defined.
8. **char**: Single 16-bit Unicode character, minimum value of '\u0000' (or 0) and a maximum value of '\uffff' (or 65,535 inclusive).

## Default values
1. **byte**: 0
2. **short**: 0
3. **int**: 0
4. **long**: 0L
5. **float**: 0.0f
6. **double**: 0.0d
7. **char**: '\u0000'
8. **boolean**: false
9. **String** (or any object): null

# Operators

## Assignment Operator
The equal (=) sign is used for assigning a value to a variable.

### Compound Assignment Operator
+=, -=, *=, /=

```java
x = x + 5;
x += 5;
```

### Relational Operators 
* **>** Greater than 
* **>=** Greater than or equal to
* **<** Less than
* **<=** Less than or equal to

## Equality Operators
* **==** Equal
* **!=** Not equal

### Equality for primitives
Use equals (==) sign

### Equality for Strings
Use equals() method

### Equality for Reference Variables
```java
JButton a = new JButton("Button A");
JButton b = new JButton("Button B");
JButton c = a;
```

> a == b -> false  
> a == c -> true  

### Equals for Object class
The equals() method in class Object works the same way that the operator == does with reference variables
 
## instanceOf 
Used for object references variables only, you can use it to check whether an object is of a particular type

## Arithmetic Operators
* **\+** addition
* **\-** substraction
* **\*** multiplication
* **\/** division
* **\%** remainder (modulus)

## String Concatenation Operator
The plus (+) sign can also be used to concatenate two strings together

```java
String name = "Jesus " + "Serrato";
```

## Increment and Decrement Operators
* **++** Increment (prefix and postfix)
* **--** Decrement (prefix and postfix)

## Conditional Operator (Ternary)
x = (boolean expression) ? value to assign if true : value to assign if false
```java
String status = (language.equals("Java")) ? "What a great language!" : "It is not Java :(";
```

## Logical Operators

### Short-Circuit Logical Operators
* **&&** And
* **||** Or

### Logical Operators (not Short-Circuit)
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

# Control Flow Statements

## Decision making

### if Statement
```
if (boolean condition) {
    //do something if condition is true
}
```
```java
String animal = "dog";
if (animal.equals("dog")) {
    System.out.println("Bark!");
}
```

### if-then Statement
```
if (boolean condition) {
    //do something if condition is true
} else {
    //do something if the condition is false
}
```
```java
String animal = "generic animal";
if (animal.equals("dog")) {
    System.out.println("Bark!");
} else {
    System.out.println("Make any generic animal sound!");
}
```

### if-then-else Statement
```
if (boolean condition) {
    //do something if condition is true
} else if (boolean condition) {
    //do something if condition is true
} else {
    //if any of the previous conditions is true then do something
}
```
```java
String animal = "cat";
if (animal.equals("dog")) {
    System.out.println("Bark!");
} else if (animal.equals("cat")) {
    System.out.println("Meow!");
} else {
    System.out.println("Make any generic animal sound");
}
```

### switch Statement
```java
int day = 6;
switch (day) {
    case 1:  
        System.out.println("Sunday");
        break;
    case 2:  
        System.out.println("Monday");
        break;
    case 3:  
        System.out.println("Tuesday");
        break;
    case 4:  
        System.out.println("Wednesday");
        break;
    case 5:  
        System.out.println("Thursday");
        break;
    case 6:  
        System.out.println("Friday");
        break;
    case 7:  
        System.out.println("Saturday");
        break;
    default: 
        System.out.println("Not a valid day");
        break;
}
```

## Looping

### while Statement
```
while (boolean expression) {
    //execute this block of code
}
```
```java
int i = 0;
while (i < 10) {
    System.out.println("i = " + i++);
}
```

### do while Statement
```
do {
    //execute this block of code first
    //then evaluate boolean expression
} while (boolean expression);
```
```java
int i = 0;
do {
    System.out.println("i = " + i++);
} while (i < 10);
```

### for Statement
```
for (assignment; evaluation; update) {
    //execute this block of code
}
```
```java
for (int i = 0; i < 10; i++) {
    System.out.println("i = " + i);
}
```

### for each Statement
This is the enhanced for.
```java
int[] numbers = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
for (int number: numbers) {
    System.out.println("number = " + number);
}
```

### continue Statement
```java
int [] numbers = {10, 20, 30, 40, 50};
for(int x : numbers ) {
    if( x == 30 ) {
        continue;
    }
    System.out.print( x );
    System.out.print("\n");
}
```

### break Statement
```java
int [] numbers = {10, 20, 30, 40, 50};
for(int x : numbers ) {
    if( x == 30 ) {
        break;
    }
    System.out.print( x );
    System.out.print("\n");
}
```