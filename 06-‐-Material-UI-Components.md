Link: https://www.youtube.com/watch?v=bQXhG1eZGLM&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=6

In this video, Tim makes the CreateRoom page frontend, with React and MaterialUI. In my code I will be going over the differences due to functional components and changes in materialUI.

### Setting Up the Frontend
First, we need to import a whole bunch of MaterialUI components. I do reccommend the MaterialUI documentation, especially if something in this tutorial is not making any sense to you.

First off, the import statements themselves are going to look different. In the video, the syntax is '@material-ui/core/ComponentName'. For my version of MaterialUI, it will be '@mui/material/ComponentName'. I don't beleive any of the component names themselves have changed, but if so I will note it.

Go to frontend/CreateRoom.js

Big 'ol list of imports:
```javascript
import { Button, Grid, Typography, TextField, FormHelperText, FormControl, Radio, RadioGroup, FormControlLabel } from "@mui/material";
import { Link } from "react-router-dom";
```

I will explain each component as we use it, so for now just paste the list of imports at the top.

### The CreateRoom function

First, we want a variable to hold the default amount of votes to skip. You cna choose whatever number you want here, I went with 1. All of this code will be in the CreateRoom function.

```javascript
const defaultVotes = 1;
```

One thing we don't need is the render() function wrapping our return statement like in Tim's video. The functional components handle all that for us, and it gets rendered at the very end inside App.js.

Start the return statement.
```javascript
return (
        <Grid container spacing={1}>

        </Grid>
    );
```

The Grid component is similar to flexbox in CSS, and will hold all of our other components inside of it. The 'spacing' attribute tells the grid how far apart we want each item, and you can play around with that value until you like the look.

Each Grid in a page needs at least two components. A 'Grid container', and one or more 'Grid items'. The first Grid item will be the page title.

We give the Grid item an xs={12} attribute. This means that the item will span the entire Grid container. We add a Typography comonent inside, to be the page title, and lastly write the title. At the end, the full Grid should look like this.

```javascript
<Grid container spacing={1}>
    <Grid item xs={12} align="center">
        <Typography component="h4" variant="h4">
            Create A Room
        </Typography>
    </Grid>
</Grid>
```

Try changing the 'component' and 'variant' attributes to h1-6 and see what it does to your title.

The game plan now is to make a bunch of `<Grid item>` components, each one representing something we want on our page. These will be: radio buttons to choose if guests can pause, a text field to type in the votes to skip, and two buttons, one to go back to the home page, and one to submit the data. Let's go!

Firt, copy and paste the grid item you have, and get rid of the typography component. 

Every time we want data to be sent, whatever component we have needs to be inside a FormControl component.

```javascript
<FormControl component="fieldset">

</FormControl>
```

We can put some text in there to be the big label for the buttons.

```javascript
<FormHelperText>
    Guest Control of Playback State
</FormHelperText>
```

Underneath that, but still within the form control, we can finally put the Radio buttons.

```javascript
<RadioGroup row defaultValue={true}>
    <FormControlLabel value={true} control={<Radio color="primary" />} label="Play/Pause" labelPlacement="bottom"/>
    <FormControlLabel value={false} control={<Radio color="secondary" />} label="No Control" labelPlacement="bottom"/>
</RadioGroup>
```

The full grid item should be structured like this:

```javascript
<Grid item xs={12} align="center">
    <FormControl component="fieldset">
        <FormHelperText>
            Guest Control of Playback State
        </FormHelperText>
        <RadioGroup row defaultValue={true}>
            <FormControlLabel value={true} control={<Radio color="primary" />} label="Play/Pause" labelPlacement="bottom"/>
            <FormControlLabel value={false} control={<Radio color="secondary" />} label="No Control" labelPlacement="bottom"/>
        </RadioGroup>
    </FormControl>
</Grid>
```

Now, let's move on to the text field, where we can input the votes to skip.

Quick note: if you get the error: "<div> cannot appear as descendant of <p>", this is because by default, some of the MaterialUI components are tagged as <p>. So, if you try to put a <div> inside of it, you will get that error. A fix is to set the component type `component="span"`, or `component="div"`. I like span, because it comes with no formatting of its own. 

Sometimes, the formatting works for me without needing a div element, like with the FormHelperText for the radio buttons. However, for the text field, I needed the div element to align the text to the center of the input box.

```javascript
<Grid item xs={12} align="center">
    <FormControl>
        <TextField required={true} type="number" defaultValue={defaultVotes} inputProps={{min:1, style:{textAlign: "center"}}}/>
        <FormHelperText component="span"><div align="center">Votes Required to Skip</div></FormHelperText>
    </FormControl>
</Grid>
```

Without `component="span"` in the FormHelperText, you will get the error.

In the options for the TextField, we set the type, if its required or not, the efault value, and the inputProps, which lets us add an object with extra properties (note the double curly brackets). Inside, we specify the minimum value, and the text align, so that the number is in the middle of the text field.

Lastly, we will make two buttons. The first to submit the data, and the second to go back to the home page.

```javascript
<Grid item xs={12} align="center">
    <Button color="primary" variant="contained">Create a Room</Button>
</Grid>
<Grid item xs={12} align="center" >
    <Button color="secondary" variant="contained" to="/" component={Link}>Back</Button>
</Grid>
```

The variant can be any button variant built in to MaterialUI. You can look up the documentation, but a quick alternative to "contained" is "outlined" if you want to play around with it. 

We will later add onClick events to the create room button, and statuses to the text field and radio group, but for now we have got the basic components on the page.

### Hooks
The main difference between using class based components and using funstional components are Hooks. 

Per the React documentation, "Hooks are special functions that are only available while React is rendering (which we’ll get into in more detail on the next page). They let you “hook into” different React features." Anything starting with 'use', that you need to import is a Hook. And they cannot be used by class based components, only functional components.

We will use the "useState" Hook, to keep track of changes happening on our page. First, import it at the top.

```javascript
import { useState } from "react";
```

The setup and use of useState will look similar to this.state that Tim uses. First, create the state.

```javascript
const [state, setState] = useState({
        guestCanPause: true, 
        votesToSkip: defaultVotes
    });
```

Write this just under the defaultVotes variable, this is all in the CreateRoom function. Here, I define a state name 'state' anda function 'setState'. This function name can by anything. I set it equal to useState, and put the data as an object. Now, when I want the data to change, I can call the setState function, and change the data.

Even though objects are technically mutable, in React they should be treated as immutable. So instead of directly changing the data, we need to make a new object. Here is the function to handle changing the number of votes to skip.

```javascript
function handleVotesChange(e){
    setState(prevState => ({
        ...prevState, votesToSkip: e.target.value,
    }));
};
```

Again, this is below the previous code, but above the return statement. The variable 'e' can also be named otherwise. It will just be whatever data is returned from the component that we attach the function to. Next, I call the setState function, and update it. Notice I am not changing 'state' directly.

The '...' just means that all the data that was in the object, I want to stay there. I only want to change the votesToSkip. This is very useful when you need to change some items of the object, but want others to stay the same. Otherwise, we would have to rewrite the guestCanPause variable each time we change votesToSkip. Lastly, I change the votesTOSkip variable to be 'e.target.value', which is the actual value returned from the TextField component.

To hook it up to the TextField, add `onChange={handleVotesChange}` to its list of properties.

The function for handling guest can pause change is very similar.

```javascript
function handleGuestChange(e){
    setState(prevState => ({
        ...prevState, guestCanPause: e.target.value === "true" ? true : false,
    }));
};
```

The main difference here is that we don't want the actual 'e.target.value', because the RadioGroup component returns a string. Instead, we add the inline if statement to check what the string is, and assign an actual boolean value to guestCanPause based on that. Dont forget to add `onChange={handleGuestChange}` to the properties of the RadioGroup component.

### CreateRoom Function

For now, we will just make the onClick event print out the state to the console. Later, it will go to a new page.

```javascript
function handleRoomButtonPressed(){
    console.log(state)
}
```

In the Button properties, add 'onClick={handleRoomButtonPressed}'. Now, when you go to your webpage, on Chrome you can right click and 'Inspect Element' to open up the console (should be at the bottom, below the html view). If you don't see it, next to the 'Elemnts' tab is the 'Console' tab, so you can look at it there too. 

When you click the CreateRoom button, you should see the print out in the console. You can update the values on the page, click CreateRoom again, and should see the changes reflected in the console. 

### Sending Data to the Backend

Now, instead of just printing out the state, lets send the data to our api endpoint. We need two things in the function: the request options, so all the data we are sending over, as well as the request method and content type, and then we need to actually send the request to the endpoint we want.

```javascript
// Set the options for the request: method, content type, and actual data in the body
const requestOptions = {
    method: "POST",
    headers: {"Content-Type" : "application/json"},
    body: JSON.stringify({
        votes_to_skip: state.votesToSkip,
        guest_can_pause: state.guestCanPause,
    }),
};
```

These are our request options. The method is POST, the content type is JSON, and the body hold the actual data we want to send. We are using JSON.stringify to turn the object into a string in JSON format.

Next, we send a fetch request because we will want to print out the data to the console.
```javascript
fetch("/api/create_room", requestOptions).then( (response) => response.json()).then((data) => console.log(data));
```

You could format that into more than one long line of code if you like. But here we say what endpoint we want, in this case api/create_room, and then we take the response, grab the data, then print it to the console. If it works, once you click the create room button you will see the full room object printed out in the console, which is what our CreateRoomView returns.