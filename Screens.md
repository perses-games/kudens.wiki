# Screens

You start a game with:

```kotlin
    Game.start(<Screen>)
```

Implement the screen class and off you go, screen class:

```kotlin
abstract class Screen {

    open fun loadResources() {}

    open fun unloadResources() {}

    abstract fun update(time: Float, delta: Float)

    abstract fun render()

}
```

See the [starter project](https://github.com/perses-games/empty-kudens) for an example implementation.

When you want to switch to another screen (from menu to game for example), just call:

```kotlin
    Game.setScreen(<new screen>)
```

This will unload the resources in the old screen, switch the screen and start loading the resources in the new screen.
