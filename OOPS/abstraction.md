*Abstraction means showing only important things and hiding unnecessary details*

### Real Life Example: Car

When You drive a car:

You use:

- Steering
- Brake
- Accelerator

But you don't know:

- How engine works
- How fuel burns
- How gearbox changes gears

You only know:

```
Press Accelerator → Car moves
Press Brake → Car stops
```
You know WHAT the car does, now HOW it does it

This is Abstraction.

### Abstraction in Java

Suppose we have animals.

Every animal:
- Makes sound.
- Sleeps

but sound is different

Instead of writing everything seperately, we create a common structure.

## Without Abstraction

```
class Dog{
    void makeSound(){
        System.out.println("Bark");
    }

    void sleep(){
        System.out.println("Sleeping");
    }
}

class Cat{
    void makeSound(){
        System.out.println("Meow");
    }

    void sleep(){
        System.out.println("Sleeping");
    }
}
```

Problems:

- Duplicate code
- Hard to maintain
- No common Structure

## With Abstraction

```
abstract class Animal{
    abstract void makeSound();

    void sleep(){
        System.out.println("Sleeping");
    }
}
```


```
class Dog extends Animal{
    void makeSound(){
        System.out.println("Bark");
    }

}

class Cat extends Animal{
    void makeSound(){
        System.out.println(){
            System.out.println("Meow");
        }
    }
}
```

Usage:

```
Animal dog = new Dog();
dog.makeSound();
dog.sleep();
```

Output: 

```
Bark
Sleeping
```

### Why Do we need Abstraction ?

Imagine a Zoo application.

Without abstraction:

```
Dog dog = new Dog();
Cat cat = new Cat();
Bird bird = new Bird();
```

Need seperate handling.

With abstraction:

```
Animal animal;
```

Now all animals can be treated as:
Animal

This makes code cleaner.

Ways to achieve Abstraction

There are 2 ways:

- Abstract Class
- Interface

### Abstract class

Think of it as partially completed blueprint

Example:

Blueprint of Animal:

```
abstract class Animal{
    abstract void makeSound();

    void sleep(){
        System.out.println("Sleeping");
    }
}
```

Here:

```
abstract void makeSound();
```

means:

*Every Animal must define its own sound.*

But:

```
void sleep()
```
is already implemented.

Child Classes

```
class Dog extends Animal {

    void makeSound() {
        System.out.println("Bark");
    }
}
class Cat extends Animal {

    void makeSound() {
        System.out.println("Meow");
    }
}
```
Output
```
Animal dog = new Dog();
dog.makeSound();
```
Output:
```
Bark
```

#### Easy Rule

Abstract class =

```
Some methods completed
Some methods incompleted
```

### Can We create Object of Abstract class ?
No

Wrong:

```
Animal a = new Animal();
```
Because Animal is incomplete.

Correct:

```
Animal a = new Dog();
```

### Interface

Think of Interface as a contract or rule book.

Example.

```
Every Animal Must:

1. Make Sound.
2. Sleep
```

Interface 

```
interface Animal{
    void makeSound();

    void sleep();
}
```

Notice:

No Implementation

Only Rules.

#### Dog Implements interface

```
class Dog implements Animal {

    public void makeSound() {
        System.out.println("Bark");
    }

    public void sleep() {
        System.out.println("Sleeping");
    }
}
```

Dog must implement all methods.

