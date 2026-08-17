```
Constructor are special methods in object oriented programing used to initialize object of a class.
```
They play a pivotal role in ensuring that an object is in a valid state right after it is "created". Unlike regular methods, constructors have the same name as the class and do not have a return type.

## Key Features of Constructors:

1. Automatic Invocation: Constructors are called automatically when an object of the class is instantiated.

2. No Return Type: Unlike methods, constructors do not have a return type, not even void.

3. Overloading Support: You can have multiple constructors with different parameters in the same class, enabling flexibility in object initialization.

## Type of Constructors:

Constructors can be broadly categorized into the following types:

### Default Constructor (No-Argument Constructor):

#### When No Constructor is Defined (Implicit Default Constructor):

If you do not explicitly create any constructor for a class, Java automatically provides a default constructor.

This constructor initializes instance variables to their default values based on the data type.

```
class Movie{
    private String title;
    private int duration;

    public void displayDetails(){
        System.out.println("Title: "+ title+ ", Duration: "+ duration+ " mins");

    }
}

public class Main{
    public static void main(String[] args){
        Movie movie = new Movie(); // Implicit default constructor is called
        movie.displayDetails(); // Display  default values
    }
}

```

Output: 

Title: null, Duration: 0 mins

### Explicitly Defining a Default Constructor with Custom Values:

```
You can define your own default constructor to set custom default values for the class fields instead of relying on Java's implicit default values.
```

Example:

```
class Movie{
    private String title;
    private int duration;

    public Movie(){
        this.title = "Untitled";
        this.duration = 90;
    }

    public void displayDetails() {
        System.out.println("Title: " + title + ", Duration: " + duration + " mins");
  }
}

public class Main{
    public static void main(String[] args){
        Movie movie = new Movie();
        movie.displayDetails();
    }
}
```

### Parameterized Constructor:

```
A parameterized constructor takes arguments to initialize the object with specific values.
```

Example:

```
class Movie{
    private String title;
    private int duration;

    public Movie(String title,  int duration){
        this.title = title;
        this.duration = duration;
    }
    public void displayDetails() {
    System.out.println("Title: " + title + ", Duration: " + duration + " mins");
  }
}

public class Main{
    public static void main(String[] args){
        Movie movie = new Movie("Inception", 148);
        movie.displayDetails();
    }
}
```

### Copy Constructor:
```
A Copy constructor initializes an object using another object of the same class.
```
Example:

```
class Movie{
    private String title;
    private int duration;

    // Parameterized constructor
    public Movie(String title, int duration){
        this.title = title;
        this.duration = duration;
    }

    // Copy constructor
    public Movie(Movie other){
        this.title = other.title;
        this.duration = other.duration;
    }

    public void displayDetails() {
    System.out.println("Title: " + title + ", Duration: " + duration + " mins");
  }
}

public class Main{
    public static void main(String[] args){
        Movie original = new Movie("Inception", 148);
        Movie copy = new Movie(original);
        copy.displayDetails();
    }
}

```

### Private Constructor:
```
A private constructor is used to restrict object creation from outside the class. It is commonly used in Singleton Design Pattern
```

Example:

```
class Singleton{
    private static Singleton instance;

    // Private constructor
    private Singleton() {}
    public static Singleton getInstance(){
        if(instance == null){
            instance = new Singleton();
        }
        return instance;
    }
}

public class Main{
    public static void main(String[] args){
        Singleton s1 = Singleton.getInstance();
        Singleton s2 = Singleton.getInstance();

        System.out.println(s1 == s2);
        // Output: true, as both reference point to the same instance
    }
}

```

### Key points to remember:

* A class can have multiple constructors through overloading, but they must differ in parameter lists.

* Constructor can call other constructor in the same class using this().

* Constructor can call parent class constructor using super() in java.

* Always use constructors to ensure object are in a consistent and valid state.

* Utilize copy constructors carefully to avoid shallow copying when deep copying is required.

* Leverage private constructors for Singleton Patterns or utility classes.
