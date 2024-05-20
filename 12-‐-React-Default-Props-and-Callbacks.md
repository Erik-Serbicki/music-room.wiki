Link: https://www.youtube.com/watch?v=YDgZd9i3le4&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=12

### Props on the Create Room Page

In the video, Tim creates a static variable called defaultProps to hold all the default values he wants. What we can do instead is define the props and their defaults in the function itself, and then when we call this CreateRoom component, we can specify values for those props or continue with the defaults.

What this looks like is adding an object when we define the function, and this object will hold all of the props.

```javascript
export default function CreateRoom({votesToSkip=1, guestCanPause=true, update=false, roomCode=null, updateCallback= ()=>{}})
```

This syntax is called 'destructuring', since we define each prop seperatly. If we didn't need to define defaults, we could instead use this syntax:

```javascript
export default function CreateRoom(props)
```

The way props work with functional components is that we don't need to know how the props are used in the parent component. We could simply call 

```javascript
<CreateRoom votesToSkip={2} />
```

Now, in the CreateRoom.js, everytime we used props.votesToSkip, it would fill in the value. Since we want to have default values, we will go with the destructuring syntax this time.

Our task is to change the code in the CreateRoom.js to use these new props. 

First, in the state.

```javascript
const [state, setState] = useState({
    guestCanPause: guestCanPause,
    votesToSkip: votesToSkip,
});
```

One thing you might want to do is change the name of the props. It can get confusing because we have the state variables named the same thing as the props. I will keep it like this because Tim does in the tutorial, but you can consider changing the name of the props, at lkeast the votesToSkip and guestCanPause props.

If not, just keep in mind that in the rest of your code, state.variableName is the one that will update depending on the input of the user, and variableName refers to the prop itself. This will not change as the state updates.

So, in the TextField component near the bottom of the page, putting

```javascript
defaultValue={votesToSkip}
```

will set the default value of the text input field as whatever was passed through as a prop. Since this is the default value of the text field, we do not want this to change as the state updates.

And, in the RadioGroup component,

```javascript
defaultValue={guestCanPause}
```

### Changing CreateRoom Based on Props

We want the look of the CreateRoom page to change depending on if we have called it in the home page, or as the settings menu. We will now add logic to change the rendered components depending on the value of the 'update' prop.

First, above the return statement let's add logic to change the title of the page.

```javascript
const title = update ? "Settings" : "Create a Room";
```

In the Typography component, simply replace 'Create a Room' with `{title}`.

You chould be able to check and see that that works now.

Next, we will move the button components into their own function, and add logic to render that function, or another one which will be the setup we want for settings.

Cut and paste the two grid items that are the buttons, put them in a new function, and put both buttons inside the same grid item.

```javascript
function renderCreateButtons(){
    return(
        <Grid item xs={12} align="center" >
            <Button color="primary" variant="outlined" onClick={handleRoomButtonPressed}>Create a Room</Button>
            <Button color="secondary" variant="outlined" to="/" component={Link}>Back</Button>
        </Grid>
    );
}
```

Make a second function, and inside it will only have one button that for now will be the same as the Create a Room button. 

```javascript
function renderSettingsButtons(){
    return(
        <Grid item xs={12} align="center" >
            <Button color="primary" variant="outlined" onClick={handleRoomButtonPressed}>Save</Button>
        </Grid>
    );
}
```

Here we have only changed the text of the button, but next we will create a new function for it. Lastly, go to where the buttons used to be in the return statement add add logic to render each function.

```javascript
{ update ? renderSettingsButtons() : renderCreateButtons() }
```

Lastly, lets add a function to make the 'save' button actually work.

```javascript
function handleSaveButtonPressed(){
    // Set the options for the request: method, content type, and actual data in the body
    const requestOptions = {
        method: "PATCH",
        headers: {"Content-Type" : "application/json"},
        body: JSON.stringify({
            votes_to_skip: state.votesToSkip,
            guest_can_pause: state.guestCanPause,
            code: roomCode,
        }),
    };

    // fetch to the endpoint we want, take the response we get, and navigate to room page
    fetch("/api/update-room", requestOptions).then( 
        (response) => {
            if (response.ok) {
                setState(prevState => ({
                    ...prevState, msg: "Settings Saved!",
                }));
            } else {
                setState(prevState => ({
                    ...prevState, msg: response.statusText,
                }));
            }
        });
}
```

Add the 'msg' property to the state

```javascript
const [state, setState] = useState({
    guestCanPause: guestCanPause,
    votesToSkip: votesToSkip,
    saveMsg: '',
    saveSuccess: true;
});

```

And change the onClick property of the button in the renderSettingsButtons() function.

```javascript
onClick={handleSaveButtonPressed}
```

To show the message on screen, Tim uses the Collapse and Alert components from MaterialUI. Let's go ahead and import that. Simply add 'Collapse' and 'Alert' to the import statement from "@mui/material"

To use it, we will create a new Grid item at the top of the return statement.

```javascript
<Grid item xs={12}>
    <Collapse in={state.SaveMsg != ''}>
        { state.saveSuccess ? (
            <Alert 
                severity="success" 
                variant="outlined" 
                onClose={() => {
                    setState(prevState => ({
                        ...prevState, saveMsg: '', saveSuccess: true,
                    }));
            }}
            >
                {state.saveMsg}
            </Alert>
        ) : (
            <Alert
                severity="error"
                variant="outlined"
                onClose={() => {
                    setState(prevState => ({
                        ...prevState, saveMsg: '', saveSuccess: true,
                    }));
            }}
            >
                {state.saveMsg}
            </Alert>
    )}
    </Collapse>
</Grid>
```

This adds a nice, color coded popup message, with an icon the user can click to close it.


The only problem with this code right now is that if we try to change the settings and then go back, you can see that the values are not actually changed until you refresh the page. What we want to do is call the getRoomDetails() function when we go back, and that is what our updateCallback() prop is for.

Simply call it at the end of the fetch request in the save button function, and it will call the getRoomDetails() function, because we passed it through in the room page.