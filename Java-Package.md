## What Is a Package?

A package is a namespace that organizes a set of related classes and interfaces. Conceptually you can think of packages as being similar to different folders on your computer. You might keep HTML pages in one folder, images in another, and scripts or applications in yet another. Because software written in the Java programming language can be composed of hundreds or thousands of individual classes, it makes sense to keep things organized by placing related classes and interfaces into packages.

## Advantage of Java Package
1) Java package is used to categorize the classes and interfaces so that they can be easily maintained.

2) Java package provides access protection.

3) Java package removes naming collision.

## Defining a Package
To create a package is quite easy: simply include a _package_ command as the first statement in a Java source file. Any classes declared within that file will belong to the specified package.

The package statement defines a name space in which classes are stored. If you omit the package statement, the class names are put into the default package, which has no name.

(This is why you haven’t had to worry about packages before now.) While the default package is fine for short, sample programs, it is inadequate for real applications. Most of the time, you will define a package for your code.

This is the general form of the package statement:
```java
package pkg;
```
Here, _pkg_ is the name of the package. 

For example, the following statement creates a package called _mypackage_:
```java
package mypackage;
```
Java uses file system directories to store packages. For example, the .class files for any classes you declare to be part of _mypackage _must be stored in a directory called _mypackage_.

Remember that case is significant, and the directory name must match the package name exactly.

You can create a hierarchy of packages. To do so, simply separate each package name from the one above it by use of a period. The general form of a multileveled package statement is shown here:
```java
package pkg1[.pkg2[.pkg3]];
```
A package hierarchy must be reflected in the file system of your Java development system. For example, a package declared as 
```java
package java.awt.image;
```

needs to be stored in java\awt\image in a Windows environment. Be sure to choose your package names carefully. You cannot rename a package without renaming the directory in which the classes are stored.
### Real world Examples
Few examples from JDK libraries:
```java
package java.applet
package java.awt.color
package java.awt.datatransfer
package java.beans
package java.beans.beancontext
package java.io
package java.lang
package java.lang.annotation
package java.lang.reflect
package java.math
package java.net
package java.nio.channels
package java.sql
package java.text
package java.text.spi
package java.time
package java.time.chrono
package java.util
package java.util.concurrent
package java.util.logging
package java.util.regex
package java.util.stream
package java.util.zip
```
## Finding Packages and CLASSPATH

How does the Java run-time system know where to look for packages that you create? The answer has three parts. 
* First, by default, the Java run-time system uses the current working directory as its starting point. Thus, if your package is in a subdirectory of the current directory, it will be found. 
* Second, you can specify a directory path or paths by setting the CLASSPATH environmental variable.
* Third, you can use the -classpath option with java and javac to specify the path to your classes.
## A Simple Package Example
Keeping the preceding discussion in mind, you can try this simple package:
```java
// A simple package MyPack;

class Balance {
	String name;
	double bal;

	Balance(String n, double b) {
		name = n;
		bal = b;

	}

	void show() {
		if (bal < 0)
			System.out.print("--> ");
		System.out.println(name + ": $" + bal);
	}
}

class AccountBalance {
	public static void main(String args[]) {
		Balance current[] = new Balance[3];
		current[0] = new Balance("K. J. Fielding", 123.23);
		current[1] = new Balance("Will Tell", 157.02);
		current[2] = new Balance("Tom Jackson", -12.33);
		for (int i = 0; i < 3; i++)
			current[i].show();
	}
}
```

Call this file _AccountBalance.java_ and put it in a directory called _MyPack_. If you don't use IDE then compile the file using javac command make sure that the resulting _.class_ file is also in the _MyPack_ directory. Then, try executing the _AccountBalance class_, using the following command line:
```
java MyPack.AccountBalance
```
Remember, you will need to be in the directory above _MyPack_ when you execute this command. (Alternatively, you can use one of the other two options described in the preceding section to specify the path MyPack.)

As explained, AccountBalance is now part of the package MyPack. This means that it cannot be executed by itself. That is, you cannot use this command line: 
```java
java AccountBalance
```
_AccountBalance_ must be qualified with its package name.

## Summary
* A java package is a group of similar types of classes, interfaces and sub-packages.
* Java package is used to categorize the classes and interfaces, provides access protection and removes naming collision.
* The package keyword is used to create a package. Package inside the package is called the subpackage.
* If you import a package (package. ), subpackages will not be imported.*
* To import subpackage, use import package.classname.
* Use fully qualified name to access only the declared class of a package.
* Sequence of the program must be package then import then class.
* The standard of defining package is domain.company.package. eg - com.oracle.database
* There can be only one public class in a java source file and it must be saved by the public class name.