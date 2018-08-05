## 1. Overview

In this article, we will learn the important object-oriented concept _Association_.

It represents a relationship between two or more objects where all objects have their own life cycle and there is no owner. The name of an association specifies the nature of the relationship between objects. 

## 2. Intent/Definition
It represents a relationship between two or more objects where all objects have their own lifecycle and there is no owner. The name of an association specifies the nature of the relationship between objects. 

_Association_ is a relation between two separate classes which establishes through their Objects. _Association_ can be one-to-one, one-to-many, many-to-one, many-to-many.

In Object-Oriented programming, an Object communicates to other Object to use functionality and services provided by that object. 

There are two forms of association

1. Composition
1. Aggregation

Let’s take an example of the relationship between _Teacher_ and _Student_. Multiple students can associate with a single teacher and a single student can associate with multiple teachers. But there is no ownership between the objects and both have their own lifecycle. Both can be created and deleted independently.

## 3. Implementation
```java
public class Teacher {
   private String name;
   private List<Student> students;
   // getter and setter methods 
}
public class Student {
   private String name;
   private List<Teacher> teachers;
   // getter and setter methods 
}
```