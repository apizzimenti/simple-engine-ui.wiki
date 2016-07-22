# setup

This article covers how to use simple-engine's `core` and `ui` modules.

### `core`
Let's consider our example project:

```
proj/
    |__ app/
    |   |__ scripts/
    |   |   |__ index.js
    |   |
    |   |__ styles/
    |   |   |__ main.css
    |   |
    |   |__ index.html
    |
    |__ Gruntfile.js
    |
    |__ node_modules/
    |   |__ ...
    |__ bower_components/
        |__ ...
```

In order to use the `core` module correctly, we'll have to add a couple of files.


#### game markup
This markup contains the text and options for the game itself. An example game markup file looks like this:

```
<div id="start">
    You've just started reading the documentation. Do you continue, or are you done?

    <div id="Continue">
        Awesome! Good luck learning!
    </div>
   
    <div id="Done">
        Alright :) Have a good time!
    </div>
</div>
```

This file can be named anything, but it must be an html file. For the sake of example, we'll call it `game.html` and put it in the `app/` directory, like so:

```
proj/
    |__ app/
    |   |__ scripts/
    |   |   |__ index.js
    |   |
    |   |__ styles/
    |   |   |__ main.css
    |   |
    |   |__ index.html
    |   |__ game.html
    |
    |__ Gruntfile.js
    |
    |__ node_modules/
    |   |__ ...
    |__ bower_components/
        |__ ...
```

#### `engine.json`
We're going to add a file called `engine.json`. This is the file that `core` looks for when configuring itself. We'll put it in the root directory of the project:

```
proj/
    |__ app/
    |   |__ scripts/
    |   |   |__ index.js
    |   |
    |   |__ styles/
    |   |   |__ main.css
    |   |
    |   |__ index.html
    |
    |__ Gruntfile.js
    |__ engine.json
    |__ node_modules/
    |   |__ ...
    |__ bower_components/
        |__ ...
```

| option | description | default |
| :----: | :---------: | :-----: |
| `src`  | html file containing the nested game| `./game.html` |
| `cwd`  | directory to start looking for html in | `./` |
| `dest` | path to output file | `./simpleDom.js` |
| `toplevelid` | the html id tag to start parsing from | `start` |

The `engine.json` file in our project would look something like this:

```
{
    "src": "game.html",
    "cwd": "app",
    "dest": "app/scripts/simpleDom.js",
    "toplevelid": "start"
}
```

Even though many of these parameters match their default values, they are there for the sake of example.

#### `ui`
Include the main javascript and css files in your `index.html` file (or whichever file is dedicated to the game):

```
<html>
    <head>
        <link href="path/to/simple-engine-ui.css" rel="stylesheet" type="text/css">
    </head>
    <body>
        <script href="path/to/simple-engine-ui.js"></script>
        <script href="index.js"></script>
            
        <div id="simple-engine"></div>
    </body>
</html>
```

If you have the `gulp-wiredep` or `gulp-wiredep` tasks configured, these will be injected automatically.

At the end of setup, the project should look like this:

 ```
proj/
    |__ app/
    |   |__ scripts/
    |   |   |__ index.js
    |   |
    |   |__ styles/
    |   |   |__ main.css
    |   |
    |   |__ index.html
    |
    |__ Gruntfile.js
    |__ engine.json
    |__ node_modules/
    |   |__ ...
    |__ bower_components/
        |__ ...
```

And we are ready to use simple-engine!