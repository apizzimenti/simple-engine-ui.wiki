# installation

Requirements: [**Node.js**](https://nodejs.org/en/download/), [**Python 3.x**](https://www.python.org/downloads/)

This project has few major requirements, however `pip` and `bower` are good things to have before you go ahead and install.

### pre-installation

Here's our sample project. `Gruntfile.js` is *not* required for simple-engine to work, nor does this have to be your actual project structure. This is purely for example purposes.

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

### installation

#### core
`$ pip install simple-engine-core`

This installs the [core](https://github.com/apizzimenti/simple-engine-core) of simple-engine. You can be in any directory when you install.

You can also download or clone the repository into a directory of your choice. If you choose to do a non-pip install, you must navigate to that directory and run:

`$ python3 setup.py`

This installs simple-engine-core.

#### ui
`$ bower install simple-engine-ui [--save[-dev]]`

This installs the [ui](https://github.com/apizzimenti/simple-engine-ui). When you run the `bower install` command, you should be in the root directory of your project, as `bower` installs dependencies in the system's current working directory. If you want to be able to be in any directory and install dependencies in the same place, add a [`.bowerrc`](https://bower.io/docs/config/) file:

```
{
    "directory": "path/to/bower_components"
}
```