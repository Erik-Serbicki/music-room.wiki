Link: https://www.youtube.com/watch?v=R-22NeS-P2c&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=14

### Get Song Information

We will create a new view to get the information of the currently playing song, but first lets make a utils function to request information generally from spotify.

First, add a variable that will be the root point for accessing the Spotify api at the top of utils.py, and add 'put' and 'get' to the requests import.

```python
from requests import post, put, get

BASE_URL = 'https://api.spotify.com/v1/me/'
```

Next, the function to send requests.

```python
def execute_spotify_api_request(session_key, endpoint, post_=False, put_=False):
    tokens = get_user_tokens(session_key)
    headers = {'Content-Type':'application/json', 'Authorization': f'Bearer {tokens.access_token}'}
    
    if post_: 
        post(BASE_URL + endpoint, headers=headers)
    
    if put_:
        put(BASE_URL + endpoint, headers=headers)
        
    response = get(BASE_URL + endpoint, {}, headers=headers)
    
    try:
        return response.json()
    except:
        return {'Error':response.status_code}
```

Set up the view to handle getting the current song information.

```python
class CurrentSong(APIView):
    def get(self, request, format=None):
        room_code = self.request.session.get('room_code')
        room = Room.objects.filter(code=room_code)
        if room.exists():
            room = room[0]
            host = room.host
            endpoint = 'player/currently-playing'
            response = execute_spotify_api_request(host, endpoint)
            return Response(response, status=status.HTTP_200_OK)
        return Response({'Error':'Room Does Not Exist'}, status=status.HTTP_404_NOT_FOUND)
```

For now let's print out the response so we can see what we are dealing with.

Don't forget to add this view to urls.py.

At this point you can test the website by playing a song on spotify, opening a room on the website, then navigating to /spotify/current-song. This page should give you a json of all the information in the response.

### Parsing Through the API Response

Now that we are able to get a response from the Spotify API, we have to figure out what information we want in the frontend.

You can also go to the documentation to see what keys are important.

This is the updated CurrentSong view.

```python
class CurrentSong(APIView):
    def get(self, request, format=None):
        room_code = self.request.session.get('room_code')
        room = Room.objects.filter(code=room_code)
        if room.exists():
            room = room[0]
            host = room.host
            endpoint = 'player/currently-playing'
            response = execute_spotify_api_request(host, endpoint)
            
            if 'error' in response or 'item' not in response:
                return Response({}, status=status.HTTP_204_NO_CONTENT)

            item = response.get('item')
            duration = item.get('duration_ms')
            progress = response.get('progress_ms')
            album_cover = item.get('album').get('images')[0].get('url')
            is_playing = response.get('is_playing')
            song_id = item.get('id')
            
            # Deal with edge case of multiple artists
            artist_string = ''
            for i, artist in enumerate(item.get('artists')):
                if i > 0:
                    artist_string += ', '
                name =artist.get('name')
                artist_string += name
            
            song = {
                'title': item.get('name'),
                'artist': artist_string,
                'duration': duration,
                'time': progress,
                'img_url': album_cover,
                'is_playing': is_playing,
                'votes':0,
                'id': song_id
            }
            
            return Response(song, status=status.HTTP_200_OK)
        
        return Response({'Error':'Room Does Not Exist'}, status=status.HTTP_404_NOT_FOUND)
```

### Displaying the Information on the Frontend

All of the information that we return in that response will be stored in the state of our Room page.

```javascript
const [state, setState] = useState({
    guestCanPause: false, 
    votesToSkip: 1,
    isHost: false,
    showSettings: false,
    spotifyAuthenticated: false,
    song: {}, // NEW CODE
});
```

Also, you can choose to delete or keep the votes/host/pause printout. You could display those nicely somewhere on the page, or just get rid of them entirely. For now, I will delete them, but might bring at least the votes to skip back at the end. Since this is part of the state, it is really easy to display it in a componenet whenever we want to. We have done the hard work of setting it up, no we can do the fun part of making the website look pretty.

Let's make a function to return the json data.

```javascript
function getCurrentSong(){
    fetch('/spotify/current-song').then((response) => {
        response.ok ? response.json : {}
    }).then((data) => {
        setState(prevState => ({ 
            ...prevState,
            song: data,
        }));
        console.log(data); // To print out if we want to debug
    });
}
```

Instead of using componentDidMount(), we will put our polling code in the useEffect() function. In addition, what I read said to use setTimeout() intstead of setInterval(), but I beleive that it doesn't matter a whole lot for a project of this scale.

Basically, setInterval() will call a function repeatedly, every specified length of time, while setTimeout() will call a function once, after the length of time. So what we do here is setTimeout() for a second, and then immediatly clear it, so that it runs again.

It does basically the same thing, but we have more control over when to stop the polling.

I actually put this into the getCurrentSong() function, because then we can choose to stop the timeout if we don't get any resposne from the server, or if the response is bad, etc. 

```javascript
 let spotifyTimeout = setTimeout(getCurrentSong, 1000);

function getCurrentSong(){
    fetch('/spotify/current-song').then((response) => {
        if(!response.ok){
            clearTimeout(spotifyTimeout);
            return {};
        }
        else{
            return response.json();
        }
    }).then((data) => {
        setState(prevState => ({ 
            ...prevState,
            song: data,
        }));
        if (data == {}){
            clearTimeout(spotifyTimeout);
        }
    });
    
}
```

### MediaPlayer Component

We will now make a new component for our media player. Go into the components folder and make a new js file and call it MusicPlayer.js.

First, all the imports.

```javascript
import React from 'react';
import { Grid, Typography, Card, Iconbutton, LinearProgress} from "@mui/material";
import { PlayArrow, SkipNext, Pause} from "@mui/icons-material";
```

The media player function will just return all of the components in a nice layout. I nthe next section we will add functionality to it.

```javascript
export default function MusicPlayer(props){

    let songProgress = (props.time / props.duration) * 100

    return(
        <Card>
            <Grid container spacing={2} align='center'>
                <Grid item xs={4}>
                    <img src={props.img_url} height="100%" width="100%"/>
                </Grid>
                <Grid item xs={8}>
                    <Typography component='h5' variant='h5'>{props.title}</Typography>
                    <Typography color='textSecondary' variant='subtitle1'>{props.artist}</Typography>
                    <div>
                        <IconButton>{props.is_playing ? <Pause /> : <PlayArrow />}</IconButton>
                        <IconButton><SkipNext /></IconButton>
                    </div>
                </Grid>
            </Grid>
            <LinearProgress variant="determinate" value={songProgress} />
        </Card>
    );
}
```

To see this component on screen, we need to add it to Room.js.

```javascript
import MusicPlayer from "./MusicPlayer";
```

Then, just put the component in the return statement wherever you want the music player to appear. I put it in between the title and the buttons.

```javascript
<MusicPlayer {...state.song}/>
```

Here, we use the spread operater to send each part of the object separately so that we can use them as props in MusicPlayer.