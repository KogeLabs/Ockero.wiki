## Pre-Requirements
* Java JDK
* IntelliJ IDEA (community or Ultimate edition)

## Project Setup

* Download the project source code from the Koge [repository](https://github.com/MoncefYabi/Koge/archive/master.zip)
* Extract the zip file
* Open the extracted folder directly in the IntelliJ IDEA
* Wait until the gradle build is finished

**If you doesn't have IntelliJ IDEA ore Gradle**
* Do same as above but instead of using the IntelliJ IDEA run gradlew.bat or just gradlew located in the root Koge folder.
### Folder structure 
```
+- src
    -- main
       -- kotlin
          -- app        // In the folder **app** you can place your code
          -- org.kotlin // The kotlin code for Koge
       -- resources
          -- shaders 
          -- textures
    -- test
```
### Dependencies 
* Lwjgl 3
* JOML
* Stb

**Gradle Kotlin SDL dependencies configuration:**

``` Kotlin
...
dependencies {
    implementation(kotlin("stdlib-jdk8"))
    implementation(platform("org.lwjgl:lwjgl-bom:$lwjglVersion"))

    implementation("org.lwjgl", "lwjgl")
    implementation("org.lwjgl", "lwjgl-assimp")
    implementation("org.lwjgl", "lwjgl-glfw")
    implementation("org.lwjgl", "lwjgl-openal")
    implementation("org.lwjgl", "lwjgl-opengl")
    implementation("org.lwjgl", "lwjgl-stb")
    runtimeOnly("org.lwjgl", "lwjgl", classifier = lwjglNatives)
    runtimeOnly("org.lwjgl", "lwjgl-assimp", classifier = lwjglNatives)
    runtimeOnly("org.lwjgl", "lwjgl-glfw", classifier = lwjglNatives)
    runtimeOnly("org.lwjgl", "lwjgl-openal", classifier = lwjglNatives)
    runtimeOnly("org.lwjgl", "lwjgl-opengl", classifier = lwjglNatives)
    runtimeOnly("org.lwjgl", "lwjgl-stb", classifier = lwjglNatives)
    implementation("org.joml", "joml", jomlVersion)
}
...
```
