# Welcome to The Wiki of Qngine!
After you installed Qngine, there are several things you need to know:
- **A Game Folder is Necessary:** Qngine searches for config.json inside the game folder. Also, you run your game by passing your game folder's path as an argument.
- **`config.json` is Necessary:** Qngine looks up for the `gameFile` inside of the config.json. Its name has to be `config.json`. It should not be in another folder, inside of the game folder.
- **Qngine is only tested in Node `version 20.2.0`:** This doesn't mean it only works in the that specific version. It should be fine in versions greater than `16.0.0`.
- **You Should Expect Bugs:** This library is just so new and I don't spend all of my time on Qngine.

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

There's a quanty of settings you can manage in `config.json`. These Are:

### `"gameFile"`:
This is needed for Qngine to work. It should contain a string.  
You may write the full path of the Game File, Just `"./main.js"` also works fine.