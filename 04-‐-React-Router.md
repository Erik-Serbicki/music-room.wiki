Link: https://www.youtube.com/watch?v=YEmjBEDyVSY&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=4

My code differs from the video here as well, as the syntax for using the Router is dfferent as of 2022.

### Add Styling to the App

We have already set up the index.html to have a stylesheet, but we haven't actually created the stylesheet yet. Go to the static/css folder, and create index.css. You can name iit something else, as long as you also change the index.html to reflect the change.

In the css folder we will make a few basic changes, but we will use material ui in our react code for most of the actual styling. You can, of course, add more to your css file if you want to.

```css
html, body {
    height: 100%;
    margin: 0;
    padding: 0;
    /* color: white; */
}

#main{
    position: fixed;
    width: 100%;
    height: 100%;
    left: 0;
    top: 0;
}

#app{
    width: 100%;
    height: 100%;
}
```

We are making the page fullscreen, and then changing some properties for the two divs we have in index.html. Later, Tim is going to add a gradient background that the white text will look good on, but for now the page background is white so I will leave that commented out.

### React Components

I reccommend checking out the react page for learning - https://react.dev/learn

This is where I found most of the logic for functional components I use in this project.

For the basics, react works via Components. A component is a function that returns some html. We build a page out of many different components.

In the video, Tim talks about props. I will skip props here, because they work quite differently with functional components, but we will use them later when we actually need to. He also breifly mentions state, which we will also skip for now and return to when we need to use it.

Lets start coding now! Make three new files called HomePage.js, JoinRoom.js, and CreateRoom.js in the src/components directory. We are going to create multiple pages, Route to them in the HomePage, and show the HomePage in the App.js file.

My code looks different than in the video due to the react-router-dom being a new version, and my use of functional components. However, the process is the same, the syntax is just a bit different. 

In App.js, change the return statement to this:

```javascript
return (
        <div>
            <HomePage />
        </div>
        
    );
```

Make sure to import the home page as well.
```javascript
import HomePage from "./HomePage";
```

Everything else can stay the same. Here, we are just telling our App function to return the HomePage component, which will have the navigation to our other pages built in to it.

My Home page also looks different than Tim's. In the most recent version of React Router, we don't want to nest the router components like he does in the video. If you still wanted to be able to follow the video anyway, the syntax itself is different. Below is the code you need to write to follow along as close to the video as possible, but with the new syntax.

HomePage.js:

```javascript
import React from "react";
import JoinRoom from "./JoinRoom";
import CreateRoom from "./CreateRoom";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";

export default function HomePage(){
    return(
        <Router>
            <Routes>
                <Route path="/" element={<p>This is the home page</p>} />
                <Route path="/join" element={<JoinRoom />} />
                <Route path="/create" element={<CreateRoom />} />
            </Routes>
        </Router>
    );
}
```
However, doing it this way will cause your web app to be slower than it could be. The reason is that each nested Route has its own fetch call. So, when we load a page, ALL of the fetch calls need to happen before the page is resolved. The way it was explained to me in the first paragraph of the first blog post I read about the topic (you are welcome for doing your Googling for you), quick example is this: if our page needs three fetch calls, and each takes one second, the old way of structuring the page will make the loading time three seconds. Each call needs to complete one after the other. Doing it the reccomened way though, each call can happen at the same time, so it would only take one second total, and do the three fetch calls at the same time.

I encourage you to use this second method, because most of the documentation I could find does it like that. So, the better way is to define all of the Routes outside of the React componenets call in the return statement. I used createBrowserRouter to define a router variable, and then inside the return I used RouterProvider with that router variable. This was the most common method I saw from looking at documentation.

First, the new import:
```javascript
import { createBrowserRouter, RouterProvider } from "react-router-dom";
```

Next, the router variable, which uses createBrowserRouter, and holds a list of all the Route objects we want. This is still inside the HomePage function, just not inside the return statement.

```javascript
const router = createBrowserRouter([
        {
            path: "/",
            element: <p>This is the home page</p>,
        },
        {
            path: "/create",
            element: <CreateRoom />,
        },
        {
            path: "/join",
            element: <JoinRoom />,
        },
        {
            path: "/room",
            element: <Room />,
        },
    ])
```

Each Route object has many paramaters you can change, I found that these two were all I needed to get the pages up and running, but in practice there would be other things we would want to put there, which we will do later.

Lastly, in the return statement, we have the RouterProvider component.

```javascript
return(
        <RouterProvider router={router} />
    );
```

Now we can create the other pages.

JoinRoom.js:

```javascript
import React from "react";

export default function JoinRoom(){
    return <p>This is the join room page.</p>;
}
```

CreateRoom.js:

```javascript
import React from "react";

 export default function CreateRoom(){
    return <p>This is the create room page.</p>;
}
```

Before we can see the pages, we need to add the urls to the frontend urls.py. Since react handles the 'view' we can point all the urls we add to views.index.

```python
urlpatterns = [
    path('', views.index),
    path('join/', views.index),
    path('create/', views.index)
]
```

Now you should be able to navigate to '/', '/join', and '/create' and see your pages!
