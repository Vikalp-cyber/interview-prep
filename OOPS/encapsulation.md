# Encapsulation in Simple Words

Encapsulation means hiding data and allowing access to it only through controlled methods.

Think of it like an ATM machine.

When you use an ATM:

- You can check balance.
- You can withdraw money.
- You can deposit money.

But you cannot directly change your bank balance:

```
balance = 1000000;
```
Not Allowed.

The bank only allows you to change balance through:

```
deposit()
withdraw()
```

This is Encapsulation.

## Real Life Example

Imagine a car.

You drive it using:

```
Steering
Brake
Accelerator
```

But you don't directly touch:

```
Engine
Fuel Injection System
Gearbox Internals
```

The internal details are hidden.
You only use the public controls.
This is Encapsulation.

## How Encapsulation Works in Java

We use:

1. Private Variables

```
private double balance;
```

Private means:
*Nobody outside the class can access it directly.*

2. Public Methods

```
public double getBalance()
```

```
public void deposit(double amount)
```

```
public void withdraw(double amount)
```

These methods control access to data.

## Without Encapsulation

```
class BankAccount{
    public double balance;
}
```

Usage:

```
BankAccount account = new BankAccount();
account.balance = -100000;
```

Very dangerous.

## With Encapsulation

```
class BankAccount{
    private double balance;
    public void deposit(double amount){
        if(amount > 0){
            balance += amount;
        }
    }

    public double getBalance(){
        return balance;
    }
}
```

Usage:

```
BankAccount account = new BankAccount();
account.deposit(200);
```

Now Balance can only be changes through rules.
Much Safer.

## Why Do We Use Encapsulation ?

* Data Security

Suppose a bank account has:

```
private double balance;
```

Nobody can do :

```
account.balance = 100000
```

Only the bank's methods can modify it.

This keeps data safe.

* Data Validation

Without Validation:

```
account.balance = -5000;
```

Invalid Balance.

With Encapsulation:

```
public void deposit(double amount){
    if(amount > 0){
        balance += amount;
    }
}
```

Negetive deposit are blocked.

* Easy Maintenance

Suppose today:

```
withdraw(500);
```
simply deducts money.

Tomorrow bank adds a fee:

```
withdraw(500)
fee = 10;
```
We change only:

```
withdraw();
```
method.

Other code remains unchanged.

Example:

```
class BankAccount{
    private double balance = 1000;

    public double getBalance(){
        return balance;
    }

    public void deposit(double amount){
        if(amount > 0){
            balance += amount;
        }
    }
}
```

Main Method:

```
BankAccount account = new BankAccount();

account.deposit(500);

System.out.println(account.getBalance());
```

Output:

```
1500
```

## Getters and Setters

**Getter**
Used to read data.

```
public double getBalance(){
    return balance;
}
```

Example:

```
account.getBalance();
```

**Setter**

Used to update data.

```
public void setBalance(double balance){
    this.balance = balance;
}
```
Example:

```
account.setBalance(5000);
```

### Easy Rule 

```
Private Variable
      +
Getter
      +
Setter
      =
Encapsulation
```

## Advantages of Encapsulation

1. Better Security

Data is protected.

2. Better Control

Only valid data enters the system.

3. Easy Maintenance

Change logic in one place.

4. Easy to Understand

Public methods clearly tell what operations are allowed.

## Disadvantages

1. More Code

Need getters and setters.

2. Slightly Hard for Beginners

Concepts like:

```
private
public
getter
```