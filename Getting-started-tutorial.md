# Getting started with rebel-router

This short tutorial will show you how easy it is to get up and running with the rebel-router. You will create the worlds simplest web app with three pages.

# Set-up

Because the rebel-router is designed for ultra-modern applications and is written in ES2015 there are a few set-up steps we must do so we are able to package and transpile our application for use on todays browsers.

##Project folder

First of all create your project in an empty directory called "simple-example". Have a terminal window open at this directory ready for subsiquent steps.

![](http://i.imgur.com/WlrAL3p.png)

##npm

First we will create a package.json file for our project. At the terminal within the "simple" directrory run the following command and follow the instructions, for the sake of this tutorial all the defaults are fine:

`npm init`

You should now have a package.json file within the "simple" directory that looks something like this:

```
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