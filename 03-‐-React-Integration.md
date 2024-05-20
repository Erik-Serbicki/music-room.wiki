Link: https://www.youtube.com/watch?v=6c2NqDyxppU&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=3

Tim goes through this step by step, and in here I will be doing so as well. He mentions there are easier ways to do set this up, but he, as well as I, think it is a good idea to learn by doing it the slow manual way like this first. If you already know how to get this up and running, go ahead and do that, and come back when you are ready to get started in react.

For the rest, lets get this install and setup going! I will assume you have npm and node.js already, as Tim covers that in the first video. If you don't there are plenty of install guides, but I will not cover it here.


### Installing the packages

First, let's just check we have npm installed. For this, we want to be in the music_controller directory.

```bash
cd music_controller
npm
```

My version of npm is 8.5.0, if you get an error here, it means you did something wrong in your npm install.

Next, we will create a new app for django to handle all of the frontend. We are going to create this inside the DjangoCourse directory, so at the same level as api and music_controller.

```bash
python manage.py startapp frontend
cd frontend
```

We will now manually create some folders to hold future files. Create three folders: src, static, and templates. In src create another folder called components, and in static create three more folders called frontend, css, and images. It should look like this: 

![Frontend app directory](/tut_images/FrontendApp.png)

Now, initialize a new npm project. This will add a bunch of files to the directory. Make sure you are in the DjangoCourse/frontend directory

```bash
npm init -y
```
Once you see the node_modules folder appear, make sure to put node_modules/ in the .gitignore file. Not doing so will massivley bloat the commit.

Now we get to the fun part: installing a bunch of packages that might not work. Yay!

We will use webpack to compress all out different javascript files into a single output file, and babel to make our code work on many different browsers.

```bash
npm i webpack webpack-cli --save-dev
npm i @babel/core babel-loader @babel/preset-env @babel/preset-react --save-dev
npm i react react-dom --save-dev
```

Those are all the same as in Tim's video, but should be fine to get the latest version. Tim installs material-ui next, and this is the first main difference. Material-ui is now in version 5, with a v6 alpha. The syntax is different, including the install. 

```bash
npm install @mui/material @emotion/react @emotion/styled
```

We will use material ui to build nice (ish) looking webpages with minimal effort. It is sort of like Boootstrap for CSS, if you are familiar with that.

The next install is different as well. If you try the install Tim shows, you'll get a message saying it is deprecated, and point you to this package

```bash
npm i @babel-plugin-transform-class-properties
```

Next, we go back to following the video.

```bash
npm i react-router-dom
npm i @mui/icons-material
```

### Config files

Now lets set up some config files for babel and webpack. In the frontend folder, create babel.config.json

```json
{
    "presets" : [
        
        [
            "@babel/preset-env",
        {
            "targets" : {
                "node": 10
            }
        }
        ],
        "@babel/preset-react"
    ],
    "plugins" : ["@babel/plugin-transform-class-properties"]
} 
```

Next, create webpack.config.js

```javascript
const path = require("path");
const webpack = require("webpack");

module.exports = (env, argv) => {
  const mode = argv.mode || "development";

  return {
    entry: "./src/index.js",
  output: {
    path: path.resolve(__dirname, "./static/frontend"),
    filename: "[name].js",
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
        },
      },
    ],
  },
  optimization: {
    minimize: true,
  },
  plugins: [
    new webpack.DefinePlugin({
      'process.env.NODE_ENV' : JSON.stringify(mode)
    }),
  ],
  }
};
```

This config file tells webpack where to find the javascript files, and where to bundle them to. It will only work if you have named the directories the same, so if you changed them earlier, change them here too. My config file looks a bit different than Tim's. This is to get around a warning that appeared everytime I ran `npm run dev`, that said "Conflicting values for process.env.Node_ENV". This error shows up if you have defined the run mode (in this case 'dev') in the package.json, but the mode in the webpack config file says production. It is not the end of the world if you see that error, your code will still run fine. However, I wrapped the config in a function, so that the mode would change depending on which mode was run in the command line. That way, both dev and production match up.

Lastly, we will go the package.json and add two scripts, one to run for development, and one to run for production.

```javascript
"scripts": {
    "dev": "webpack watch --mode development",
    "build": "webpack --mode production"
  },
```

For the newer version of webpack I am using, the 'watch' needs to go before '--mode'.

### Creating Our First Page

First, we will create the entry point javascript file. Add index.js to the src/ folder.

The game plan is to create a minimal HTML template to link to Django, and the have our react code take over that HTML file to create our webpage.

In the templates folder, make a new folder called frontend, and in there make an index.html file.

#### A Quick Note On Refreshing

The way we have webpack set up, we SHOULD be able to see any changes made to the server, be it in python on the backend or React on the frontend, the server should update when we refresh the page. However, occasionally with React componenets, I have noticed that a simple refresh does not show me the changes I have made.

If this happens to you, try these things: first, check your code. Make sure you have no errors ANYWHERE, and even if you don't, your code might still have some errors that it doesn't tell you. In Chrome, if you inspect element and look at the console, errors should appear there, but sometimes they dont. So, first step, double and triple check your code.

If you are 100% sure it is not your fault that the page isn't updating, try a hard refresh. You can press Ctrl+Shift+R to hard refresh the page in Chrome. Furthermore, if you have the insepct menu open, you can right click the refresh button, and see 'Empty Cache and Hard Reload'.

Lastly, your webpack config might be off. If you copied Tim's file from his Github it might not be completley compatible with the new version of webpack, so try using my webpack config instead. If you are following this far in the future and my webpack version is different from yours, you will need to do some research on your own to see if anything changed.

Those are the three problems I ran into when making this: bad code, bad webpack config, or simply needed to hard reload.

### Back to the First Page

I used the html-5 boilerplate VSCode extension, you do not need it, but you can install it in the VSCode extensions tab if you want. We want to set up a very basic html page, we will add jquery and the roboto font from GoogleFonts as well.

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <title>Music Controller</title>
        <meta name="description" content="">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        {% load static %}
        <link rel="stylesheet" type="text/css" href="{% static "css/index.css" %}">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
        <link
            rel="stylesheet"
            href="https://fonts.googleapis.com/css?family=Roboto:300,400,500,700&display=swap"
        />
    </head>
    <body>
        <div id="main">
            <div id="app"></div>
        </div>
        <script src="{% static "frontend/main.js" %}" ></script>
    </body>
</html>
```

Now lets go views.py in the frontend folder and set that up. The view will render the html file we just made.

Don't forget, we need to make an endpoint to point to this view. We need to create a urls.py, add the app url to the urls.py in music_controller, AND add the frontend app to the settings.py file.

add to urls.py in music_controller:

```python
path("", include('frontend.urls')),
```

add to settings.py in INSTALLED_APPS:

```python
"frontend.apps.FrontendConfig",
```

add to urls.py in frontend:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index)
]
```

Almost there! In the next section we will use react to actually show something on the webpage.

### Creating A Component in React

First, go to src/components and create App.js.

Imports:
```javascript
import React from "react";
import { render } from "react-dom";
```
Component:
```javascript
export default function App()
{
    return (<h1>Hello There!</h1>);
}
```

Show the component on the html page:
```javascript
const appDiv = document.getElementById("app");
const root = createRoot(appDiv);
root.render(< App tab="home"/>);
```

This is the beginning of the main divergence between this project and Tim's version. This is a functinoal component, as opposed to the class based component shown in the video. You can see the imports are a little different, and the component itself is much simpler.

In addition, react-dom 'render' has been replaced by 'createRoot'. You can still use render if you would like, but you'll get an warning telling you its been deprecated.

Last couple things: first, we need to add App to the index.js.
```javascript
import App from './components/App';
```

Next, we need to run the webpack development script we added in package.json. Make sure your server is running and you have errors first, then in the terminal, in the frontend directory type

```bash
npm run dev
```

If it runs ok, it will auto update every time the javascript is changed, and bundle it all into one main.js file in static/frontend/. I like to open a third terminal at this point, and have one for webpack, one for the server, and one to type commands in. Just make sure to cd to the correct directories before running commands.

All that being said, navigate to the home page of your website, which is just the localhost without any endpoints, and you should see your page being rendered!