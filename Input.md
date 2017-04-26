# Keyboard

To check whether a key is down use the Input class:

```kotlin
  if (Input.isDown(KeyCode.SPACE.keyCode)) {
    fire(time, delta)
  }
```

Not all keycodes may be defined, but they are the javascript KeyboardEvent.keyCode ones.