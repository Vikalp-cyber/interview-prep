# Polymorphism and it's Types

The word Polymorphism comes from:

- Poly = Many
- Morph = Forms

So,

Polymorphism means "One thing behaving in many different ways."

## Real-Life Example

Imagine one person:

Rahul

Rahul can be:

- A Son for his parents.
- A Husband for his wife
- A Father for his children.
- An Employee in office

Same person, different behaviour depending on the situation.

This is Polymorphism.

## Programming Example

Suppose we have:

```
class Animal{
    void sound(){
         System.out.println("Animal makes sound");
}
}
```
Different animals make different sounds:

```
class Dog extends Animal{
    void sound(){
        System.out.println("Bark");
    }
}

class Cat extends Animal{
    void sound(){
        System.out.println("Meow");
    }
}
```

Now:

```
Animal a;

a = new Dog();
a.sound();

a = new Cat();
a.sound;
```

Output:

```
Bark
Meow
```

Same method:

```
sound()
```

Different behaviour.
This is Polymorphism.

## Types of Polymorphism
There are mainly 2 types:

```
Polymorphism
     |
     +--> Compile Time Polymorphism
     |
     +--> Runtime Polymorphism 
```

1. Compile-Time Polymorphism

Also called:

```
Static Polymorphism
Method Overloading
```

The compiler decides which method to call before the program runs.

### Method Overloading
Same method name but different parameters.

```
class Calculator{
    int add(int a, int b){
        return a + b;
    }
    int add (int a, int b, int c){
        return a + b + c;
    }
}
```

Usage:

```
Calculator c = new Calculator();
c.add(10,20);
c.add(10,20,30);
```

Java Knows at compile time which method to call.

### Overloading by Number of Parameters

```
void print(String name)
```

and

```
void print(String name, int age)
```

Different number of arguments.

Example:

```
class Student{
    void details(String name){
        System.out.println(name);
    }
    void details(String name, int age){
        System.out.println(name + " " + age);
    }
}
```

### Overloading by type of parameters

```
void show(String name)
```

and

```
void show(int id)
```

Example:

```
class Vehicle{
    void start(String name){
        System.out.println("Vehicle name: "+name);
    }

    void start(int id){
        System.out.println("Vehicle Id: "+ id);
    }
}
```

Usage:

```

Vehicle v = new Vehicle();

v.start("Car");
v.start(101);
```

Output:

```
Vehicle Name: Car
Vehicle ID: 101
```

## Easy Trick to Remember Overloading

Same method name

*Different number of parameter*

**OR**

*Different parameter types*

Example:

```
add(int,int)
add(int,int, int)
add(double,double)
```

2. Runtime Polymorphism

Also called:

```
Dynamic Polymorphism
Method Overriding
```

Here JVM decides which method to execute during runtime.

## Method Overriding
Parent already has a method.

Child provides its own implementation.

Example

**Parent**

```
class Vehicle{
    void start(){
        System.out.println("Starting Vehicle");
    }
}
```

**Child Classes**

```
class Car extends Vehicle{
    void start(){
        System.out.println("Starting Car");
    }
}

class Bike extends Vehicle{
    void start(){
        System.out.println("Starting Bike");
    }
}
```

Usage:

```
Vehicle v;
v= new Car();

v.start();

v = new Bike();
v.start();
```
Output:

```
Starting Car
Starting Bike
```

Notice:

```
Vehicle v;
```
is same.
But output changes depending on object.
This is Runtime Polymorphism.

## Why Does Runtime Polymorphism Happen ?

Because:

```
Vehicle v = new Car();
```

Reference type:

```
Vehicle
```

Actual Object:

```
Car
```

JVM Checks the actual object at runtime.

Since object is Car:

```
Car.start()
```
is called.

## Difference Between Overloading and Overriding

| Overloading                      |    Overriding                      |
-------------------------------------------------------------------------
| Same Class                       |  Parent & Child class              |
|Same method name                  |  Same method name                  |
|Different parameters              |  Same parameters                   |
|Compile Time                      |  Runtime                           |
| Static Polymorphism              |  Dynamic Polymorphism              |


## Why Use Polymorphism ?

1. Code Reusability

Without Polymorphism:

```
Car car = new Car();
Bike bike = new Bike();
Truck truck = new Truck();

car.start();
bike.start();
truck.start();
```

With Polymorphism:
```
Vehicle[] vehicles = {
    new Car(), new Bike(), new Truck()
};

for(Vehicle v: vehicles){
    v.start();
}

```

One loop handles all vehicle types.

2. Flexibility

Today:

```
Vehicle v = new Car();
```

Tomorrow:

```
Vehicle v = new Bike();
```

No code changes required elsewhere.

3. Easy Extension

Suppose later we add:

```
class Bus extends Vehicle{
    void start(){
        System.out.println("Starting Bus");
    }
}
```

Existing code still works:

```
Vehicle[] vehicles = {
    new Car(),
    new Bike(),
    new Truck(),
    new Bus()
};
```
No changes needed in the loop.

### Disadvantages

1. Debugging can be hard

Example:

```
Vehicle v = getVehicleFromDatabase();
v.start();
```

Question: 

```
Which start() method is called ?
Car?
Bike?
Truck ?
```

You don't know untill the runtime.

2. Small Performance Cost

When:

```
v.start();
```

JVM first checks:

```
Which actual object is this ?
```

Then calls the correct method.
This lookup takes a tiny amount of time.
Usually negligible.

-------------------------------------------------------------------------

## Most Asked Interview Questions

### What is polymorphism ?

Polymorphish is the ability of an object to take multiple forms and perform different actions using the same method name.


### How many types of Polymorphism are there ?
1. Compile-Time Polymorphism (Method Overloading)
2. Runtime polymorphism (Method Overriding)

### What is Method Overloading ?

Same method name with different parameters.

Example:

```
add(int,int)
add(int,int,int)
```

### What is Method Overriding ?

Child class provides its own implementation of a parent class method.

Example:

```
Vehicle -> start()
Car -> start()
Bike -> start()
```

### Which Polymorphism is Faster ?

Compile Time Polymorphism
Because method is decided during compilation.

### Which Polymorphism uses Inheritence ?

Runtime Polymorphism (Method Overriding)
Because it requires Parent-Child relationship







