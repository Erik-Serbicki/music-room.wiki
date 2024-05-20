Link: https://www.youtube.com/watch?v=2i6FeATm9ZY&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=8

### Cleaning up the create room page

First, let's center up everything in the create room page. Tim does this in the CSS in the video, you could also use material components in the react page instead. The choice is up to you. I will stick as close to the videos as I can, and so will do this in CSS as well.

Keep in mind the frontend here is not the 'best' way of doing things. If you are more competent in frontend either in CSS or material ui, do it your way instead. I want to make this guide easy to follow along with for someone watching the videos, so I will stick with what Tim does. 

```css
.center{
    position: absolute;
    top: 40%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```

He creates a new class, and adds some properties so that anything with that class applied to it will be centered relative to its parent.

Once you add this, hop over to App.js and give the div the class.

```javascript
return ( 
        <div className="center">
            <HomePage />
        </div>   
    );
```

Now, we should have our grid centered in the window.

### The Join Room Page - UI

First, let's get our import statements done. Here we will import a few things from MaterialUI and from the react router.

```javascript
import { Button, Grid, Typography, TextField } from "@mui/material";
import { Link } from "react-router-dom";
import {useState} from "react";
```

The UI for this page will be pretty simple: a field to type in a room code, a button to submit, and button to go back to home. Like the Create Room page we will put our elements inside a Grid component.

Let's start with the Grid, a page heading, and the text field.

First, before the return statement, add the useState hook.

```javascript
const [state, setState] = useState({
        roomCode: "", 
        errormsg: "",
        error: false
    });
```

Next, inside the return statement, add the material ui components.

```javascript
<Grid container spacing={1} align="center">
    <Grid item xs={12}>
        <Typography variant="h3" component="h4">
            Join A Room
        </Typography>
    </Grid>
    <Grid item xs={12}>
        <TextField 
            error={state.error}
            label="Code"
            placeholder="Enter a Room Code"
            value={ state.roomCode }
            helperText = { state.errormsg }
            variant="outlined"
        />
    </Grid>
</Grid>
```

Check the join page on the website to make sure it works, at this point you should have a title and an input field.

Before moving on to the functionality, we will add the two buttons to finish up the basic UI. 

```javascript
<Grid item xs={12} >
    <Button color="primary" variant="outlined" onClick>Join Room</Button>
</Grid>
<Grid item xs={12} >
    <Button color="secondary" variant="outlined" to="/" component={Link}>Back</Button>
</Grid>
```

Again, you can change the variant and the colors to get your own look. I will go over at the end how to set up our own themes with materuial ui so we can still use the 'primary' and 'secondary' etc. keywords, but access custom colors. For now though I will use the defaults.

Notice that for a simple page routing that sends no data we can use the Link component from react router. You could even put variables in the 'to' property to have it be semi dynamic. For our case when joining a room we need to be able to handle errors AND connect to the right room, so we will build a custom onClick function for it.

Generally you will want to build custom functions for page routing to catch any errors you can think of, but for simple operations like going back to home, or navigating somewhere else on the same page, the Link componenet works just fine. 

### The Join Room Page - Functionality

Now we will write all of the methods to handle page actions. First, we need to capture the data from the text field. This function will look almost the same as the one for the Create Room page.

```javascript
function handleTextFieldChange(e){
    setState(prevState => ({
        ...prevState, roomCode: e.target.value,
    }));
}

onChange = {handleTextFieldChange}
```

The 'onChange' property goes in the TextField with all the other properties. 

Now we will add a function to handle the join room button being clicked. For now we will just add a console.log, but later we will add a POST request to the backend. 

```javascript
function roomButtonPressed(){
    console.log(state.roomCode);
}

onClick={roomButtonPressed}
```

Now, before finishing the function, lets create a view in our backend to handle the POST request. 

Go to api/views.py, and add a new JoinRoom view. Then, create a post method, and check if the users session already exists.

```python
def post(self, request, format=None):
    if not self.request.session.exists(self.request.session.session_key):
        self.request.session.create()
```

I won't go over the rest of the funciton in detail, as it is similar to what we have already done. We check to see if a code is inputted, the we check to see if that code corresponds to a room. If so, we connect, if not we return an error.

```python
class JoinRoom(APIView):
    lookup_url_kwarg = 'code'
    
    def post(self, request, format=None):
        if not self.request.session.exists(self.request.session.session_key):
            self.request.session.create()
        
        code = request.data.get(self.lookup_url_kwarg)
        if code != None:
            room_result = models.Room.objects.filter(code=code)
            if len(room_result) > 0:
                room = room_result[0]
                self.request.session['room_code'] = code
                return Response({'message': "Room Joined"}, status=status.HTTP_200_OK)
            return Response({"Bad Request": "No room found"}, status=status.HTTP_404_NOT_FOUND)
        return Response({"Bad Request": "Invalid data"}, status=status.HTTP_400_BAD_REQUEST)
```

The one extra thing Tim adds here is the session room code to the create room view as well.

```python
self.request.session['room_code'] = room.code
```

Add this line to both the if and the else in the Create Room view.

All that is left is to set up the url endpoint for the new view, and hook it up to the fronted. 

In api/urls.py

```python
path('join-room', views.JoinRoom.as_view())
```

Now let's go back to the frontend, and finish up this section by adding the POST request to the button function. This function will look very similar to the Create Room button. 

```javascript
const navigate = useNavigate();

function roomButtonPressed(){
    const requestOptions = {
        method: "POST",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify({  
            code: state.roomCode
        })
    };

    fetch('/api/join-room', requestOptions).then((response) => {
        if (response.ok){
            navigate(`/room/${state.roomCode}`)
        } else{
            setState(prevState => ({
                ...prevState, error: true, errormsg: "Room Not Found"
            }));
        }
    }).catch((error) => {
        console.log(error)
    });
}
```

Don't forget to import useNavigate at the top. You can put it in the curly braces with Link, as they are both from the react router.