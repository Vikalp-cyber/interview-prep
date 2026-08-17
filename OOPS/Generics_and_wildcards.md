# Generics in Simple Words

Imagine you have a box.

Normally, the box can store anything:

```
Object box;
```
You can put:

```
box = "Hello";
box = 10;
box = false;
```

**Problem**
When taking the data out Java doesn't know the exact  type.

```
String name = (String) box;
```
You need type casting and may get errors.

## What is Generics ?

Generics allow you to tell Java:

"This box will only store a specific type."

Example:

```
List<String> names = new ArrayList<>();
```

Now this list can store only Strings.

```
names.add("Aryan");   // ✅
names.add("Rahul");   // ✅
names.add(10);        // ❌ Error
```

## Why Do We Need Generics

Without Generics:

```
ArrayList list = new ArrayList();

list.add("Aryan");
list.add(10);
```

later:

```
String name = (String) list.get(1);

```
Runtime error.

Because 10 is integer, not String

With Generics:

```
ArrayList<String> list  = new ArrayList<>();

list.add("Aryan");
list.add(10);
```

Error is caught before running the program.

## Generic Class

Suppose we want a box that can store any type.

Without Generics:

```
class Box{
    Object value;
}
```

with generics:

```
class Box<T>{
    T value;
}
```
Here T is type

Usage:

Store Integer:

```
Box<Integer> box = new Box<>();

box.value = 10;
```

Same class works for multiple data types.

## Generics Methods

Normal Methods:

```
void print(String value)
```
Only works for string

Generic Method:

```
<T> void print(T value)
```

Works for any type.

Example:

```
public static <T> void print(T value){
    System.out.println(value);
}
```

Usage:
```
print("Hello");
print(10);
print(10.5);
```

Output:

```
Hello
10
10.5
```

One method handles everything

## Multiple Generic Types

Example:

```
class Pair<T,U>{
    T first;
    U second;

    Pair(T first, U second){
        this.first = first;
        this.second = second;
    }
}
```

Usage:

```
Pair<String,Integer> student = new Pair<>("Aryan", 100);
```

### Benifits of Generics

1. Type Safety

```
List<String> name
```

Only String allowed.

2. Code Reusability

One class words for many types.

```
Box<Integer>
Box<String>
Box<Double>
```

3. No Type casting

Without Generics:

```
String name = (String) list.get(0);
```

With generics:

```
String name = list.get(0);
```
cleaner code.

## What are Wildcards ?

Wildcard means:

```
?
```
Which means:

*I don't know the type*

Example:

```
List<?> list
```

This means:

```
List of anything
```
Could be:

```
List<String>
List<Integer>
List<Double>
```

All are allowed.

Example:

```
public void printList(List<?> list){
    for(Object item: list){
        System.out.println(item);
    }
}
```
Usage:

```
printList(List.of("A", "B"));
printList(List.of(1,2,3));

printList(List.of(1.1,2.2));
```

Output:

```
A
B

1
2
3

1.1
2.2
```
One method works for everyy list.

## Types of Wildcards

### Unbounded Wildcard

```
?
```

Means:

```
Any type
```

Example:

```
List<?>
```

Accepts:

```
List<String>
List<Integer>
List<Double>
```

### Upper Bounded Wildcard

```
? extends Number
```

means:

*Number or its child classes*

Accepts:

```
List<Integer>
List<Double>
List<Float>
```

Not allowed:

```
List<String>
```
Example:

```
void printNumbers(List<? extends Number> list)
```

### Lower Bounded Wildcard

```
? super Integer

```
Means:

*Integer or its parent classes*

Accepts:

```
List<Integer>
List<Number>
List<Object>

```

Used most commonly when adding data.

Example:

```
void addNumber(List<? super Integer> list)
```


# Simple Interview Answer

*Generics allow classes, methods, and collections to work with different data types while maintaining type safety.*

*Wildcards represent an unknown type and provide flexibility when working with generic collections.*

