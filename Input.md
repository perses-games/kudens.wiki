# Keyboard

To check whether a key is down use the Input class:

```kotlin
  if (Input.isDown(KeyCode.SPACE.keyCode)) {
    fire(time, delta)
  }
```

Not all keycodes may be defined, but they are the javascript KeyboardEvent.keyCode ones.

# Mouse

To receive events instead of polling them you can set the current InputProcessor on the Input class:

```kotlin
  Input.setInputProcessor(object : EmptyInputProcessor() {
    override fun mouseMove(x: Float, y: Float) {
      println("Mouse move: $x, $y")
    }

    override fun pointerClick(pointer: Int, x: Float, y: Float) {
      println("Mouse click: $pointer -> $x, $y")
    }
  })
```

The received coordinates are the game coordinates, so they depend on the width or height you have set. This also means you can receive values outside of the playfield when users move over the border regions.

This is the InputProcessor interface:

```kotlin
interface InputProcessor {

    fun keyPressed(charCode: Int)

    fun keyDown(keyCode: Int)

    fun keyUp(keyCode: Int)

    fun pointerClick(pointer: Int, x: Float, y: Float)

    fun mouseMove(x: Float, y: Float)

}
```
