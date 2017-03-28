# Coordinates

The coordinates in bottom left are always 0,0 and those in the top right depend on your configuration. 

# Aspect ratio

If you take a look at the starter project ([see it here](http://empty.perses.games/)), and resize the browser window from small to big, you will see that the content resizes. This is to make it easier to display the game on multiple resolutions without changing the code.

If the browser becomes to wide or to tall you will also see some dark green borders appear.

In the main function there are the following commands:

```kotlin
    Game.view.setToWidth(1200f)

    Game.view.minAspectRatio = 1200f/1300f
    Game.view.maxAspectRatio = 1200f/900f
```

The setToWidth command set the type of the view to WIDTH and sets the width of the viewport to 1200, and declares minimum and maximum aspect ratios. This means that regardless of actual resolution, the x coordinates you are using will always be from 0-1200. The y coordinates depend on the current height of the screen (in this case the maximum vertical coordinated are always between 900f - 1300f). If min and max aspect ratio's are both 1f the maximum y coordinate will also always be 1200 and the game will be displayed in a square.

As another example, the tetris example game always has an aspect ratio of 0.5 making the height twice the width.

If you don't want the auto scaling, set the ```Game.view.type``` to ```ViewType.ABSOLUTE``` and you can set the width and the height manually (also on Game.view). 

# Draw mode

There is another option in the setup of the game:

```kotlin
    Game.view.drawMode = DrawMode.LINEAR
```

The actual size of the images drawn don't have much in commen with how it's displayed on the screen. So the images will be stretched or schrunk depending on the size of the browser. With this settings you can choose how to handle this:

### DrawMode.LINEAR

The pixels from the images are averaged from the source image, making it blurry.

### DrawMode.NEAREST

The pixels take the color from the nearest pixel in the source image, this makes it more pixelated, but you keep the source colors.
