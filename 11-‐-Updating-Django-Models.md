Link: https://www.youtube.com/watch?v=JOpmlhAZsPI&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=11

If the user is the host, we want them to be able to modify the settings of the room while they are in it, not just when the room is created.

To switch up the workflow, Tim does the backend first this time, so we will follow along with that.

### Updating the Model

First we will create a new serializer to deal with the specific data we want to change.

```python
class UpdateRoomSerializer(serializers.ModelSerializer):
    code = serializers.CharField(validators=[])
    
    class Meta:
        model = models.Room
        fields = ('guest_can_pause', 'votes_to_skip', 'code')
```

As Tim explains in the video, we need that first line because in our model, the code is flagged as unique. So the serializer will not work if we pass it a room code that already exists, because it is not unique. However, we need to be able to pass room codes for rooms that exists, or else we cannot update them. The first line allows us to do that.

Second, let's create the new view in api/views.py.

```python
class UpdateView(APIView):
    serializer_class = serializers.UpdateRoomSerializer
    
    def patch(self, request, format=None):
        if not self.request.session.exists(self.request.session.session_key):
            self.request.session.create()
        
        serializer = self.serializer_class(data=request.data)
        if serializer.is_valid():
            guest_can_pause = serializer.data.get('guest_can_pause')
            votes_to_skip = serializer.data.get('votes_to_skip')
            room_code = serializer.data.get('code')
            
            queryset = models.Room.objects.filter(code=room_code)
            
            if not queryset.exists():
                return Response({"msg":"Room not Found"}, status=status.HTTP_404_NOT_FOUND)
            
            room = queryset[0]
            user_id = self.request.session.session_key
            
            if room.host != user_id:
                return Response({"msg":"You are not the host"}, status=status.HTTP_403_FORBIDDEN)
            
            room.guest_can_pause = guest_can_pause
            room.votes_to_skip = votes_to_skip
            room.save(update_fields=['guest_can_pause', 'votes_to_skip'])
            
            return Response(serializers.RoomSerializer(room).data, status=status.HTTP_200_OK)
            
        return Response({'Bad Request': 'Invalid Data'}, status=status.HTTP_400_BAD_REQUEST)
```

### The Room Settings Page

Our room settings will be the same route as the room, but we ewill have logic to either show the settings component or the room component on a button press. First, lets add to the state to handle if we should show the settings or not. 

```javascript
const [state, setState] = useState({
    guestCanPause: false, 
    votesToSkip: 1,
    isHost: false,
    showSettings: false
});
```

This is what the whole state should like now. The new variable will default to false, and if the user clicks the settings button, we will change it to true.

Add a new function to update the state as well.

```javascript
function updateShowSettings(value){
    setState(prevState => ({ 
        ...prevState,
        showSettings: value,
    }));
}
```

Now we will make a function to render the settings button. Remember, we only want the host to be able to see this button, so we will make a separate function for it, and add logic to only show if the user is the host.

```javascript
function renderSettingsButton(){
    return (
        <Grid item xs={12}>
            <Button variant='outlined' color="primary" onClick={() => updateShowSettings(true)}>Settings</Button>
        </Grid>
    );
}
```

Then, inside the final return statement, add the following line of code wherever you want your button to appear. 

```javascript
{state.isHost ? renderSettingsButton() : null}
```

### UI For the Settings

For the actual settings UI, we will basically be taking the ui from the create room page, and modifying it slightly.

Because of this, we need to import CreateRoom.

```javascript
import CreateRoom from "./CreateRoom";
```

Our settings page will be the same as the create room page, with the addition of a button to go back to the room page.

```javascript
function renderSettings(){
    return (
        <Grid container spacing={1} align="center">
        <Grid item xs={12}>
            <CreateRoom 
                update={true} 
                votesToSkip={state.votesToSkip} 
                guestCanPause={state.guestCanPause} 
                roomCode={roomCode}
                updateCallback = {getRoomDetails}
            />
        </Grid>
        <Grid item xs={12}>
            <Button variant='outlined' color="secondary" onClick={() => updateShowSettings(false)}>Close</Button>
        </Grid>
    </Grid>
    );
}
```

We will be adding more props to the CreateRoom component, but we won't make them until next section, so for now I have ommited them. 

Finally, to be able to see the settings, we write an if statement to call the renderSettings() function when the showSettings state variable is true.

```javascript
if (state.showSettings){
    return renderSettings()
}
```

Now you should be able to click on the settings button and see the create room page pop up. Next section, we will fix the create room page to show us the settings if we want to.