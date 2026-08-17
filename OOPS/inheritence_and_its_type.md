# What is Inheritence ?

A child class can use the properties and methods of a parent class.

Real-life example:

```
Father
   |
   └── Son
```

The son inherits some qualities from his father.

Similarly in Java:

```
class Animal{
    void eat(){
        System.out.println("Eating");
    }
}

class Dog extends Animal{

}
```
Here:

- Animal = Parent Class (Super class)
- Dog = Child Class (Sub Class)

Since Dog extends Animal, Dog automatically get eat().

```
Dog dog = new Dog();
dog.eat();
```

Output:
```
Eating
```

Even though eat() is not written inside  Dog.

## Why Do We use Inheritence ?

Without Inheritence :

```
class Dog{
    void eat(){
        System.out.println("Eating");
    }
}
class Cat{
    void eat(){
        System.out.println("Eating");
    }
}
```

Same Code repeated.

With inheritence:

```
class Animal{
    void eat(){
        System.out.println("Eating");
    }
}
class Dog extends Animal{}

class Eat extends Animal {}
```

Now both Dog and Cat can use eat().

This is called Code Reuse.

## Types of Inheritence

There are 5 types:

```
Inheritance
    |
    +--> Single
    +--> Multilevel
    +--> Hierarchical
    +--> Multiple
    +--> Hybrid
```

### Single Inheritence

One child inherits from one parent.

```
Animal
   |
   └── Dog
```

Example:

```
class Animal{
    void eat(){
        System.out.println("Animal Eats");
    }
}

class Dog extends Animal{
    void bark(){
        System.out.println("Dog Barks");
    }
}
```

Usage:

```
Dog dog = new Dog();
dog.eat();
dog.bark();
```

Output:

```
Animal Eats
Dog Barks
```


### Multilevel Inheritence

Inheritence chain.

```
Animal
   |
 Mammal
   |
  Dog
```

Example:

```
class Animal{
    void eat(){
        System.out.println("Eating");
    }
}
class Mammal extends Animal{
    void walk(){
        System.out.println("Walking");
    }
}

class Dog extends Mammal{
    void bark(){
        System.out.println("Barking");
    }
}
```

Usage:

```
Dog dog = new Dog();

dog.eat();
dog.walk();
dog.bark();
```

Output:

```
Eating
Walking
Barking
```

### Hierarchical Inheritence

One parent, many children

```
         Animal
        /      \
      Dog      Cat
```

Example:

```
class Animal{
    void eat(){
        System.out.println("Eating");
    }
}
class Dog extends Animal{
    void bark(){
        System.out.println("Bark");
    }
}

class Cat extends Animal{
    void meow(){
        System.out.println("Meow");
    }
}
```

Usage:

```
Dog d = new Dog();
d.eat();
d.bark();

Cat c = new Cat();
c.eat();
c.meow();
```

### Multiple Inheritence

One child having multiple parents.

```
Dog
   \
    \
   Hybrid
    /
   /
Cat
```

Example:

```
class Hybrid extends Dog, Cat
```

**Problem**
Suppose:

```
class Dog{
    void sound(){
        System.out.println("Bark");
    }

}

class Cat{
    void sound(){
        System.out.println("Meow");
    }
}
```

Now:

```
Hybrid h = new Hybrid();
h.sound();
```

Question:

```
Should it Bark ?
or
Should it Meow ?
```

Java gets confused.
This confusion is called:

### Diamond Problem


```
        Animal
       /      \
    Dog      Cat
       \      /
       Hybrid
```

Both Dog and Cat have sound().

Which one should Hybrid Use ?

Java avoids this confusion by NOT allowing multiple inheritence with classes.

## How Java Support Multiple Inheritence ?

Using Interfaces.

```
interface Dog{
    void sound();
}

interface Cat{
    void sound();
}
```

```
class HybridAnimal implements Dog, Cat{
    public void sound(){
        System.out.println("Hybrid Sound");
    }
}
```

Now HybridAnimal decides what to do.
No Confusion.

### Hybrid Inheritence

Combination of multiple inheritence types.

Example:

```
          Animal
              |
             Dog
            /   \
      Mammal    Pet
```

Java achieves Hybrid Inheritence using:

- Classes
- Interfaces

Example:

```
class Animal{
    void eat(){
        System.out.println("Eating");
    }
}

interface Pet{
    void play();
}
interface Mammal{
    void walk();
}
```

```
class Dog extends Animal implements Pet, Mammal{
    public void play(){
        System.out.println("Playing");
    }
    public void walk(){
        System.out.println("Walking");
    }
}
```

Usage:

```
Dog dog = new Dog();

dog.eat();
dog.play();
dog.walk();
```

Output:

```
Eating
Playing
Walking
```

## Advantages of Inheritence

1. Code Reusability

Write once.  use many times.

2. Easy Maintenance

Suppose:

```
class Animal{
    void eat(){
        System.out.println("Animal Eats");
    }
}
```
100 child class use it.

3. Extensibility

You can add new functionality easily.

Example:

```
class Dog extends Animal{
    void bark(){
        System.out.println("Bark");
    }
}
```

Animal remains unchanged.

4. Supports Polymorphism

Example:

```
Animal a = new Dog();
a.sound();
```

Output:

```
Dog Barks
```

This is Runtime Polymorphism.



