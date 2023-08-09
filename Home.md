# Welcome to The Wiki of Qngine!
After you installed Qngine, there are several things you need to know:
- **A Game Folder is Necessary:** Qngine searches for config.json inside the game folder. Also, you run your game by passing your game folder's path as an argument.
- **`config.json` is Necessary:** Qngine looks up for the `"gameFile"` inside of the `config.json`. Its name has to be `config.json`. It should not be in another folder, inside of the game folder.
- **Qngine is only tested in Node `version 20.2.0`:** This doesn't mean it only works in the that specific version. It should be fine in versions greater than `16.0.0`.
- **You Should Expect Bugs:** This library is just so new and I don't spend all of my time on Qngine.

## Running your game:
Considering you have [**node.js**](https://nodejs.org/en) and Qngine installed on your system, and created a game folder with `config.json` and your game file coded 😀, open a command line and write the command:
```bash
node PATH-TO-QNGINE-FOLDER/src/engine.js PATH-TO-YOUR-GAME-FOLDER/
```  
Don't forget to replace these `"PATH-TO-QNGINE-FOLDER"` and `"PATH-TO-YOUR-GAME-FOLDER"` placeholders
  
**Note:** As a common practice of mine, I usually place the game folder within the Qngine directory to maintain simplicity in the command structure. For example, my commands would resemble: ```node ./src/engine.js ./game```.
## Model of The `config.json`:

An Example for `config.json`:
```json
{
    "title": "test",
    "gameFile": "./main.js",
    "width": 560,
    "height": 480,
    "icon": "./test.png",
    "imageSmoothing": false,
    "enableWhiteByDefault": true,
    "borderless": false
}
```

There's a quanty of settings you can manage in `config.json`. These are:

### `"gameFile"`:
This is needed for Qngine to work. It should contain a string.  
You may write the full path of the Game File, Just `"./main.js"` also works fine.  
### `"title"`:
This will be the window title of your game. It should contain a string. There is no default value for this.  
Window title will be blank if it's not filled(except you set it in with `w.setTitle()`).  
### `"width"` and `"height"`:
These are the dimensions of your game window. They should contain numbers.  
Default values for `"width"` and `"height"` are, respectively: `640`, `480`.  
### `"pos"`:
This object contains `"x"` and `"y"` values for the window position.  
#### `"x"`:
It should contain a number. Default value for `"x"` is `640` (Value might change according to your screen size).
#### `"y"`:
It should contain a number. Default value for `"y"` is `300` (Value might change according to your screen size).  
  
`"pos"` Object might be confusing, so, here's an example:
```json
"pos": {
    "x": 30
    "y": 45
}
```

### `"borderless"`:
This is the setting for making the game window borderless. It should contain a boolean value.  
Its default value is `false`.

### `"imageSmoothing"`:
Qngine uses [**Canvas**](https://github.com/Automattic/node-canvas) for rendering graphics. `"imageSmoothing"` is part of **Canvas Api**, You can get more information [here](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/imageSmoothingEnabled).  
`"imageSmoothing"` Should contain a boolean value.  
Its default value is `true`.

### `"icon"`:
This is the setting for adding an icon on the game window. It should contain a string(path to icon file).  
Defaulty there will be a **node.js** icon on the game window.

Note: There might be some performance issues while using `"icon"`.

### `"enableWhiteByDefault"`:
This sets the default color "white" from "black" so you don't always have to manually change it to "white" while working with graphcis.  
It should contain a boolean value.  
Its default value is `false`.

Note: This feature is experimental so if you encounter any issues please create an issue on github.

## Model of The Game File:
The game file is the place where your main game code will execute.  
All of the functions that are going to be called by Qngine needs to be exported(this includes Qngine events and plugin events). Other functions for your game doesn't need to be exported.
  
In this version of Qngine there are 3 necessary functions these are:  
`init()`, `loop()`, `draw()`.

An example for game file:
```js
export async function init(w, pl){
}

export function loop(w, dt, pl){
}

export function draw(w, graphics, pl){
}
```

To get more Information about the events, please visit [Fundamentals and Events](https://github.com/QwertyR0/Qngine/wiki/Fundamentals-and-Events)