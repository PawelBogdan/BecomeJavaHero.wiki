# Table of contents

1. [Object vs class](#object-vs-class)
2. [Relations between classes](#relations-between-classes)
    1. [Association](#association)
    2. [Aggregation](#aggregation)
    3. [Composition](#composition)
    4. [Inheritance](#inheritance)
    5. [Exercises](#exercises)
    6. [Sources](#sources)



# Object vs Class

Class is description of some abstraction of surrounding world. For example:
```Java
public class Car {
    private String color;
    private int mileage;
}
```

Object is concrete being satisfying this abstraction. For example:
```Java
Car mercedes = new Car("green", 100);
Car ferrari = new Car("red", 10);
```

[Up](#table-of-contents) [Back](https://github.com/PawelBogdan/BecomeJavaHero/wiki)

# Relations between classes

When we create application in Java, we describe actions between objects. Let us consider the simplest application ever:
```Java
public class Hello {
    public static void main(String [] args) {
        System.out.println("Hello!");
    }
}
```
In this program are two objects:
1. `System.out` is object of class `PrintStream`. Class `PrintStream` describes an abstraction of stream. Object `System.out` is concrete stream - standard output stream of our application.
2. `"Hello!"` is object of class `String`. Class `String` describes an abstraction of set of characters understood as words and sentences. Object `"Hello!"` is concrete literal.

Those two objects interacts. We say object `System.out` to get object `"Hello!"` and send it to standard output stream with the sign of new line in the end.

We can also describe more complex relations. For example:
* Every `Class` has `List` of `Students` and also every class is part of some `School`
* Every `Computer` has its own `Processor` which is useless without `Computer` and `Computer` cannot exist without `Processor`
* Every `Circle` is `Ellipse` but there are `Ellipse` which is not `Circle`

Those relations are catalogued and have special signs to mark them on UML diagrams.

## Association 

> (...) association defines a relationship between classes of objects that allows one object instance to cause another to perform an action on its behalf. [[Source]](https://en.wikipedia.org/wiki/Association_(object-oriented_programming))

Let us consider the following example. We have two classes:

```Java
public class Person {
	private String name;

	public Person(String name) {
		super();
		this.name = name;
	}
	
	public void travel(Car car, int distance) {
		car.go(distance);
	}
}

public class Car {
	private String color;
	private int mileage;
	
	public Car(String color, int mileage) {
		super();
		this.color = color;
		this.mileage = mileage;
	}
	
	public void go(int numberOfMiles) {
		mileage += numberOfMiles;
	}
}
```
Both classes can be found in package `pl.edu.bogdan.training.association.example1` in project `Training002` in my [repository](https://github.com/PawelBogdan/BecomeJavaHero.git).

As we can see, objects of class `Car` and class `Person` can exist separately. According to definition: `Car` allows `Person` to perform an action on its behave. In other words, object of `Person` gets reference to object `Car` to perform one specified action only.

We mark an association on UML diagram as a plain line between class boxes. We can name the relation (for example `Person` uses `Car`), we can also add multiplicity of relation (i.e. one `Person` can uses many `Cars` and one `Car` can be used by many `Persons`).

[Up](#table-of-contents) [Back](https://github.com/PawelBogdan/BecomeJavaHero/wiki)

## Aggregation

Aggregation is type of relation of objects when one object "consist of" other objects. Let us consider the following example. We have two classes:

```Java
public class Student {
	private String firstName;
	private String lastName;
	private int age;
	
	
	public Student(String firstName, String lastName, int age) {
		super();
		this.firstName = firstName;
		this.lastName = lastName;
		this.age = age;
	}	
}

public class Course {
	private String name;
	private Student[] students;
	private int amountOdStudents;
	
	public Course(String name, int size) {
		this.name = name;
		this.students = new Student[size];
		this.amountOdStudents = 0;
	}
	
	public void addStudent(Student s) {
		if (amountOdStudents + 1 < students.length) {
			students[amountOdStudents] = s;
			amountOdStudents++;
		}
	}
	
}
```
Both classes can be found in package `pl.edu.bogdan.training.aggregation.example1` in project `Training002` in my [repository](https://github.com/PawelBogdan/BecomeJavaHero.git).

As we can see, we each `Course` has some `Student`s. But objects of `Student` can exist without `Course`.

We mark an aggregation on UML diagram as a plain line between class boxes with a empty diamond near containing class box. We can name the relation (for example `Course` has `Students`), we can also add multiplicity of relation (i.e. one `Student` can attends many `Courses` but no more than 5 and one `Course` can have many `Students` but no more than 20).

[Up](#table-of-contents) [Back](https://github.com/PawelBogdan/BecomeJavaHero/wiki)

## Composition

Composition is stronger relation than aggregation. In composition relation one object "consists of" other objects, but inside objects cannot exist without outside object. Let's consider the following example:
```Java
public class Course {
	private String name;
	
	public Course(String name) {
		this.name = name;
	}
}

public class School {
	private String name;
	private Course[] courses;
	
	public School(String name) {
		this.name = name;
		this.courses = new Course[4];
		this.courses[0] = new Course("Literature");
		this.courses[0] = new Course("Math");
		this.courses[0] = new Course("Biology");
		this.courses[0] = new Course("History");
	}
}
``` 
Both classes can be found in package `pl.edu.bogdan.training.composition.example1` in project `Training002` in my [repository](https://github.com/PawelBogdan/BecomeJavaHero.git).

As we can see objects of `Course` will be destroyed when the object `School` is destroyed. This emphasises the difference between aggregation and composition.

We mark a composition on UML diagram as a plain line between class boxes with a filled diamond near containing class box. We can name the relation (for example `School` has `Courses`), we can also add multiplicity of relation (i.e. one `School` can can have many `Courses` but no more than 10 and one `Course` can be taught in only one `School`).

[Up](#table-of-contents) [Back](https://github.com/PawelBogdan/BecomeJavaHero/wiki)

## Inheritance

Is relation named 'is`. It means that we have base class and we extends this class with some properties and behaviour. Very common example is class `Car`. We can add property `priceForMile` and we obtain `Taxi`. Every `Taxi` object can be understood as `Car` object. Inheritance let us avoid copying code of class `Car` into class `Taxi`. You can see it in the following example:

```Java
public class Car {
	private String color;
	private int mileage;
	
	public Car(String color) {
		super();
		this.color = color;
		this.mileage = 0;
	}
	
	public void go(int numberOfMiles) {
		mileage += numberOfMiles;
	}
}

public class Taxi extends Car {
	
	private double priceForMile;
	
	public Taxi(double priceForMile) {
		super("yellow");
		this.priceForMile = priceForMile;
	}
	
	public double costOfCourse(int distance) {
		go(distance);
		return distance*priceForMile;
	}
}
```

## Exercises

1. Construct your examples of each relation
2. Construct one big application from classes presented in examples
3. You have the following inheritance hierarchy:
![Inheritance](https://github.com/PawelBogdan/BecomeJavaHero/blob/master/Wiki/Images/uml-inheritance-hierarchy.png)
in place of `Class2` put `Car` and fill the diagram. 
4. Which of these relation you use to implement [Facade pattern](https://en.wikipedia.org/wiki/Facade_pattern). Construct an example.

[Up](#table-of-contents) [Back](https://github.com/PawelBogdan/BecomeJavaHero/wiki)

## Sources

1. [Wikipedia - Association](https://en.wikipedia.org/wiki/Association_(object-oriented_programming))
2. [Ważniak - Asocjacja](http://wazniak.mimuw.edu.pl/index.php?title=Zpo-1-wyk-Slajd27)
3. [Wikipedia - Composition](https://en.wikipedia.org/wiki/Object_composition)
4. [Ważniak - Agregacja](http://wazniak.mimuw.edu.pl/index.php?title=Zpo-1-wyk-Slajd28)
5. [Ważniak - Kompozycja](http://wazniak.mimuw.edu.pl/index.php?title=Zpo-1-wyk-Slajd29)
6. [Ważniak - Dziedziczenie](http://wazniak.mimuw.edu.pl/index.php?title=Zpo-1-wyk-Slajd30)
7. [Wikipedia - Inheritance](https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming))
8. [Wikipedia - Agregacja](https://pl.wikipedia.org/wiki/Agregacja_(programowanie_obiektowe))
9. [Wikipedia - Asocjacja](https://pl.wikipedia.org/wiki/Asocjacja_(programowanie_obiektowe))
10. [Wikipedia - Dziedziczenie](https://pl.wikipedia.org/wiki/Dziedziczenie_(programowanie))

[Up](#table-of-contents) [Back](https://github.com/PawelBogdan/BecomeJavaHero/wiki)
