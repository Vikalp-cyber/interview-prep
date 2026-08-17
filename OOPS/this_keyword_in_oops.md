# This Keyword in OOPS

The this keyword is one of the most important concept in Java OOP. Think of it as:
*this means the current object that is executing the code.*

when an object calls a method, Java  automatically provides a reference to that object using this.

## Understanding with a Real-life Example

Suppose we have a class Person.

```
Person p1 = new Person("Alice");
Person p2 = new Person("Bob");
```

Here:

* p1 is one object
* p2 is another object.

When:

```
p1.display();
```

inside display(), this  refers to p1.

When:

```
p2.display();
```

inside display(), this  refers to p2.

So:

```
this = current object
```

## Why do we need this ?

Imagine a constructor:

```
class Person{
    String name;
    Person(String name){
        name = name;
    }
}
```

Looks correct, right ?

Actually it's wrong.

Here:

```
name = name;
```

Java get confused.
There are two variables named name:

1. Instance variable

```
String name;
```

2. Constructor parameter

```
Person(String name)
```

Both have same name.

java uses the nearest variable first, so:

```
name = name;
```
means:

```
parameter name = parameter name;
```

The instance variable never gets updated.

## Using this to Access Instance Variables.

```
class Person{
    String name;
    Person(String name){
        this.name = name;
    }
}
```

Here:

```
this.name
```
means: 

*The name variable belonging to the current object.*

So:

```
this.name = name;
```
means:

```
instance variable = parameter
```

**Memory Visualization**

```
Person p = new Person("Alice");

```

Object in memory:

```
p
 |
 +-----> Person Object
          name = null

```
Constructor runs:

```
this.name = name;
```

becomes:

```
object.name = "Alice";
```

Now:

```p
 |
 +-----> Person Object
          name = "Alice"
```

## Calling Methods Using this

```
class Person{
    void display(){
        System.out.println("Hello");
    }
    void show(){
        this.display();
    }
}
```
Here:

```
this.display();
```

means:

```
Call display() on current object
```

Equivalent to:

```
display();
```

Java Automatically assumes:

```
this.display();
```

### Example

```
Person p = new Person();
p.show();
```

Flow:
```
show()
  |
  +--> this.display()
           |
           +--> display()

```
## Constructor Chaining

Sometimes one constructor needs another constructor.

Instead of repeating code:

```
class Person{
    String name;
    int age;

    Person(){
        name = "Unknown";
        age = 0;
    }
    Person(String name){
        this.name = name;
        age = 0;
    }
}
```

This repeats code.
Better Approach:

```
class Person{
    String name;
    int age;
    Person(){
        this("Unknown", 0);
    }
    Person(String name){
        this(name,0);
    }
    Person(String name , int age){
        this(name,age);
    }
}
```

Flow:

```
new Person("Alice");
```
calls:

```
Person(String name);
```

which calls:
```
this(name, 0);
```
which calls:
```
Person(String name, int age);
```

So initialization happens only once.

### Important Rule

```
this(...)
```
must be the first statement in a constructor.

Correct

```
Person(){
    this("Unknown");
}
```

Wrong

```
Person(){
    System.out.println("Hello");
    this("Unknown");
}
```

Compilation Error.

## Returning Current Object (return this)

Used for Method Chaining.

Example:

```
class Person{
    String name;
    int age;

    Person setName(String name){
        this.name = name;
        return this;
    }

    Person getAge(int age){
        this.age = age;
        return this;
    }

    void display(){
        System.out.println(name + " " + age);
    }
}

```

Now:

```
Person p = new Person();

p.setName("Alice").setAge(25).display();
```

**How It Works**

Step 1:

```
setName("Alice")
```

returns:

```
this
```

which is the same object.

Then:

```
.setAge(25)
```

Again returns:

```
this
```

Then:

```
.display()
```

runs on the same object.

**Visual Flow**

```
Person Object
      |
      +--> setName()
              |
              +--> return this
                         |
                         +--> setAge()
                                    |
                                    +--> return this
                                               |
                                               +--> display()
```

## Passing Current Object as parameter

Sometimes a method needs the current object.

```
class Person{
    void greet(Person p){
        System.out.println("Hello "+ p);
    }

    void introduce(){
        greet(this);
    }
}
```

**What Happens?**

```
Person p = new Person();
p.introduce();
```

Inside:

```
greet(this);
```

means:

```
greet(current object);
```

Equivalent to :

```
greet(p);
```

### Real Use Case

Frameworks often need the current object.

Example:

```
event.register(this);
```

Meaning:

```
Register current object
```

## Passing Current Object to Constructor

```
class A{
    A(B obj){
        System.out.println("Received B object");
    }
}

class B {
    B(){
        A a = new A(this);
    }
}
```

Here:

```
new A(this);
```

passes current B object.

## Difference Between this and super

Many beginners confuse these.

**this**
Refers to current class object.

```
this.name
```

means:

```
current object's name
```

**Super**

Refers to parent class object.

```
super.name
```

means:

```
parent class variable
```

Example:

```
class Animal{
    String name = "Animal";
}

class Dog extends  Animal{
    String name = "Dog";

    void print(){
        System.out.println(this.name);
        System.out.println(super.name);
    }
}


```
