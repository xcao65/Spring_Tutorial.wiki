###### Polymorphism Example

Basic Class
```java
public Interface Shape {
       public void draw();
}

public Triangle implements Shape {
       @Override
       public void draw() {}
}

public Circle implements Shape {
       @Override
       public void draw() {}
}
```
     
`Application` Class
```java
	public drwaShapeMethod(Shape shape) {
		shape.draw()
	}
```

`SomewhereElse` Class
```java
	Shape shape = new Triangle();
	myDrawMethod(shape);
```

For now, we have `Triangle` object in `Application` class, we instantiate by hard-coded in `SomewhereElse` class.
Instead, we want to have `Shape` in `Application` class to call draw method.
And We want someone to help us create `Triangle` object.

So we create a new class:

`Drawing` class
```java
protected class Drawing {

	  private Shape shape;

	  public setShape(Shape shape) {
	  	 this.shape = shape;
		 }

	  public drawShape() {
	  	 this.shape.draw();
          }
}
```

In `Drawing` class, there is no instantiation, instead, we hope someone will do instantiation for us.
And in this class, we have an instance of the parent, Shape class, which can be anything.

So, we will have a different class `Different`
```java
Triangle myTriangle = new Triangle();
drawing.setShape(myTriangle);
drawing.drawShape();
```

The main idea of this change is **Separating the whole dependency out of the whole `Drawing` class**.
The `Drawing` class doesn't own the dependency of shapes, so it is supposed to draw different shapes without
being modified.
The dependency is injected by `Different` class. The dependency is not hard-coded in `Drawing` class.

Spring will do the work `Different` class does here.





