The sample project looks like this:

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

We are ready to use simple-engine!

### `core`
`$ engine`  
This generates a JSON map of the html game. Run the above command from the same directory that `engine.json` is in. In our case, we'd be running it from `proj/`. Our project now looks like this:

```
proj/
    |__ app/
    |   |__ scripts/
    |   |   |__ index.js
    |   |   |__ simpleDom.js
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

### `ui`
There are two ways to use the `ui` module. The only requirements are that
`simple-engine-ui.js` and `simple-engine-ui.css` are included in the html document.
If using `grunt-wiredep`, both the `js` and `css` files are main files, so they will be
included.

```
<html>
    <head>
        <link href="path/to/simple-engine-ui.css" rel="stylesheet" type="text/css">
    </head>
    <body>
        <script href="path/to/simple-engine-ui.js"></script>
            
        <span ng-app="simple-engine">
            <game></game>
        </span>
    </body>
</html>
```
You can include the `ng-app` attribute anywhere.
    
or create a normal `div` and include anywhere in your javascript.

```
// index.js
    
var window = new GameWindow(simpleDom);
    
// some HTML file
    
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
`simple-engine` will do the rest of the work.