### 1. Overview

In this post,we will learn the important object-oriented concept _Encapsulation_.

_Encapsulation_ refers to combining data and associated functions as a single unit.

We will learn Encapsulation in detail with examples.

### 2. Intent/Definition
_Encapsulation_ refers to combining data and associated functions as a single unit.

In OOP, data and functions operating on that data are combined together to form a single unit, which is referred to as a class.

### Real world example 
1. Capsule, it is wrapped with different medicines.
1. A java class is the example of encapsulation. Java bean is the fully encapsulated class because all the data members are private here.
## 3. Implementation
The process of binding or wrapping the data and the codes that operate on the data into a single entity. This keeps the data safe from outside interface and misuse. One way to think about encapsulation is as a protective wrapper that prevents code and data from being arbitrarily accessed by other code defined outside the wrapper. 

For example - if a field is declared private, it cannot be accessed by anyone outside the class, thereby hiding the fields within the class.

Example 
Let's understand the Encapsulation with an example here.

The _id_ and _name_ parameters should not be accessed directly outside _Person_ class - achieved by private declaration.
The _id_ value can be assigned in _Person_ class only and other class should not be able to change - not included _setId()_ method.

Step 1: Create a _Person_ class.

```java
public class Person {

    private double id;
    private String name;

    public Person() {
        // Only Person class can access and assign
        id = Math.random();
        sayHello();
    }

    // This method is protected for giving access within Person class only
    private void sayHello() {
        System.out.println("Hello - " + getId());
    }

    public double getId() {
        return id;
    }

    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
}
```
Step 2: Let's test the **Encapsulation** via main() method.

```java
public class EncapsulationDemostration {
    public static void main(String[] args) {

        Person p1 = new Person();
        p1.setName("Tirthal");
        /*
         * Note: As id and name are encapsulated in Person class, those cannot be accessed 
         * directly here. Also there is no way to assign id in this
         * class. Try to uncomment below code and you would find compile time error.
         */
        // p1.id = "123";
        // p1.name = "this will give compile time error";
        // p1.sayHello(); // You can't access this method, as it is private to Person

        System.out.println("Person 1 - " + p1.getId() + " : " + p1.getName());
    }
}
```
## 4. Difference between Abstraction and Encapsulation
_Abstraction_ and _Encapsulation_ in Java are two important Object-oriented programming concept and they are completely different to each other.

* **Encapsulation** is a process of binding or wrapping the data and the codes that operate on the data into a single entity. This keeps the data safe from outside interface and misuse.
* **Abstraction** is the concept of hiding irrelevant details. In other words, make the complex system simple by hiding the unnecessary detail from the user.
* **Abstraction** is implemented in Java using interface and abstract class while **Encapsulation** is implemented using private, package-private and protected access modifiers.
* **Abstraction** solves the problem in the design level. Whereas **Encapsulation** solves the problem in the implementation level.

```
Encapsulation : Information hiding.

Abstraction : Implementation hiding.
```

