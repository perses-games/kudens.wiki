If you take a look at the starter project [see it here](http://empty.perses.games/). And resize the browser window from small to big, you will see that the content resizes. This is to make it easier to display the game on multiple resolutions.

If the browser becomes to wide or to tall you will also see some dark green borders appear.

In the main function there are the following commands:

´´´kotlin
    Game.view.setToWidth(1200f)

    Game.view.minAspectRatio = 1200f/1300f
    Game.view.maxAspectRatio = 1200f/900f
´´´

This sets the width of the viewport to 1200, and declares minimum and maximum aspect ratios. This means that regardless of actual resolution, the x coordinates you are using will always be from 0-1200. The y coordinates depend on the current height of the screen. If min and max aspect ratio's are 1f this will also always be 1200 and the game will be displayed in a square.



