# Decision making

## if Statement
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

## if-then Statement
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

## if-then-else Statement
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

## switch Statement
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

# Looping

## while Statement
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

## do while Statement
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

## for Statement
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

## for each Statement
This is the enhanced for.
```java
int[] numbers = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
for (int number: numbers) {
    System.out.println("number = " + number);
}
```

## continue Statement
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

## break Statement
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