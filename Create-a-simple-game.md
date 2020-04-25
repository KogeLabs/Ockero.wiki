Before diving into the APIs provided by Koge, let's create a very simple "game" to introduce the first concepts of creating game using Koge.

In this page we'll look at:
1. Creating the Game scene
2. Drawing Sprites
3. Drawing Text
4. Handel User input 
5. Playing sound effects (TODO)

## Project Setup
Refer to the page [Getting Started](https://github.com/MoncefYabi/Koge/wiki/Getting-Started).

## Game scene
First we need to setup our scene. We need to create a Kotlin file in the folder **app**, ex.: app.kt. This file will hold the main() function for our game.

``` Kotlin
fun main() {
  // Your code here
}
``` 
Moving to the interesting part. We'll start with the central entry point to the Koge word, namely the Class **Game**. The code should look like this:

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
    // Create the game scene with a 800x600 window
    MyGame(800, 600, "Koge Game").apply {
        // let start our game
        start()
    }
}
```

In the class MyGame we extended the class Game and we override some functions. The first one is the function **init**.
Here we will Initialize our scene and Assetes:  
``` Kotlin
    override fun init() {

    }
``` 
The **run** function, or the game loop, will hold our game logic.
``` Kotlin
    override fun run(fps: Int) {
    }
```
Time to render our Assets. In the **render** function, we'll add our rendering code.
``` Kotlin
    override fun render(g: Graphics) {
    }
``` 
After we stop the game, the **destroy** function will be called internally. Here we can destroy the objects loaded during the game session.   
``` Kotlin
    override fun destroy() {
    }
``` 
## Drawing Sprites
We need a few images and _sound (not yet implemented)_ to make our game look nice and pretty. To make the assets available to the game, we have to place them in the folder `resources/textures` for images and `resources/sounds` for sound effects (more on that later). 
To draw Textures on the scene, first we need to crate a Sprite object that hold the Texture information and the position where to draw it.
``` Kotlin 
private val sprite = Sprite("/textures/boss.gif") // The default position is x=0 and y=0.
```
In the render function we can draw the sprite:
``` Kotlin 
override fun init() {
        sprite.init() // init the Sprite and load the image sprite to the GPU.
}

override fun render(g: Graphics) {
        g.draw(sprite) // We use the Class Graphics to render the Sprite on the scene.
}
```
## Drawing Text
We need first to set the Font to use in the Game session. Koge will generate the font from the java.awt library. 
The code should look like this:

``` Kotlin 
override fun init() {
        font.init(java.awt.Font(java.awt.Font.MONOSPACED, java.awt.Font.PLAIN, 16), true)
}

override fun render(g: Graphics) {
        g.drawText("Dummy text",10f,10f)
}
```
## Handel User input
All of the input facilities are accessed via following functions:
``` Kotlin
class MyGame(width: Int, height: Int, title: String) : Game(width, height, title) {
    ...
    override fun keyDown(e: KeyDownEvent) {
        when(e.key){
            Key.KEY_UP -> sprite.moveY(-5f)
            Key.KEY_DOWN -> sprite.moveY(5f)
            Key.KEY_LEFT -> sprite.moveX(-5f)
            Key.KEY_RIGHT -> sprite.moveX(5f)
        }
    }

    override fun mouseButtonPressed(e: MousePressedEvent) {
        println(e.button)
    }

    override fun mouseButtonReleased(e: MouseReleasedEvent) {
        println(e.button)
    }

    override fun mouseCursorEnter(e: MouseCursorEnterEvent) {
        println(e.entered)
    }

    override fun mouseMoved(e: MouseMovedEvent) {
        xMouse = e.xpos
        yMouse = e.ypos
    }

    override fun mouseScrolled(e: MouseScrollEvent) {
        println("${e.xoffset} ${e.yoffset}")
    }
...
```
The complete example code can be found [here](https://github.com/KogeLabs/koge-samples/blob/master/src/main/kotlin/org/koge/samples/app.kt).
