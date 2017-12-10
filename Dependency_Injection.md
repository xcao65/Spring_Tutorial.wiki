######Polymorphism Example

`Application` Class
```java
	public drwaShapeMethod(Shape shape) {
		shape.draw()
	}
```

`Somewhereelse` Class
```java
	Shape shape = new Triangle();
	myDrawMethod(shape);
```

For now, we have `Triangle` object in `Application` class, we instantiate by hard-coded in `Somewhereelse` class.
Instead, we want to have `Shape` in `Application` class to instruct draw method.
And We want someone to help us create `Triangle` object.




