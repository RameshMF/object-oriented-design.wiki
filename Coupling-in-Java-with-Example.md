## 1. Overview
In this article, we will learn the important object-oriented concept Coupling. Coupling refers to the degree to which one class knows about another class. If one class uses another class, that is _coupling_.

## 2. Intent/Definition
_Coupling_ refers to the degree to which one class knows about another class.
If one class uses another class, that is coupling.
Low dependencies between “artifacts” (classes, modules, components).There shouldn’t be too much of dependency between the modules, even if there is a dependency it should be via the interfaces and should be minimal.

### Key Points
* While creating a complex application in java, the logic of one class will call the logic of another class to provide the same service to the clients.
* If one class calling another class logic then it is called collaboration.
* When one class is collaborating with another class then there exists a tight-coupling between the two classes.
* If one class wants to call the logic of a second class then they first class need an object of second class it means the first class creates an object of the second class.
## 3. Two types of Coupling
1. Tight-coupling
1. Loose-coupling

### 3.1 Tight Coupling
If one class tightly coupled with other class then it is tight-coupling.

**Implementation**

This is an example of tight coupling. Here to start the journey, the Traveler class is creating Car object to interact with it using move() method.

In the above example the traveler object is tightly coupled with car object because in place car object if you want to use bike object then, we need to make changes in Traveller class. Hence tight coupling should be avoided.

Step 1: Create a _Car_ class.
```java
public class Car  {
 @Override
 public void move() {
  System.out.println("Car is moving");
 }
}
```
Step 2: Create Traveler class which hold the reference of Car class. Traveler class is tightly coupled with Car class.
```java
class Traveler {
 Car c = new Car();
 public void startJourney() {
  c.move();
 }
}
```
### 3.2 Loose Coupling
1. Low dependencies between “artifacts” (classes, modules, components).

1. There shouldn’t be too much of dependency between the modules, even if there is a dependency it should be via the interfaces and should be minimal.

1. Avoid tight-coupling for collaboration between two classes (if one class wants to call the logic of a second class, then the first class needs an object of second class it means the first class creates an object of the second class).

1. Strive for loosely coupled design between objects that interact.

1. Inversion Of Control (IoC) / Dependency Injection (DI) - With DI objects are given their dependencies at creation time by some third party (i.e. Java EE CDI, Spring DI…) that coordinates each object in the system. Objects aren’t expected to create or obtain their dependencies—dependencies are injected into the objects that need them. The key benefit of DI—loose coupling.

**Implementation**

This is an example of loose coupling. In this class, _Traveler_ class is not tightly coupled with _Car or Bike_ implementation. Instead by applying dependency injection mechanism, the loose coupling implementation is achieved to allow start journey with any class which has implemented Vehicle interface.

Step 1: _Vehicle_ interface to allow loose coupling implementation.
```
interface Vehicle {
 public void move();
}
```
Step 2: Car class implements the _Vehicle_ interface.
```java
class Car implements Vehicle {
 @Override
 public void move() {
  System.out.println("Car is moving");
 }
}
```
Step 3: _Bike_ class implements _Vehicle_ interface.
```java
class Bike implements Vehicle {
 @Override
 public void move() {
  System.out.println("Bike is moving");
 }
}
```
Step 4: Now create _Traveler_ class which holds the reference to _Vehicle_ interface.
```java
class Traveler {
 private Vehicle v;
 public Vehicle getV() {
  return v;
 }
 public void setV(Vehicle v) {
     this.v = v;
 }

 public void startJourney() {
  v.move();
 }
}
```
Step 5: Test class for loose coupling example - _Traveler_ is an example of loose coupling.
```java
public static void main(String[] args) {
 Traveler traveler = new Traveler();
 traveler.setV(new Car()); // Inject Car dependency
 traveler.startJourney(); // start journey by Car
 traveler.setV(new Bike()); // Inject Bike dependency
 traveler.startJourney(); // Start journey by Bike
}
```