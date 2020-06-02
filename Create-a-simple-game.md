Before diving into the APIs provided by Koge, let's create a very simple "game" to introduce the first concepts of creating game using Koge.

In this page we'll look at:
1. Creating the Game scene
2. Drawing Sprites
3. Drawing Text
4. Handel User input 
5. Playing sound effects
6. Load Level
7. Physics using JBox2D

## Project Setup
Refer to the page [Getting Started](https://github.com/MoncefYabi/Koge/wiki/Getting-Started).

## Koge game Graph
The Koge game graph consist of 4 main objects: the Game, the Scene, the Level and the Sprites Objects.
 
![Game Graph](https://raw.githubusercontent.com/KogeLabs/Koge/master/game_graph.png)

## Game object
The Game object it is the entry point for your app and it holds the complete elements for a Koge game. It will be created using the Koge DSL syntax.

Let's create a Game window with 800*600 as dimension and "Koge" as Window name.

``` Kotlin
fun main() {
  game(800, 600, "Koge") {
      whenInit {}
      whenUpdate {}
      render {}
      whenDestroy {}
  }
}
``` 
In the "whenInit" block will the game initialization take place. The "whenUpdate" block you can put the game code that needs to be updated periodically. In the "render" block you can add game elements that needs to be rendered, like Text or Sprites. while the game sessions is disposed the "whenDestroy" block will be called internally, in this block you can destroy the objects loaded during the Koge session. 

## Scene object
The Scene object can be created inside or outside the game block and it will be added to the game using the "**+**" operator. The game block can contain 0 or n scenes. 
Like the Game block the Scene block will contains also following DSL blocks:
- "whenInit" 
- "whenUpdate" 
- "render"
- "whenDestroy"
``` Kotlin
val scene1 = scene("Level 1") {
    whenInit {
    }

    whenUpdate {
    }

    render {
    }
}

fun main() {
  game(800, 600, "Koge") {
      +scene1 // The scene object is added to the game using the + operator 
      whenInit {
         setActiveScene("Level 1") // set the active scene in case we have multiple scene object created
      }
      whenUpdate {}
      render {}
      whenDestroy {}
  }
}
``` 

## Game resources
We need a few images and _sound_ to make our game look nice and pretty. To make the assets available to the game, we have to place them in the folder `resources/textures` for images and `resources/sounds` for sound effects (more on that later). 
To draw Sprite on the scene, first we need to crate a Sprite object that hold the Texture information and the position where to draw it.
Lets create a sprite using the following resource:

![Sprite example](https://raw.githubusercontent.com/KogeLabs/koge-samples/master/src/main/resources/textures/enemy.png)

In koge we can create a static Sprite or an animated Sprite using a Sprite sheet. In this example we will crate an animated Sprite. 

The Sprite sheet in this example contains 8*8 images, the first animation have the start index 1 and the end index 2. (image 1 form the top left to the image 2 from the top left) In this example we will be content with only tow animations frames. 
``` Kotlin 
val enemy= animatedsprite(8,8){ // The Sprite sheet contains 8*8 images 
    texturePath="/textures/enemy.png" // Resource path
    xPos=800f // X position of the Sprite
    yPos=690f // Y position of the Sprite
    delay=5 // Animation speed

    // Add a new Frame 
    frame { 
        name="orange" // Name of the Frame
        start=1 // Start index, first sub image from the top left  
        end=2  // End index, second image from the top left
        loop=true // loop the animation
    }
    // Add a new Frame
    frame {
        name="orange_die"
        start=3 // Third image from the top left
        end=3 // Third image from the top left
        loop=false
    }
    // Set the default animation to start with
    activeAnimationName="orange"

}
```

The new created animation Sprite can be added to the scene using the "**+**" operator:

``` Kotlin 
val scene1 = scene("Level 1") {
   +enemy // Add the new Sprite the the scene using the "**+**" operator
   ...
}
```

## Drawing Text
We need first to set the Font to use in the Game session. Koge will generate the font from the java.awt library. The font object is a global object and it should be initialized in the game block.  
The code should look like this:

``` Kotlin 
game(800, 600, "Koge") {
        ...
        whenInit {
            font.init(Font("Comic Sans MS", Font.PLAIN, 16), true) // Initialize the font object from the java.awt.Font.
            ...
        }
        render {
            g.drawText("This is a text", 10f, 10f) // In the render block we will draw the text string using the drawText method from the g object.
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

## Handel User input
TODO

## Playing sound effects
TODO

## Load Game Level
TODO

## Physics using JBox2D
TODO

The complete example code can be found [here](https://github.com/KogeLabs/koge-samples/blob/master/src/main/kotlin/org/koge/samples/app.kt).
