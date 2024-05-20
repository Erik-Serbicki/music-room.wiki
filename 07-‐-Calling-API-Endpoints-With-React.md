Link: https://www.youtube.com/watch?v=H9rHrlNTpq8&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=7

If everything has gone smoothly, we should now have all the react components for our Create Room page working, and if we submit the form, the data will get sent correctly to the api endpoint. The next step is to actually create a new Room, using the data from the api endpoint.

### Creating the Room component

First, we will create a new Javscript component to be the Room page. In the components folder, create Room.js.

Write the usual import statement, and create a new functional component.

```javascript
import React from 'react'

export default function Room(){
    
}
```

Next, lets define the state for this page. Again, I use the useState() hook, and this time one new variable is added to the object to keep track of the Room's host.

```javascript
 const [state, setState] = useState({
        guestCanPause: true, 
        votesToSkip: 1,
        isHost: false
    });
```

The default values here do not matter, because we will be overriding them in every single case, as our website will only naviagte to the room if one has already been created. 

For now, let's also add a basic return with some paragraphs to display the state data.

```javascript
return (
        <div>
            <p>Votes: {state.votesToSkip}</p>
            <p>Guest can pause: {state.guestCanPause}</p>
            <p>Host: {state.isHost}</p>
        </div>
    );
```

Eventually we will change this, but for now we want to focus on how we get to this page, not what the actual contents are.

### How to get to the Room page

There are many different ways to handle this, but for this project we will be using the room code in the url. Most simlar websites like Jackbox.tv or GarticPhone, where one person hosts and many people can join these rooms, use a similar method, although most of the time code is used on a Join page url and not the room lobby. In our case, the room lobby url will include the unique code. 

Step 1 is to add a Route to the Home page. 

```javascript
import Room from "./Room";
```

And then add the Route object to the list in createBroswerRouter.

```javascript
{
    path: "/room/:roomCode",
    element: <Room />,
},
```

Here, the colon in the path string indicates a parameter that can change. These are called 'dynamic segments', and are passed automatically to the element in the form of 'params'. To access the params, in the Room.js file we need to use the useParams hook. 

```javascript
import { useParams } from 'react-router-dom';
```

After the useState hook, I put the useeParams hook.

```javascript
let { roomCode } = useParams();
```

useParams returns an object with key value pairs of all of the dynamic parameters from the url, so this will grab the string that goes with with the roomCode key, i.e. the room code. Let's display that on the screen for now.

```javascript
<h2>{roomCode}</h2>
```

Don't forget that before we can navigate here, we need to add the url into the urls.py in the frontend folder where we put /create and /join. 

```python
path('room/<str:roomCode>', views.index)
```

To view this, if you remember a room code you have already created you can go to room/roomCode, or if not, go to api/room first, and see the list of all the created rooms. You can copy paste a room code from there.

As of now, anything in the url will work as a room code, so we will need to add logic to make sure a room exists first. And, the printout of votes to skip etc. is still the default, so we need to send that data over as well.

### Sending the rest of the data

We will use a new api view to send the data, so go to views.py in the api folder and add a new class. This one will not be that complicated because the rooms are already created and stored by our other views, we just need to get the data.

```python
class GetRoom(APIView):
```

First we define our serializer, and then create a lookup that will be the room's code.

```python
serializer = serializers.RoomSerializer
lookup_url_kwarg = 'code'
```

Next, we create the get function.

```python
def get(self, request, format=None):
    code = request.GET.get(self.lookup_url_kwarg)
```

Here, the uppercase GET refers to an HTTP GET request, and the lowercase get looks for anything mathcing the argument in the url.

Next, we check if there is a code in the url, and if so, if that code is in our list of rooms.

```python
if code != None:
    room = models.Room.objects.filter(code=code)
```

If we find a Room with that room code, return the data and add if they are the host or not. If not, return an error. If no code is found, return a different error. The entire view should look like this:

```python
def get(self, request, format=None):
    code = request.GET.get(self.lookup_url_kwarg)
    if code != None:
        room = models.Room.objects.filter(code=code)
        if len(room) > 0:
            data = serializers.RoomSerializer(room[0]).data
            data['is_host'] = self.request.session.session_key == room[0].host
            return Response(data, status=status.HTTP_200_OK)
        return Response({'Room Not Found': "Invalid Room Code"}, status=status.HTTP_404_NOT_FOUND)
    return Response({"Bad Request":"No Room Input"}, status=status.HTTP_400_BAD_REQUEST)
```

Now, go to api/urls.py and add a path for the view we just created.

```python
path('get-room', views.GetRoom.as_view())
```

Now, if we navigate to api/get-room, we can check out a few things. First, if you just go to api/get-room, our 400 error page shows up because we did not specify a code. If we go to api/get-room?code=hello we get our 404 errror, because no room matches that code. If we replace hello with an actual room code, then we see the room details displayed. Now, we have to tell our javascript page to get the details from that endpoint.

To do this, let's add a function to Room.js. This function will send a fetch request to the endpoint, and then setState to update the data.

```javascript
function getRoomDetails(){
        fetch('/api/get-room' + '?code=' + roomCode).then((response)=>
            response.json()
        ).then((data) => {
            setState(prevState => ({ 
                ...prevState,
                votesToSkip: data.votes_to_skip,
                guestCanPause: data.guest_can_pause,
                isHost: data.is_host,
            }));
        });
    }
```

Don't forget to call the function.

```javascript
import { useEffect } from 'react';

useEffect(() => {
        getRoomDetails();
    }, []);
```

The useEffect hook is very useful in ways I will not get into here, but for now we need to use it so that our getRoomDetails() function only runs once. If we called it without the useEffect() hook the page would keep reloading as the state updates, which we don't need. We only need one fetch request to get the room details.

The page state should now successfully update, so if you go to room/code, the data now matches the room and is no longer the default values.

### Proper page navigation

Lastly for this section, we don't want to have to manually type in the url to go to the room, so let's make the create room page send us to the room once we have made it. Later we will make the room join page to let us join an already created room.


Add useNavigate hook, change console.log() to navigate to the right url.

```javascript
import { useNavigate } from "react-router-dom";

const navigate = useNavigate();

fetch("/api/create-room", requestOptions).then( 
            (response) => response.json()).then(
            (data) =>  navigate("/room/" + data.code))
```