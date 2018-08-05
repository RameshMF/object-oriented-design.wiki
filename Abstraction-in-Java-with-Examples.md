## 1. Overview

In this article, we will learn the important object-oriented concept - _Abstraction_.

_Abstraction_ means hiding lower-level details and exposing only the essential and relevant details to the users. In this post, we will learn Abstraction concept in detail with examples.

## 2. Intent/Definition
Abstraction means hiding lower-level details and exposing only the essential and relevant details to the users.

### Real world example
1. A  car abstracts the internal details and exposes to the driver only those details that are relevant to the interaction of the driver with the car.
1. For example phone call, we don't know the internal processing. In Java, we use abstract class and interface to achieve abstraction.
1. We never buy a "device", but always buy something more specific: iPhone, GSII, Nokia 3310 etc Here, iPhone, GSII, and N3310 are concrete things, the device is abstract.

## 3. Implementation
In Java, abstraction is achieved by _Interfaces_ and _Abstract_ classes. We can achieve 100% abstraction using _Interfaces_.

_Abstraction_ hiding internal details and showing functionality is known as _abstraction_.

Let's understand Abstraction with few examples.

### Example 1: Employee, Contractor, and FullTimeEmployee Example
In this example, we create abstract _Employee_ class and which contains abstract _calculateSalary()_ method. Let the subclasses extend _Employee_ class and implement _calculateSalary()_ method.

Let's create _Contractor_ and _FullTimeEmployee_ classes as we know that the salary structure for contractor and full-time employees are different so let these classes to override and implement _calculateSalary()_ method.

Class Diagram


Let's write source code by looking into above class diagram.

Step 1: Let's first create the superclass _Employee_. Note the usage of abstract keyword in the class definition. This marks the class to be abstract, which means it can not be instantiated directly. We define a method called _calculateSalary()_ as an abstract method. This way you leave the implementation of this method to the inheritors of the _Employee_ class.

```java
public abstract class Employee {

    private String name;
    private int paymentPerHour;

    public Employee(String name, int paymentPerHour) {
        this.name = name;
        this.paymentPerHour = paymentPerHour;
    }

    public abstract int calculateSalary();
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    public int getPaymentPerHour() {
        return paymentPerHour;
    }
    public void setPaymentPerHour(int paymentPerHour) {
        this.paymentPerHour = paymentPerHour;
    }
}
```
Step 2: The _Contractor_ class inherits all properties from its parent _Employee_ but have to provide its own implementation to _calculateSalary()_ method. In this case, we multiply the value of payment per hour with given working hours.
```java
public class Contractor extends Employee {

    private int workingHours;
    public Contractor(String name, int paymentPerHour, int workingHours) {
        super(name, paymentPerHour);
        this.workingHours = workingHours;
    }
    @Override
    public int calculateSalary() {
        return getPaymentPerHour() * workingHours;
    }
}
```
Step 3: The _FullTimeEmployee_ also has its own implementation of _calculateSalary()_ method. In this case, we just multiply by a constant 8 hours.

```java
public class FullTimeEmployee extends Employee {
    public FullTimeEmployee(String name, int paymentPerHour) {
        super(name, paymentPerHour);
    }
    @Override
    public int calculateSalary() {
        return getPaymentPerHour() * 8;
    }
}
```
Step 4: Let's create a test class to test _Abstraction_.

```java
public class Abstraction {

    public static void main(String[] args) {

        Employee contractor = new Contractor("contractor", 10, 10);
        Employee fullTimeEmployee = new FullTimeEmployee("full time employee", 8);
        System.out.println(contractor.calculateSalary());
        System.out.println(fullTimeEmployee.calculateSalary());
    }
}
```
### Example 2: Drawing Shapes Example
Consider the second example _Shapes_ base type is “shape” and each shape has a color, size and so on. From this, specific types of shapes are derived(inherited)-circle, square, triangle and so on.

The area for these shapes are different so make the _area()_ method abstract and let the subclasses to override and implement.
```java
abstract class Shape {
    String color;

    // these are abstract methods
    abstract double area();

    public abstract String toString();

    // abstract class can have constructor
    public Shape(String color) {
        System.out.println("Shape constructor called");
        this.color = color;
    }

    // this is a concrete method
    public String getColor() {
        return color;
    }
}

class Circle extends Shape {
    double radius;

    public Circle(String color, double radius) {

        // calling Shape constructor
        super(color);
        System.out.println("Circle constructor called");
        this.radius = radius;
    }

    @Override
    double area() {
        return Math.PI * Math.pow(radius, 2);
    }

    @Override
    public String toString() {
        return "Circle color is " + super.color + "and area is : " + area();
    }

}

class Rectangle extends Shape {

    double length;
    double width;

    public Rectangle(String color, double length, double width) {
        // calling Shape constructor
        super(color);
        System.out.println("Rectangle constructor called");
        this.length = length;
        this.width = width;
    }

    @Override
    double area() {
        return length * width;
    }

    @Override
    public String toString() {
        return "Rectangle color is " + super.color + "and area is : " + area();
    }

}

public class AbstractionTest {
    public static void main(String[] args) {
        Shape s1 = new Circle("Red", 2.2);
        Shape s2 = new Rectangle("Yellow", 2, 4);

        System.out.println(s1.toString());
        System.out.println(s2.toString());
    }
}
```
### Key Points about Abstract classes and Abstract methods
* An abstract class is a class that is declared with abstract keyword.
* An abstract method is a method that is declared without an implementation.
* An abstract class may or may not have all abstract methods. Some of them can be concrete methods
* A method defined abstract must always be redefined in the subclass, thus making overriding compulsory OR either make subclass itself abstract.
* Any class that contains one or more abstract methods must also be declared with abstract keyword.
* There can be no object of an abstract class. That is, an abstract class can not be directly instantiated with the new operator.
* An abstract class can have parameterized constructors and default constructor is always present in an abstract class.
