# Note
This tutorial was last confirmed to be valid for version [**Alpha 0.3.4**](https://github.com/flamesdev/neon/releases/tag/0.3.4a).\
The code written for this tutorial may no longer be valid.

# Tutorial
Welcome to the **Creating a Window** tutorial!\
First, create a new class. In this tutorial, we will be naming it "Program".\
Then, add a blank main method. Your class should now look something like this:
```java
public class Program {
	public static void main(String[] args) {

	}
}
```

To begin using the Neon Library, you must call its main class and initialize it.\
To do this call the static method _NeonEngine.init(IGame game, GameSettings settings)_.\
This method requires two parameters: an instance of a class that implements the IGame interface and an instance of a GameSettings class.\
So, we must create a new class. In this tutorial, we will be naming it "Game".\
Now, make the class implement the IGame interface and add its respective methods, _tick_ and _render_.
Your class should now look something like this:
```java
import java.awt.Graphics;

import flamesdev.neon.critical.IGame;

public class Game implements IGame {
	@Override
	public void render(Graphics graphics) {

	}

	@Override
	public void tick() {
	
	}
}
```

Now we have to create an instance of the GameSettings class.\
Let's look at its constructor. It requires the following parameters:
```java
String title,
boolean fullscreen,
boolean undecorated,
boolean maximize,
int width,
int height,
double tickRate,
int buffers,
boolean createWindow
```
In this example, we will be using the following game settings:
```java
new GameSettings("Example Game", false, false, true, 1280, 720, 60, 2, true))
```
You can change them to your liking or read about them in the documentation listed at the end of this tutorial.\
We will pass a new instance of the "Game" class and the GameSettings to the _init_ method.\
Our final Program class is now:
```java
import flamesdev.neon.critical.GameSettings;
import flamesdev.neon.critical.NeonEngine;

public class Program {
	public static void main(String[] args) {
		NeonEngine.init(new Game(), new GameSettings("Example Game", false, false, true, 1280, 720, 60, 2, true));
	}
}
```
Upon running your code, you should see a blank window appear.\
<img src="https://raw.githubusercontent.com/flamesdev/neon-docs/master/imgs/wiki-1.png" width=60% >

# Referenced Documentation
[NeonEngine](https://flamesdev.github.io/neon-docs/flamesdev/neon/critical/NeonEngine.html)\
[IGame](https://flamesdev.github.io/neon-docs/flamesdev/neon/critical/IGame.html)\
[GameSettings](https://flamesdev.github.io/neon-docs/flamesdev/neon/critical/GameSettings.html)