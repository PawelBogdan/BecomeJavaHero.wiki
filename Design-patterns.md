# Table of contents

1. [Singleton](#singleton)
2. [Factory](#factory)
3. [Builder](#builder)
4. [Sources](#sources)


# Singleton

We have already talked about this pattern. We use it, when we need to have only one instance of some class in the whole application. Let's consider how to make the Singleton thread-safe. See class `pl.edu.bogdan.training.patterns.Singleton` and makie it thread-safe.

# Factory

Usually, we create objects using constructor. But we can use static methods to which returns an instance of this class. We can generalize this concept and we can create class to produce instance of some interface. See: `pl.edu.bogdan.training.patterns.factory` package for exercise. 

# Builder

We can use this pattern to convenient creation of objects which have many parameters. See a simple example below:
```Java
public class Circle {
	private double x;
	private double y;
	private double radius;
	
	private Circle(Builder builder) {
		x = builder.x;
		y = builder.y;
		radius = builder.radius;
	}
	
	public static class Builder {
		private double x;
		private double y;
		private double radius;
		
		public Builder() {
			
		}
		
		public Builder x(double x) {
			this.x = x;
			return this;
		}
		
		public Builder y(double y) {
			this.y = y;
			return this;
		}
		
		public Builder radius(double radius) {
			this.radius = radius;
			return this;
		}
		
		public Circle build() {
			return new Circle(this);
		}
	}
}
```
How do you use this pattern? Consider class `pl.edu.bogdan.training.patterns.builder.exercise.NutritionFacts` and make a builder for it.

# Exercises

1. [Hakerrank - Factory](#https://www.hackerrank.com/challenges/java-factory)
2. [Hakerrank - Singleton](#https://www.hackerrank.com/challenges/java-singleton)
3. [Hakerrank - Visitor](#https://www.hackerrank.com/challenges/java-vistor-pattern)

# Sources

1. Joshua Bloch _Java. Efektywne programowanie_, wydanie II
2. Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides: Inżynieria oprogramowania: Wzorce projektowe (Wyd. II). Warszawa: WNT, 2008.