
# What is OOPS ?

Object-Oriented Programing (OOP) is a programing paradigm that organizes code into object, which represent real-world entities. It allows developers to model complex system by breaking them down into smaller, manageable pieces.

Imagine a car manufacturing company. To produce cars, the company uses a design blueprint. The blueprint defines the structure and functionality of a car (e.g. the number of wheels, type of engine, color , etc).
However, the blueprint itself is not a car- it is only a guide. The actual cars manufactured from this blueprint are like object, and the blueprint itself is a class.

## What is Class ?

A class is a blueprint for creating objects. It defines the properties (attributes) and behaviours (methods) that the object will have. Think of it as a template that outlines the structure and capabilities of an object but does not represent any actual instance.

### Key Characteristics of a class:

1. Attributes (state): These are variables defined within the class that describe the characteristics of the objects.
2. Methods (Behaviour): These are functions defined in the class that describe what the object can do.
3. Constructor: A special method used to initialize the attributes of the class when an object is created.

```
public class Car{
    // Attributes:
    String manufacturer;
    String model;
    int year;

    // Constructor
    public Car(String manufacturer, String model, int year){
        this.manufacturer = manufacturer;
        this.model = model;
        this.year = year;
    }

    // Methods:
    public void startEngine(){
        System.out.println("The "+ year + " "+ manufacturer + " "+ model + "'s engine has started");
    }
}

```

## What is an Object ?

An object is an instance of a class. It represents a specific realization of the class blueprint, with its own unique set of data.

In the car analogy, each manufactured car is an object, and it holds specific values for its attributes (e.g., make: "Toyota", model: "Corolla", year: 2021)

## Key Characteristics of an Objects:

1. State: Represented by the object's attributes.
2. Behaviour: Defined by the methods the object can execute.
3. Identity: A unique reference to the object in memory.

```
public class Main{
    public static void main(String[] args){
        Car car1 = new Car("Toyota", "Corolla", 2021);
        Car car2 = new Car("Honda", "Civic", 2022);

        car1.startEngine();
        car2.startEngine();
    }
}

```

## Real World Analogy

A car manufacturing blueprint is a perfect analogy for understanding class and objects:
1. Blueprint (Class): It specifies the design and functionality of the car but does not represent the actual car.
2. Cars (Object): Each car produced from the blueprint is unique, with specific values for attributes like color, manufacturer, and model number, but all cars share the same general structure and behaviour defined by the blueprint.

## Why Use Class and Objects ?

1. Reusability: Write a class once and create multiple object with different data.
2. Modularity: Classes help organize code into logical sections, making it easier to debug and maintain.
3. Abstraction: Focus on the essential details of an entity without worrying about the internal workings.
4. Scalability: Adding new features is staightforward without affecting existing code.


# Class RelationShips: A Deep Dive

## The Family Tree of Class: Inheritance

Inheritance represents an "is-a" relationship where a subclass inherits properties and behaviours from its parent class.

Think of it like a family tree- Just as a Dog is an animal, a subclass extends the functionlity of its superclass.

```
//Parent Class
class Animal{
    void eat(){
        System.out.println("Animal is eating");
    }
}

// Subclass inheriting from Animal

class Dog extends Animal {
    void bark(){
        System.out.println("Dog barks");
    }
}

public class InheritenceDemo{
    public static void main(String[] args){
        Dog dog = new Dog();
        dog.eat(); //Inherited Behaviour
        dog.bark(); // Specific Behaviour
    }
}

```

### Explanation:

* Animal is the parent class with a basic eat() method.
* Dog extends Animal and adds its own bark() method.
* The Dog class inherits behaviour from Animal while adding its unique actions.

###  Side by Side: Association

Association is a general relationship where one class knows about or uses another. It's like a friendship- two entities are aware of each other, but they exist independently.

```
class Car{
    String model;
    Car(String model){
        this.model = model;
    }

    void drive(){
        System.out.println("Driving a "+ model);
    }
}

class Person{
    String name;
    Car car;
    Person(String name, Car car){
        this.name = name;
        this.car = car;
    }

    void goForDrive(){
        System.out.println(name + " is going for a drive.");
        car.drive();
    }
}

public class AssociationDemo{
    public static void main(String[] args){
        Car car = new Car("Tesla Model 3");
        Person person = new Person("Alice", car);
        person.goForDrive();
    }
}



```

### Explanation:

* Person has a reference to Car, representing an association.
* Both Person and Car exist independently. The Car doesn't rely solely on the Person for its existence.

## Aggregation: Grouping with a Twist

Aggregation is a specialized form of association that represents a "has-a" relationship where the parts can exist independently of the whole -  but they are grouped together by a container. Think of a Team and its players: a team has players, yet the players can exist even  if the team is disbanded.

```
class Player{
    String name;
    Player(String name){
        this.name = name;
    }
}

class Team {
    String teamName;

    List<Player> players = new ArrayList<>();
    Team(String teamName){
        this.teamName = teamName;
    }

    void addPlayer(Player player){
        players.add(player);
    }

    void showTeam(){
        System.out.println("Team "+ teamName+ " has players:");
        for(Player p: players){
            System.out.println(" - "+ p.name);
        }
    }
}

public class AggregationDemo{
    public static void main(String[] args){
        Team team = Team("Warriors");
        team.addPlayer(new Player("Stephen"));
        team.addPlayer(new Player("Klay"));
        team.showTeam();
    }
}

```

### Explaination
* Team aggregates player objects.
* Player exist independently of the team - they can join or leave different teams.
* This indicates that while the Team holds and manage Player instances, the players are not solely dependent on the team for their existence.

## Key Difference Between Assosication and Aggregation:

* Association is a general relationship (friendship) with no ownership implied; objects simply interact or use each other.

* Aggregation represents a "has-a" relationship where one object (the whole) contains or references other objects (the parts), but the parts can exist independently of the whole.

# Bond for life: Composition

Composition is a stronger form of aggregation with full ownership - if the whole is destroyed, the parts cannot exist independently. Think of a House and its Rooms: without the house, the rooms cease to exist.

```
class Room{
    String name;
    Room(String name){
        this.name = name;
    }
}

class House{
    private Room livingRoom;
    private Room kitchen;
    House(){
        livingRoom = new Room("Living Room");
        kitchen = new Room("Kitchen");
    }

    void showHouse(){
        System.out.println("House contain: "+ livingRoom.name + " and "+ kitchen.name);
    }
}

public class CompositionDemo{
    public static void main(String[] args){
        House house = new House();
        house.showHouse();
    }
}

```

### Explaination

* House creates and controls the lifecycle of Room objects.
* The Room objects do not exist outside the context of the House.
* The composition relationships indicate that a House is composed of Room objects, meaning the rooms are created and owned by the House and do not exist independently.


# Just a Little Dependency: Dependency

Dependency represents a temporary relationship where one class uses another class, typically via method parameters or local variables. It's like  borrowing a tool for a short while.

```
class Printer{
    void print(String message){
        System.out.println("Printing:"+ message);
    }
}

class Document{
    String content;
    Document(String content){
        this.content = content;
    }

    // Dependency: Document uses printer to print its content

    void printDocument(Printer printer){
        printer.print(content);
    }
}

class DependencyDemo{
    public static void main(String[] args){
        Document doc = new Document("Hello");
        Printer printer = new Printer();
        doc.printDocument(printer);
    }
}

```
## Key Differences between Association and Dependency:

Association:
Objects are passed (Often via constructor or setters) and stored as persistent fields. This creates a long-term relationship where the object is available throughout the lifetime of the class.

Dependency:
Objects are passed as method parameters and used only within that method's scope. This creates a short term, temporary relationship where the object is used just for the duration of the method call, and isn't stored for later use. For example, a Document receives a Printer to print its content and doesn't keep a reference to the Printer afterward.

# Walking the interface Tightrope: Realization (Interface Implementation)

Realization represents a relationship where a class implements an interface. It's like signing a contract to provide specific behaviours.

```
interface Payment{
    void pay();
}

class CreditCardPayment implements Payment{
    @Override
    public void pay(){
        public void pay(){
            System.out.println("Paid using Credit Card.");
        }
    }
}

class CashPayment implements Payment{
    @Override
    public void pay(){
        System.out.println("Paid using cash");
    }
}

public class RealizationDemo{
    public static void main(String[] args){
        Payment payment1 = new CreditCardPayment();
        Payment payment2 = new CashPayment();
        payment1.pay();
        payment2.pay();
    }
}

```

### Explaination

* Payment is an interface that declares the pay() method.
* CreditCardPayment and CashPayment implement this interface, providing their own versions of pay().







