## 1. Intent/Definition
1. Polymorphism let us perform a single action in different ways.
1. Polymorphism allows you define one interface and have multiple implementations
1. We can create functions or reference variables which behaves differently in different programmatic context.
1. Polymorphism means many forms.

Let's understand the polymorphism with examples.

## 2. Implementation
### Example:Payment Processing Example
In this Payment Processing Example, applying runtime polymorphism and it can have many forms at runtime.
Refer below source code the single payment "p" instance can be used to pay by cash and credit card, payment p instance takes many forms here.

```java
public class Polymorphism {

    public static void main(String[] args) {
        // Here the runtime polymorphism fundamental is not applied, 
        // as it is of single CashPayment form
        CashPayment c = new CashPayment();
        c.pay();

        // Now the initialization is done using runtime polymorphism and 
        // it can have many forms at runtime
        // Single payment "p" instance can be used to pay by cash and credit card
        Payment p = new CashPayment();
        p.pay(); // Pay by cash

        p = new CreditPayment();
        p.pay(); // Pay by creditcard
    }

}

/**
 * This represents payment interface
 */
interface Payment {
    public void pay();
}

/**
 * Cash IS-A Payment type
 * 
 * @author tirthalp
 * 
 */
class CashPayment implements Payment {

    // method overriding
    @Override
    public void pay() {
        System.out.println("This is cash payment");
    }

}

/**
 * Creditcard IS-A Payment type
 */
class CreditPayment implements Payment {

    // method overriding
    @Override
    public void pay() {
        System.out.println("This is credit card payment");
    }

}
```
## 3. Types of Polymorphism in Java
 1. Compile time polymorphism or method overloading or static banding
 2. Runtime polymorphism or method overriding or dynamic binding

When type of the object is determined at compiled time(by the compiler), it is known as static binding.

When type of the object is determined at run-time, it is known as dynamic binding.

### 3.1 Compile time Polymorphism
If the class contains two or more methods having the same name and different arguments then it is _method overloading_.

The compiler will resolve the call to a correct method depending on the actual number and/or types of the passed parameters The advantage of method overloading is to increases the readability of the program.

**Method Overloading:** changing no. of arguments

In this example, we have created two methods, first, add() method performs addition of two numbers and second add method performs addition of three numbers.


In this example, we are creating static methods so that we don't need to create an instance for calling methods. 

```java
class Adder {
    static int add(int a, int b) {
        return a + b;
    }
    static int add(int a, int b, int c) {
        return a + b + c;
    }
}
class TestOverloading1 {
    public static void main(String[] args) {
        System.out.println(Adder.add(11, 11));
        System.out.println(Adder.add(11, 11, 11));
    }
}
``` 
**Method Overloading:** changing data type of arguments

In this example, we have created two methods that differs in data type. The first add method receives two integer arguments and second add method receives two double arguments.

```java
class Adder {
    static int add(int a, int b) {
        return a + b;
    }
    static double add(double a, double b) {
        return a + b;
    }
}
class TestOverloading2 {
    public static void main(String[] args) {
        System.out.println(Adder.add(11, 11));
        System.out.println(Adder.add(12.3, 12.6));
    }
}
```
Read more about method overloading here : 

https://www.javatpoint.com/method-overloading-in-java

### 3.2 Runtime Polymorphism
_Runtime polymorphism_ is a process in which a call to an overridden method is resolved at runtime rather than compile-time.

In this process, an overridden method is called through the reference variable of a superclass. The determination of the method to be called is based on the object being referred to by the reference variable.

Let's first understand the upcasting before Runtime Polymorphism.

*Upcasting* : When reference variable of Parent class refers to the object of Child class, it is known as upcasting. 

For example:
```
class A {}
class B extends A {}
class Demo {
    public static void main(String[] args) {
        A a = new B(); //upcasting  
    }
}
``` 
**Java Runtime Polymorphism Example:** Shape
```java
class Shape {
    void draw() {
        System.out.println("drawing...");
    }
}
class Rectangle extends Shape {
    void draw() {
        System.out.println("drawing rectangle...");
    }
}
class Circle extends Shape {
    void draw() {
        System.out.println("drawing circle...");
    }
}
class Triangle extends Shape {
    void draw() {
        System.out.println("drawing triangle...");
    }
}
class TestPolymorphism2 {
    public static void main(String args[]) {
        Shape s;
        s = new Rectangle();
        s.draw();
        s = new Circle();
        s.draw();
        s = new Triangle();
        s.draw();
    }
}
```
Output:
```
drawing rectangle...
drawing circle...
drawing triangle...
```
**Java Runtime Polymorphism with Data Member**
Method is overridden not the datamembers, so runtime polymorphism can't be achieved by data members.

In the example given below, both the classes have a datamember speedlimit, we are accessing the datamember by the reference variable of Parent class which refers to the subclass object. Since we are accessing the datamember which is not overridden, hence it will access the datamember of Parent class always.

Runtime polymorphism can't be achieved by data members
```java
class Bike {
    int speedlimit = 90;
}
class Honda extends Bike {
    int speedlimit = 150;

    public static void main(String args[]) {
        Bike obj = new Honda();
        System.out.println(obj.speedlimit); //90  
    }
}
``` 
Output:
```
90
```

Let's try below scenario : Here the BabyDog is not overriding the eat() method, so eat() method of Dog class is invoked.
```java
class Animal {
    void eat() {
        System.out.println("animal is eating...");
    }
}
class Dog extends Animal {
    void eat() {
        System.out.println("dog is eating...");
    }
}
class BabyDog1 extends Dog {
    public static void main(String args[]) {
        Animal a = new BabyDog1();
        a.eat();
    }
}
```
Output:
```
dog is eating...
```
Read more about method overloading here : 

https://www.javatpoint.com/runtime-polymorphism-in-java
