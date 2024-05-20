Link: https://www.youtube.com/watch?v=uhyHwY94vwQ&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=10

In this section Tim styles the Room page, and sets up the api endpoint for leaving rooms.

### Room Page Styling

First, we need to import everything from Material UI that we want to use on the page. Also, add `useNavigate` to the react-router-dom import.

```javascript
import { Grid, Button, Typography } from "@mui/material";
```

In the video, Tim moves the information into the Grid as Typography components. I will leave them out, except for the room code, because in our finished product I don't want to display that information. It is up to you whether to leave it or not, you could have that information displayed as icons as well if you so desired. For now, I won't have that information shown, but I might console.log() it if I want to troubleshoot.

So my Grid has two items: the room code as a title, and a button to go to home. Eventually we will build out the music player in here as well, but for now it will have just these basic items.

```javascript
Grid container spacing={1} align="center">
    <Grid item xs={12}>
        <Typography variant="h4" component="h4"> Room: {roomCode}</Typography>
    </Grid>
    <Grid item xs={12}>
        <Button color='secondary' variant='outlined' > Home </Button>
    </Grid>
</Grid>
```

### Setting up the Backend

Unfortunatly, when we click the Home button, nothing happens. If we added the regular go back properties, our server would redirect us to Home, then immediatly send us to the room again. We will actually make a method in our frontend to run when we click the button, and we want it to connect to a view in our backend. So, let's create the new view first. 

Our view need to do two things: if the session is the host, remove the room. If the session is not the host, only delete the room code from that session, but leave the room open.

You will notice that for this view we need a POST request, not a GET request. This is because we want to change data on the server.

In addition, you would probably want to make sure the room exists, and the session, and all that, and return different responses depending on those things. We won't have that here, because we know that we will only use this endpoint in the room, which can only get to if those other things exist. Best practice is still to account for everything, so you could add tht if you wish, but to stick to the tutorial, we will not.

```python
class LeaveRoom(APIView):
    def post(self, request, format=None):
        if 'room_code' in self.request.session:
            self.request.session.pop('room_code')
            host_id = self.request.session.session_key
            room_results = models.Room.objects.filter(host=host_id)
            if len(room_results) > 0:
                room = room_results[0]
                room.delete()
                
        return Response({'Message':'Success'}, status=status.HTTP_200_OK)
```

Add the new view to the urls, and that is all we need from the backend.

```python
path('leave-room', views.LeaveRoom.as_view())
```

### Finishing the Frontend

Lastly, we need to create the method in the Room.js page to connect to the endpoint and navigate to Home.

```javascript
function goHome(){
    const requestOptions = {
        method: "POST",
        headers: {"Content-Type": "application/json"},
    }
    fetch('/api/leave-room', requestOptions).then((_response) => navigate('/'))
}
```

The reason we put an underscore before response is just to make it clear we are not using the response for anything. This is a convention, it does not change how the code works.

Add `onClick={goHome}` go the button properties, and you should be good to go.

### Fixing edge cases

One thing we should probably handle is what to do on our Room page if the room no longer exists. We added logic to the Join Room page if we tried to join a room that didn't exist, but someone could still type a random code into the url, and our room page would still render.

Tim also adds logic to clear the room code from the Home Page. I did not have a problem with the room code, so the only logic I added was to the room loader to check if a room exists or not. What you should do is create a custom 404 page to tell the user a room doesn't exist, but what I have is the server redirecting you to the home page. 

Since this information is in the loader, it does not update with the state of the page, only on a page load. Therefore, if people are in a room, and the host leaves, there is no current logic to end the room. All the no host users would have to refresh the page, and then be sent back to home. This is fine for our basic web app here, but if you wanted the user expierence to be nicer, you could look into that.

All I did was add a function to the loader for the room route in the browser router on the home page.

```javascript
loader: async ({params}) => {
    const response = await fetch(`/api/get-room?code=${params.roomCode}`).then((response) => response.status);
    if (response != 200 ){
        return redirect('/');
    }
    else{
        return null;
    }
}
```

Here I am just checking to see if the response from the get room view is 200 OK (a room with that code exists), and if not we will go back to the home page. We need the return for the else because the loader needs to return something, but I have it returning null since we don't really care about any data. If you don't have this return it will not work.

This should have no conflict when creating or joining a room, it simply is there for the edge case of someone typing in a room to the url that doesn't exist, or the host leaving, and then the other users refreshing the page.

I did double check to make sure the code was resetting, and as far as I can tell everytime I went to the home page the code was null, so I am pretty sure it reset like we would expect, so no need to do the extra stuff Tim does, this one loader function should be good enough.