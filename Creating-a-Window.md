# Warning
This tutorial was written for Alpha 0.15 of the Neon Game Library and is currently outdated.

# Tutorial
Welcome to the **Creating a Window** tutorial!\
First, create a new class. In this tutorial, we will name it "Game".\
Then, add a blank main method. Your class should now look something like this:
```java
public class Game {
  public static void main(String[] args) {

  }
}
```

To begin using the Neon Library, you must call its main class and initialize it.\
To do this, call the static method _NeonEngine.init(Game game, GameSettings settings)_.\
This method requires two parameters: an instance of a class that implements the Game interface and an instance of a GameSettings class.\
Now, make the class implement the Game interface and add its respective methods, _tick_, _render_, and _onExit_.
Your class should now look something like this:
```java
import java.awt.Graphics;

public class Game implements neon.critical.Game {
  public static void main(String[] args) {

  }

  @Override
  public void render(Graphics graphics) {

  }

  @Override
  public void tick() {

  }

  @Override
  public void onExit() {

  }
}
```

Now we have to create an instance of the GameSettings class.\
Let's look at its constructor. It requires the following parameters:
```java
String title,
WindowOption windowOption,
int width,
int height,
double tickRate,
double frameRate,
boolean doSleepThread,
int bufferCount,
boolean doCreateWindow,
```
For reference, WindowOption is an enum with the following values:
```java
NONE,
MAXIMIZE,
FULLSCREEN_AND_MAXIMIZE,
```
In this example, we will be using the following game settings:
```java
new GameSettings("Example Game", WindowOption.NONE, 1280, 720, 0, 60, true, 2, true))
```
You can change them to your liking or read about them in the documentation listed at the end of this tutorial.\
We will pass a new instance of the Game class and the GameSettings to the _init_ method.\
Our final class is now:
```java
import neon.critical.GameSettings;
import neon.critical.NeonEngine;

public class Game implements neon.critical.Game {
  public static void main(String[] args) {
    NeonEngine.init(new Game(), new GameSettings("Example Game", WindowOption.NONE, 1280, 720, 0, 60, true, 2, true));
  }

  @Override
  public void render(Graphics graphics) {

  }

  @Override
  public void tick() {

  }

  @Override
  public void onExit() {

  }
}
```
Upon running your code, you should see a blank window appear.\
<img src="https://raw.githubusercontent.com/flamesdev/neon-docs/master/imgs/wiki-1.png" width=60% >

# Relevant Documentation
[GameSettings](https://flamesdev.github.io/neon-docs/neon/critical/GameSettings.html)\
[GameOption](https://flamesdev.github.io/neon-docs/neon/critical/WindowOption.html)\
[Game](https://flamesdev.github.io/neon-docs/neon/critical/Game.html)\
[NeonEngine](https://flamesdev.github.io/neon-docs/neon/critical/NeonEngine.html)