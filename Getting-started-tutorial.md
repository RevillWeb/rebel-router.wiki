# Getting started with rebel-router

This short tutorial will show you how easy it is to get up and running with the rebel-router. You will create the worlds simplest web app with three pages.

# 1. Set-up

Because the rebel-router is designed for ultra-modern applications and is written in ES2015 there are a few set-up steps we must do so we are able to package and transpile our application for use on today's browsers.

##Project folder

First of all create your project in an empty directory called "simple-example". Have a terminal window open at this directory ready for subsequent steps.

![](http://i.imgur.com/WlrAL3p.png)

##npm

First we will create a `package.json` file for our project. At the terminal within the `simple` directory run the following command and follow the instructions, for the sake of this tutorial all the defaults are fine:

`npm init`

You should now have a `package.json` file within the `simple` directory that looks something like this:

```javascript
{
  "name": "simple",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}

```

Before we go any further lets ensure we have everything installed that we need.

###babel

To perform the transpilation we are going to use babel so lets install it and a few other modules:

`npm install babel babel-loader babel-preset-es2015 --save-dev`

###webpack

To package out little app when complete we will use webpack, which will also initiate the babel transpilation process for us too.

`npm install webpack --save-dev`

###rebel-router

Finally of course we need to install the router itself, this is equally as simple. Run the following command.

`npm install rebel-router --save`

## 2. App Structure

Open your project directory in your favourite IDE and lets start to build our app.

![](http://i.imgur.com/DluAa1S.png)

So we don't have to remember complicated commands to run when we want to package our application we can add a few config files to our project now. Create a blank file called `.babelrc` and add the following contents.

```javascript
{
  "presets": ["es2015"]
}
```

This will tell babel to use its es2015 preset which will allow it to transpile all our code to ES5 so it can run in today's browsers.

Next, create a blank file called `webpack.config.js` and add the following contents.

```javascript
module.exports = {
    context: __dirname,
    entry: "./src/app.js",
    output: {
        path: __dirname + "/dist",
        filename: "bundle.js"
    },
    module: {
        loaders: [
            {
                test: /\.js$/,
                loader: 'babel-loader',
                query: {
                    presets: ['es2015']
                }
            }
        ]
    }
};

```