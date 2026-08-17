# What is SOLID

Think of SOLID as 5 rules for writing good code.
If you follow these rules:
- Your code becomes easier to understand.
- Bugs become easier to fix.
- Adding new features becomes easier.
- Team members can work on the project without breaking each other's code.

**1. Single Responsibility Principle (SRP)**

#### Definition

*A class should have only ONE job (one responsibility).*

A class should have only one reason to change.

### Bad Java Example

```
class Employee{
    void calculateSalary(){}
    void printSalarySlip() {}
    void saveEmployee() {}
}
```
This class has 3 jobs

- Calculate salary
- Print salary slip
- Save employee

If salary calculation changes, this class changes.
If printing changes, this class changes.
If database changes, this class changes.

Too many reasons to modify one class.

### Good Java Example

```
class SalaryCalculator{
    void calculateSalary(){}

}

class SalaryPrinter{
    void printSalarySlip(){}
}

class EmployeeRepository{
    void saveEmployee(){}
}
```

Now Every class has only one responsibility.

Easy Interview Line

*One class = One responsibility = One reason to change.*

**2. Open/Closed Principle (OCP)**

#### Definition
*Software should be Open for Extension but closed for modification.*

Meaning:

You should be able to add new features without changing existing code.

#### Real-life Example

Think about a smartphone.

You don't modify Android whenever you install WhatsApp.

You simply install a new app.

Android is closed for modification

but 
Open for extension.

#### Bad Java Example

```
class Payment{
    void pay(String type){
        if(type.equals("UPI")){
            // UPI Payment
        }

        else if(type.equals("Card")){
            // Card Payment
        }
    }
}
```

Tomorrow company adds

- Net Banking

You modify this class.

Next month
- wallet
modify again
Again and Again
Bad design.

#### Good Java Example

```
abstract class Payment{
    abstract void pay();
}

class UPI extends Payment{
    void pay(){
        System.out.println("UPI Payment");
    }
}

class Card extends Payment{
    void pay(){
        System.out.println("Card Payment");
    }
}
```

Later add

```
class Wallet extends Payment{
    void pay(){
        System.out.println("Wallet Payment");
    }
}
```

No old code changes.

Just create a new class.

*Don't modify old code. Extend it by creating new classes.*

**Liskov Substitution Principle (LSP)**

#### Definition

*A child class should be able to replace its parent class without causing problems.*

#### Bad Java Example

```
class Bird{
    void fly(){}
}

class Penguin extends Bird{
    void fly(){
        throw new UnsupportedOperationException();
    }
}
```

Someone writes:

```
Bird bird = new Penguin();
bird.fly();
```

Application crashes.
LSP is violated.

**Better Design**

```
abstract class Bird{}

abstract class FlyingBird extends Bird{
    abstract void fly();
}
class Sparrow extends FlyingBird{
    void fly(){}
}

class Penguin extends Bird{
    void swim(){}
}
```

Now no problem.

*Child class should behave like the parent without breaking the program.*

**4. Interface Segregation Principle (ISP)**

#### Definition

*Don't force a class to implement methods it doesn't need*

Instead of one huge interface
Create multiple small interfaces.

#### Bad Java Example

```
interface Machine{
    void print();
    void scan();
    void fax();
}
```
Basic printer

```
class BasicPrinter implements Machine{}
```
Printer can print.
But
Cannot Scan.
Cannot  fax.

Still forced to write

```
scan(){
    throw new UnsupportedOperationException();
}
```

Bad Design.

#### Good Java Example

```
interface Printer{
    void print();
}

interface Scanner{
    void scan();
}
interface Fax{
    void fax();
}
```

Now 

```
class BasicPrinter implements Printer{
    public void print(){}
}
```

Only implements what it needs.

All in one printer

```
class SmartPrinter implements Printer, Scanner, Fax{}
```

Implements everything.

Perfect.

**5. Dependency Inversion Principle (DIP)**

#### Definition

*High-level classes should depend on interfaces, not concrete classes.*

Meaning
Depend on abstraction not implementation

#### Bad Java Example

```
class EmailService{
    void sendEmail(){}
}

class OrderService{
    EmailService email = new EmailService();
}
```
Tomorrow company wants
- SMS
- Whatsapp
- Push Notification

#### Good Java Example

```
interface Notification{
    void send();
}
```

Implementations

```
class EmailNotification implements Notification{
    public void send(){}
}

class SMSNotification implements Notification{
    public void send(){}
}
```

Order Service

```
class OrderService{
    Notification notification;
    OrderService(Notification notification){
        this.notification = notification;
    }
}
```

Now
``` 
OrderService order = new OrderService(new EmailNotification());
```

or 
```
OrderService order = new OrderService(new SMSNotification());
```
Same code.

#### Why is this usefull ?

Suppose tomorrow
Company Says

```
Stop sending emails.
Send Whatsapp instead.
```

Without DIP

Modify OrderService.
With DIP 
Just create

```
WhatsAppNotification
```

Done.

#### Easy Interview Line

*Depend on interface, not concrete classes.*

# Simple Way to Remember SOLID

1. S

Easy Meaning: Single Responsibility
One Line Memory: One class -> One job

2. O

Easy Meaning: Open/Closed
One Line Memory: Add new features without changing old code.

3. L
Easy Meaning: Liskov Substitution
One Line Memory: Child should safely replace parent

4. I
Easy meaning: Interface Segregation
One Line memory: Don't force unnecessary methods.

5. D
Easy meaning: Dependency Inversion
One Line memory: Depend on interfaces, not implementation.