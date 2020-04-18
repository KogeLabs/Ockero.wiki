Before diving into the APIs provided by Koge, let's create a very simple "game" to introduce the first concepts of creating game using Koge.

In this page we'll look at:
1. Creating the game window
2. Drawing Sprites
3. Drawing Text
4. Handel User input

## Project Setup
Refer to the page [Getting Started](https://github.com/MoncefYabi/Koge/wiki/Getting-Started).
## Creating the game window
First we need to setup our scene. We need to create a Kotlin file in the folder **app**, ex.: app.kt. This file will hold the main() function for our game.

``` Kotlin
fun main() {
  // Your code here
}
``` 
Moving to the interesting part. We'll start with the central entry point to the Koge word namely the Class **Game**. The code should look like this:

``` Kotlin
import org.koge.engine.Game

class MyGame(width: Int, height: Int, title: String) : Game(width, height, title) {

    override fun init() {

    }
    override fun run(fps: Int) {
    }

    override fun render(g: Graphics) {
    }

    override fun destroy() {
    }
}


fun main() {
    val myGame= MyGame(800, 600, "Koge Game")
    myGame.start()
}
```