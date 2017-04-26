# Sprites/textures

All sprites/images are based on textures. We can load a texture like this:

```kotlin
  Textures.load("PLAYER", "img/PNG/playerShip2_red.png")
```

After the texture is loaded (check with Textures.ready()) you can use it like this:

```kotlin
  Textures["PLAYER"].queueDraw(x, y, scale, rotation)
```

This will only queue the texture in the draw buffer. To actually draw the texture call:

```kotlin
  Textures.render()
```

The buffer will be rendered once it is full. Every texture/image has it's own buffer, this reduces draw call to the video card and increases performance dramatically.

So if you are drawing a background make sure you call the render method before drawing the other sprites.

## Simple spritesheet

If you have an image with a animation on it, like this:

![Explosion](https://github.com/perses-games/kudens/blob/master/web/img/explosion9x9.png)

You can draw one of the subimages with this method:

```kotlin
  Textures["PLAYER"].queueTileDraw(x, y, horizontalCount, verticalCount, frame, scale, rotation)
```

Where horizontal and vertical count are the number of sub-images respectively and the frame is the image to draw. The left top one having number 0, the one to the right number 1, etc. 

So a class used to draw explosions might look like this:

```kotlin
class Explosion(
  var x: Float,
  var y: Float
) {
    val texture: Texture by lazy { Textures["EXPLOSION1"] }
    var frameTime = 0.016f
    var currentFrame = frameTime
    var frame = 0
    var frameCount = 81
    var dead = false

    override fun update(delta: Float) {
        currentFrame -= delta

        if (currentFrame < 0) {
            currentFrame += frameTime
            frame++
        }

        if (frame >= frameCount) {
            dead = true
        }
    }

    override fun draw() {
        if (!dead) {
            texture.queueTileDraw(x, y, 9, 9, frame, 1.5f)
        }
    }

}
```