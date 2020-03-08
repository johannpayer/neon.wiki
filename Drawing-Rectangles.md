# Note
This tutorial was last confirmed to be valid for version [**Alpha 0.2**](https://github.com/flamesdev/neon/releases/tag/v0.2-alpha).

# Prerequisite
Before beginning this tutorial, you must complete the [**Creating a Window**](https://github.com/flamesdev/neon/wiki/Creating-a-Window) tutorial.

# Tutorial
Let's begin. Navigate to your Game class and open it.\
It should contain a method called "render" with a Graphics parameter.\
This object has a large range of functions, but the rendering system contains some specialized and useful methods.\
In this tutorial, we will be using the _drawRectangle_ method in the RenderSystem class.\
The method requires a Graphics and Rectangle parameter.\
The _render_ method in our class already provides us with a Graphics object, so we can simply pass it on as a parameter.\
However, we still need to give the _drawRectangle_ method an instance of the Rectangle class.\
To do this, we must use the Rectangle class's constructor. It requires the following parameters:
```java
RectangularHitbox hitbox,
Color color,
boolean fill
```
In this tutorial, we will be rendering a full blue rectangle in the center of the screen.\
In this engine, screen positions range from zero to one.\
For example, the point at the bottom left corner of the screen is (0, 0) and the one at the top right is (1, 1).\
So, to make a Vector2D object that represents a point at the center of the screen, we must do:
```java
new Vector2D(0.5, 0.5)
```
Next, we have to decide the size of the rectangle.\
Let's make it 40% of the screen width and height.\
To achieve this, we will use 0.4 for the width and height parameters.\
To make a rectangle with these settings, we must call its constructor with our desired parameters:
```java
new Rectangle(new RectangularHitbox(new Vector2D(0.5, 0.5), 0.4, 0.4), Color.BLUE, true)
```
Now, we have to call the _drawRectangle_ method in the RenderSystem class:
```java
RenderSystem.drawRectangle(graphics, new Rectangle(new RectangularHitbox(new Vector2D(0.5, 0.5), 0.4, 0.4), Color.BLUE, true));
```
We must also import the RenderSystem class, so add the following code snippet to the start of your class file:
```java
import flamesdev.neon.rendering.RenderSystem;
```
We're all done! If you run your code, you should see a large blue rectangle in the center of the screen.\
<img src="https://raw.githubusercontent.com/flamesdev/neon-docs/master/imgs/wiki-2.png" width=60% >

# Relevant Documentation
[Hitbox](https://flamesdev.github.io/neon-docs/flamesdev/neon/physics/Hitbox.html)\
[Rectangle](https://flamesdev.github.io/neon-docs/flamesdev/neon/rendering/Rectangle.html)\
[RectangularHitbox](https://flamesdev.github.io/neon-docs/flamesdev/neon/physics/RectangularHitbox.html)\
[RenderSystem](https://flamesdev.github.io/neon-docs/flamesdev/neon/rendering/RenderSystem.html)\
[Vector2D](https://flamesdev.github.io/neon-docs/flamesdev/neon/physics/Vector2D.html)