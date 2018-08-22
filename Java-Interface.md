As we know, In the Java programming language, an interface is a reference type, similar to a class, that can contain only constants, method signatures, default methods(since JDK 8), static methods(since JDK 8), private methods(since JDK 9) and nested types. Method bodies exist only for default methods, static methods and private methods. Interfaces cannot be instantiated—they can only be implemented by classes or extended by other interfaces.

Using the keyword interface, you can fully abstract a class’ interface from its implementation.


To compile and run examples from this article, you need to install JDK 8 or later.

## Defining an Interface

An interface is defined much like a class. This is a simplified general form of an interface:
```java
access interface name {
return-type method-name1(parameter-list);
return-type method-name2(parameter-list);
type final-varname1 = value;
type final-varname2 = value;
//...
return-type method-nameN(parameter-list);
type final-varnameN = value;
}
```

As the general form shows, variables can be declared inside of interface declarations. They are implicitly _final_ and _static_, meaning they cannot be changed by the implementing class. They must also be initialized. All methods and variables are implicitly public.

Here is an example of an interface definition. It declares a simple interface that contains one method called _callback( )_ that takes a single integer parameter.
```java
interface Callback {
     void callback(int param);
}
```
## Implementing Interfaces

Once an _interface_ has been defined, one or more classes can implement that _interface_. To implement an interface, include the _implements_ clause in a class definition, and then create the methods required by the interface. 

The general form of a class that includes the implements clause looks like this:
```java
class classname [extends superclass] [implements interface [,interface...]] {
// class-body
}
```
If a class _implements_ more than one interface, the interfaces are separated with a comma.

### Implementing interface Example - Ticket Booking Example

Let's understand step by step how to implement an interface with simple Ticket Booking Example.

Step 1: Create _TravelBooking_ interface.
```java
interface TravelBooking {
 public void bookTicket();
}
```
Step 2: Let's create _TrainBooking_ class to book train tickets.
```java
class TrainBooking implements TravelBooking {
 @Override
 public void bookTicket() {
  System.out.println("Train ticket booked");
 }
}
```
Note that in above code, TrainBooking class implements TravelBooking interface.

Step 3: Let's create AirBooking class to book air tickets.

```java
class AirBooking implements TravelBooking {
 @Override
 public void bookTicket() {
  System.out.println("Flight ticket booked");
 }
}
```
Step 4: _TicketBokkingByAgent_ provides an implementation of _TravelBooking_.
```java
class TicketBookingByAgent implements TravelBooking {
 TravelBooking t;

 public TicketBookingByAgent(TravelBooking t) {
  this.t = t;
 }

 @Override
 public void bookTicket() {
  t.bookTicket();
 }
}
```
Step 5: Let's test this example with main() method. Note that in Demonstration class, we are using interface as reference type.
```java
public class Demonstration {

 public static void main(String[] args) {
  // Here TicketBookingByAgent class is internally 
                // delegating train ticket booking responsibility to other class
  TravelBooking agent = new TicketBookingByAgent(new TrainBooking());
  agent.bookTicket();

  agent = new TicketBookingByAgent(new AirBooking());
  agent.bookTicket();
 }
}
```
## Accessing Implementations Through Interface References
You can declare variables as object references that use an interface rather than a class type. Any instance of any class that implements the declared interface can be referred to by such a variable. When you call a method through one of these references, the correct version will be called based on the actual instance of the interface being referred to. This is one of the key features of interfaces. The method to be executed is looked up dynamically at run time, allowing classes to be created later than the code which calls methods on them.

From, above Ticket Booking Example, we have used TravelBooking interface as a reference type.
```java
public class Demonstration {

 public static void main(String[] args) {
  // Here TicketBookingByAgent class is internally 
                // delegating train ticket booking responsibility to other class
  TravelBooking agent = new TicketBookingByAgent(new TrainBooking());
  agent.bookTicket();

  agent = new TicketBookingByAgent(new AirBooking());
  agent.bookTicket();
 }
}
```
Few more examples are, in collection framework we basically used List,Set and Map interfaces as reference type, it helps to decoupling.
```java
List<String> topCompanies = new ArrayList<>();
topCompanies.add("Google");

Set<String> topCompanies = new HashSet<>();
topCompanies.add("Google");

Map<String, Integer> numberMapping = new HashMap<>();

        // Adding key-value pairs to a HashMap
        numberMapping.put("One", 1);
        numberMapping.put("Two", 2);
        numberMapping.put("Three", 3);
```

## Nested Interfaces
An interface can be declared a member of a class or another interface. Such an interface is called a _member interface_ or a _nested interface_. A nested interface can be declared as public,private, or protected. This differs from a top-level interface, which must either be declared as public or use the default access level, as previously described. When a nested interface is used outside of its enclosing scope, it must be qualified by the name of the class or interface of which it is a member. Thus, outside of the class or interface in which a nested interface is declared, its name must be fully qualified.

Here is an example that demonstrates a nested interface:
```java
// A nested interface example.
// This class contains a member interface.
class A {
	// this is a nested interface
	public interface NestedIF {
		boolean isNotNegative(int x);
	}
}

// B implements the nested interface.
class B implements A.NestedIF {
	public boolean isNotNegative(int x) {
		return x < 0 ? false : true;
	}
}

class NestedIFDemo {
	public static void main(String args[]) {
		// use a nested interface reference
		A.NestedIF nif = new B();
		if (nif.isNotNegative(10))
			System.out.println("10 is not negative");
		if (nif.isNotNegative(-12))
			System.out.println("this won't be displayed");
	}
}
```        
Notice that _A_ defines a member interface called NestedIF and that it is declared public.Next, B implements the nested interface by specifying 
```java
implements A.NestedIF
```
Notice that the name is fully qualified by the enclosing class’ name. Inside the _main( )_ method, an _A.NestedIF_ reference called _nif_ is created, and it is assigned a reference to a B object. Because _B_ implements _A.NestedIF_, this is legal.

## Interfaces Can Be Extended
One interface can inherit another by use of the keyword _extends_. The syntax is the same as for inheriting classes. When a class implements an interface that inherits another interface, it must provide implementations for all methods required by the interface inheritance.

Example:
```java
package com.javaguides.exceptions.examples;

// One interface can extend another.
interface A {
	void meth1();

	void meth2();
}

// B now includes meth1() and meth2() -- it adds meth3().
interface B extends A {
	void meth3();
}

// This class must implement all of A and B
class MyClass implements B {
	public void meth1() {
		System.out.println("Implement meth1().");
	}

	public void meth2() {
		System.out.println("Implement meth2().");
	}

	public void meth3() {
		System.out.println("Implement meth3().");
	}
}

public class IFExtend {
	public static void main(String arg[]) {
		MyClass ob = new MyClass();
		ob.meth1();
		ob.meth2();
		ob.meth3();
	}
}
```
Output:
```
Implement meth1().
Implement meth2().
Implement meth3().
```

chain.
## Key Points about Interface
* The interface is a mechanism to achieve abstraction. It represents the IS-A relationship.
* By using interface, we can support multiple inheritance.
* It can be also used to achieve loose coupling (coupling is degree of direct knowledge that one element has of another).
* The Java compiler adds public & abstract before the interface method. Adds public, static & final before data members.
* A class extends another class, an interface extends another interface but a class implements an interface.
* Multiple inheritance is not supported by class because of ambiguity. But, supported by interface because there is no ambiguity as implementation is provided by the implementation class.
* An interface with no member is called marker/tagged interface. For example: Serializable, Cloneable, Remote etc.
* Marker interface are used to provide essential information to JVM, so that JVM may perform some useful operation.
* An interface can have another interface i.e. known as nested interface.

### Rules for creating an interface
The following is a list of rules for creating an interface, many of which you should recognize as adaptions of the rules for defining abstract classes.

1. Interfaces cannot be instantiated directly.
2. An interface is not required to have any methods.
3. An interface may not be marked as final.
4. All top-level interfaces are assumed to have public or default access, and they must include the abstract modifier in their definition. Therefore, marking an interface as private, protected, or final will trigger a compiler error, since this is incompatible with these assumptions.

5. All non default methods in an interface are assumed to have the modifiers abstract and public in their definition. 
Therefore, marking a method as protected, or final will trigger compiler errors as these are incompatible with the abstract and public keywords. Note that from JDK 8, interface can have default, static and private methods in it.

### There are two inheritance rules you should keep in mind when extending an interface
1. An interface that extends another interface, as well as an abstract class that implements an interface, inherits all of the abstract methods as its own abstract methods.

2. The first concrete class that implements an interface, or extends an abstract class that implements an interface, must provide an implementation for all of the inherited abstract methods.

## Interface Simple Example

An interface is a group of related methods with empty bodies. A bicycle's behavior, if specified as an interface, might appear as follows:
```java
interface Bicycle {

    //  wheel revolutions per minute
    void changeCadence(int newValue);

    void changeGear(int newValue);

    void speedUp(int increment);

    void applyBrakes(int decrement);
}
```
To implement this interface, the name of your class would change (to a particular brand of bicycle, for example, such as ACMEBicycle), and you'd use the implements keyword in the class declaration:
```java
class ACMEBicycle implements Bicycle {

    int cadence = 0;
    int speed = 0;
    int gear = 1;

   // The compiler will now require that methods
   // changeCadence, changeGear, speedUp, and applyBrakes
   // all be implemented. Compilation will fail if those
   // methods are missing from this class.

    void changeCadence(int newValue) {
         cadence = newValue;
    }

    void changeGear(int newValue) {
         gear = newValue;
    }

    void speedUp(int increment) {
         speed = speed + increment;   
    }

    void applyBrakes(int decrement) {
         speed = speed - decrement;
    }

    void printStates() {
         System.out.println("cadence:" +
             cadence + " speed:" + 
             speed + " gear:" + gear);
    }
}
```
Let's understand the how to create and use default and static methods in interface with examples.
## Default Method in Interface
### Why Default Methods in Interfaces Are Needed
* Default methods enable you to add new functionality to the interfaces of your libraries and ensure binary compatibility with code written for older versions of those interfaces.
* In a typical design based on abstractions, where an interface has one or multiple implementations, if one or more methods are added to the interface, all the implementations will be forced to implement them too. Otherwise, the design will just break down so default interface methods are an efficient way to deal with this issue. They allow us to add new methods to an interface that are automatically available in the implementations. Thus, there’s no need to modify the implementing classes. In this way, backward compatibility is neatly preserved without having to refactor the implementers.
* The default method is used to define a method with default implementation. You can override default method also to provide the more specific implementation for the method.
### The default interface method rules
The following are the default interface method rules you need to be familiar with:

1. A default method may only be declared within an interface and not within a class or abstract class.

2. A default method must be marked with the default keyword. If a method is marked as default, it must provide a method body.

3. A default method is not assumed to be static, final, or abstract, as it may be used or overridden by a class that implements the interface.

4. Like all methods in an interface, a default method is assumed to be public and will not compile if marked as private or protected. 
### Examples of default methods
To better understand the functionality of default interface methods, let’s create a simple example.
Step 1: Creare Vehicle interface and just one implementation. Let's first discuss just one implementation of default methods of Vehicle interface.
```java
public interface Vehicle {
 String getBrand();

 String speedUp();

 String slowDown();

 default String turnAlarmOn() {
  return "Turning the vehice alarm on.";
 }

 default String turnAlarmOff() {
  return "Turning the vehicle alarm off.";
 }

 static int getHorsePower(int rpm, int torque) {
  return (rpm * torque) / 5252;
 }
}
```
Step 2: let’s write the implementing class for Vehicle interface.
```java
public class Car implements Vehicle {

    private final String brand;

    public Car(String brand) {
        this.brand = brand;
    }

    @Override
    public String getBrand() {
        return brand;
    }

    @Override
    public String speedUp() {
        return "The car is speeding up.";
    }

    @Override
    public String slowDown() {
        return "The car is slowing down.";
    }
}
```
Step 3: Let's test the above implementation with _main()_ method.
Please notice how the default methods _turnAlarmOn()_ and _turnAlarmOff()_ from our Vehicleinterface are automatically available in the Car class.
```java
public class TestJava8Interface {
 public static void main(String[] args) {

  Vehicle car = new Car("BMW");
  System.out.println(car.getBrand());
  System.out.println(car.speedUp());
  System.out.println(car.slowDown());
  System.out.println(car.turnAlarmOn());
  System.out.println(car.turnAlarmOff());
  System.out.println(Vehicle.getHorsePower(2500, 480));
  
 }
}
```
Output :
```
BMW The car is speeding up.
The car is slowing down.
Turning the vehice alarm on.
Turning the vehicle alarm off.
228
```
Now, we write two implementations for Vehicle interface and test the default methods behavior. Let's create Motorbike class which implements Vehicle interface.
```java
public class Motorbike implements Vehicle {

    private final String brand;

    public Motorbike(String brand) {
        this.brand = brand;
    }

    @Override
    public String getBrand() {
        return brand;
    }

    @Override
    public String speedUp() {
        return "The motorbike is speeding up.";
    }

    @Override
    public String slowDown() {
        return "The motorbike is slowing down.";
    }
}
```
Let's test the two implementations for Vehicle interface with main() method.
The most typical use of default methods in interfaces is to incrementally provide additional functionality to a given type without breaking down the implementing classes.
```java
public class TestJava8Interface {
 public static void main(String[] args) {

  Vehicle car = new Car("BMW");
  System.out.println(car.getBrand());
  System.out.println(car.speedUp());
  System.out.println(car.slowDown());
  System.out.println(car.turnAlarmOn());
  System.out.println(car.turnAlarmOff());
  System.out.println(Vehicle.getHorsePower(2500, 480));
  
  Vehicle bike = new Motorbike("ACTIVA 4G");
  System.out.println(bike.getBrand());
  System.out.println(bike.speedUp());
  System.out.println(bike.slowDown());
  System.out.println(bike.turnAlarmOn());
  System.out.println(bike.turnAlarmOff());
  System.out.println(Vehicle.getHorsePower(2500, 480));
  
 }
}
```
### Multiple Interface Inheritance Rules
We know that Java allows classes to implement multiple interfaces, it’s important to know what happens when a class implements several interfaces that define the same default methods.
To better understand this scenario, let’s define a new Alarm interface.
```java
public interface Alarm {
 default String turnAlarmOn() {
  return "Turning the alarm on.";
 }

 default String turnAlarmOff() {
  return "Turning the alarm off.";
 }
}
```
Now, let Car class implement two interfaces Vehicle and Alaram. The source code for same is
```java
public class MultiAlarmCar implements Vehicle, Alarm {

    private final String brand;

    public MultiAlarmCar(String brand) {
        this.brand = brand;
    }

    @Override
    public String getBrand() {
        return brand;
    }

    @Override
    public String speedUp() {
        return "The motorbike is speeding up.";
    }

    @Override
    public String slowDown() {
        return "The mootorbike is slowing down.";
    }

}
```
In this case, the compiler reports an error like Duplicate default methods named turnAlarmOffwith the parameters () inherited from the types Alarm and Vehicle
To solve this ambiguity, we must explicitly provide an implementation for the methods:
```java
@Override
public String turnAlarmOn() {
    // custom implementation
}
     
@Override
public String turnAlarmOff() {
    // custom implementation
}
```
We can also have our class use the default methods of one of the interfaces.
Let’s see an example that uses the default methods from the Vehicle interface:
```java
@Override
public String turnAlarmOn() {
    return Vehicle.super.turnAlarmOn();
}
 
@Override
public String turnAlarmOff() {
    return Vehicle.super.turnAlarmOff();
}
```
Similarly, we can have the class use the default methods defined within the Alarm interface:
```java
@Override
public String turnAlarmOn() {
    return Alarm.super.turnAlarmOn();
}
 
@Override
public String turnAlarmOff() {
    return Alarm.super.turnAlarmOff();
}
```
Furthermore, it’s even possible to make the Car class use both sets of default methods:
```java
@Override
public String turnAlarmOn() {
    return Vehicle.super.turnAlarmOn() + " " + Alarm.super.turnAlarmOn();
}
     
@Override
public String turnAlarmOff() {
    return Vehicle.super.turnAlarmOff() + " " + Alarm.super.turnAlarmOff();
}
```
## Static Method in Interface
Generally, static methods are used to define utility methods.
The idea behind static interface methods is to provide a simple mechanism that allows us to increase the degree of cohesion of a design by putting together related methods in one single place without having to create an object.
Furthermore, static methods in interfaces make possible to group related utility methods, without having to create artificial utility classes that are simply placeholders for static methods.
### The static interface method rules
Here are the static interface method rules you need to be familiar with:

1. Like all methods in an interface, a static method is assumed to be public and will not compile if marked as private or protected.

2. To reference the static method, a reference to the name of the interface must be used.
### Example of a static method in Interface
```java
public interface Vehicle {
 String getBrand();

 String speedUp();

 String slowDown();

 default String turnAlarmOn() {
  return "Turning the vehice alarm on.";
 }

 default String turnAlarmOff() {
  return "Turning the vehicle alarm off.";
 }

 static int getHorsePower(int rpm, int torque) {
  return (rpm * torque) / 5252;
 }
}
```
There is getHorsePower(int, int) static method in Vehicle interface.
Let's see how the client uses this method :
```java
public class TestJava8Interface {
 public static void main(String[] args) {

  Vehicle car = new Car("BMW");
  System.out.println(car.getBrand());
  System.out.println(car.speedUp());
  System.out.println(car.slowDown());
  System.out.println(car.turnAlarmOn());
  System.out.println(car.turnAlarmOff());
  System.out.println(Vehicle.getHorsePower(2500, 480));
 }
}
```
## Summary
* We can’t create an instance(interface can’t be instantiated) of an interface but we can make reference to it that refers to the Object of its implementing class.
* A class can implement more than one interface.
* An interface can extends another interface or interfaces (more than one interface) .
* A class that implements interface must implements all the methods in interface.
* All the methods are public and abstract. And all the fields are public, static, and final.
* It is used to achieve multiple inheritance.
* It is used to achieve loose coupling.
* From Java 8 onwards Interface can contain static and default methods. In Java 9 Interface contains private methods.

