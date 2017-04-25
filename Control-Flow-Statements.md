# Decision making

## if Statement
```
if (boolean condition) {
    //do something if condition is true
}
```
```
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
```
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
```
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
```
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

## do while Statement

## for Statement

## for each Statement

## continue Statement

## break Statement