# Window Instance
This Object is for information and configurement about Game and Game Window itself.  
Usually provided as arguments for events.

### `<windowInstance>.width` and `<windowInstance>.height`:
Number values of Width and Height of the Game Window.
  
### `<windowInstance>.borderless`:
Boolean value of if the Game Window is borderless.
  
### `<windowInstance>.exit()`:
Terminates the app.
  
### `<windowInstance>.minimize()`:
Minimizes the Game Window.
  
### `<windowInstance>.maximize()`:
Maximizes the Game Window.
  
### `<windowInstance>.setBorderless(bool)`:
Sets the border satuation of the Game Window.
- `bool`: A boolean value. If it's true, the Game Window will be borderless. If it's false, the Game Window will be bordered.
  
### `<windowInstance>.setPos(x, y)`:
Sets the position of the Game Window(Top-left Corner).
- `x`: A string value that will be the X axis of the Game Window.
- `Y`: A string value that will be the Y axis of the Game Window.
  
### `<windowInstance>.getPos()`:
Returns an object that includes the position of the Game Window(Top-left Corner).
  
### `<windowInstance>.setTitle(title)`:
Sets the title of the Game Window.
- `title`: A string value that will be the title of the Game Window.
  
### `<windowInstance>.loadImage(imagePath)`:
Loads an image to be used with `<graphicsInstance>`.
- `imagePath`: A string value of the path of the image to load.

### `<windowInstance>.SpriteSheet`:
SpriteSheet Class. Wiki page is being worked on.
  
### `<windowInstance>.newAnimation(SpriteSheet, frameDuration, anim, options)`:
Animation Class. Wiki page is being worked on.  
- `SpriteSheet`: `<SpriteSheet>`. Sprite Sheet to be Animated.
- `frameDuration`: A Number value of the duration of each frame.
- `anim`: A NumberArray consist of frame id's of the `<SpriteSheet>` to animate respectively (Optinal).
- `options`: A object value of the options to use.

**WIP...**