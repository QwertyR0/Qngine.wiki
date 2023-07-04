## Fundamentals:

### init(w, pl):
This function is needed for Qngine to work in (This might change in other versions).  
This function will be executed before gameloop, when everything is established in Qngine. 
  
- `w`: `<windowInstance>` Object for information and configurement about Game and Game Window itself.
- `pl`: `<pluginsInterface>` Object for Plugin(s) provided user interface functions.

### loop(w, dt, pl):
This function is needed for Qngine to work in (This might change in other versions).  
This function is where you make your calculations and arrangements.
  
- `w`: `<windowInstance>` Object for information and configurement about Game and Game Window itself.
- `dt`: Time difference between previous and current frame.
- `pl`: `<pluginsInterface>` Object for Plugin(s) provided user interface functions.

### draw(w, graphics, pl):
This function is needed for Qngine to work in (This might change in other versions).  
This function is where you do the drawing for your game.  
Runs every frame.  
  
- `w`: `<windowInstance>` Object for information and configurement about Game and Game Window itself.  
- `graphics`: `<graphicsInstance>` Object to be used for drawing graphics.  
- `pl`: `<pluginsInterface>` Object for Plugin(s) provided user interface functions.  

## Events:
Events are divided into two groups: IO Events and Plugin Events.  
This seperation doesn't effect their usages.
These events are called in both Game file and Plugins.  
  
### keyDown(key):
Called when pressed a key from keyboard.   
  
- `key`: `string` The pressed key.

### keyUp(key):
Called when released a key from keyboard.  
  
- `key`: `string` The released key.

### mousePressed(button, x, y):
Called when pressed a button from the mouse.  
  
- `button`: `number` The pressed button. Its value is 1 for left button. Its value is 2 for middle button.Its value is 3 for right button.
- `x`: `number` X coordinate of the mouse when the event happend.
- `y`: `number` Y coordinate of the mouse when the event happend.

### mouseReleased(button, x, y):
Called when released a button from the mouse.  
  
- `button`: `number` The pressed button. Its value is 1 for left button. Its value is 2 for middle button. Its value is 3 for right button.
- `x`: `number` X coordinate of the mouse when the event happend.
- `y`: `number` Y coordinate of the mouse when the event happend.

### mouseMove(x, y):
Called when the mouse moves.  
  
- `x`: `number` X coordinate of the mouse when the event happend.
- `y`: `number` Y coordinate of the mouse when the event happend.

### mouseWheel(x, y, dy):
Called when the mouse wheel moves.  
  
- `x`: `number` X coordinate of the mouse when the event happend.
- `y`: `number` Y coordinate of the mouse when the event happend.
- `dy`: `number` Is -1 if scrolled down. Is 1 if scrolled up.  
  
### Joystick Events:  
Wiki Page WIP.  
  
**NOTE: These Events are also called in plugins**