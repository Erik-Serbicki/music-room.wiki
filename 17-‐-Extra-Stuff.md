# The End (maybe)

There it is! The end of Tim's awesome tutorial series. I hope that my changes in the Javascript React portion made sense, and you learned a bit about functional components.

Lastly, I might add some stuff to flesh it out a bit, but as this was intended to be a resource for people following the videos, I probably will not add much. The only extra thing I'll add is a default song component to display on the frontend while we haven't connected to Spotify.

## Default Song Component

There are many ways to go about this, the way I chose was to pass another prop to MusicPlayer and render a different card based on the value of that prop. First, in Room.js, the prop setup.

I added a new property to the state.

```javascript
spotifyConnected: false,
```

I updated the state in the getCurrentSong() function, in the fetch.then(). I updated the state if we get an ok response, and if we don't.

```javascript
if(!response.ok){
    setState(prevState => ({ 
        ...prevState,
        spotifyConnected: false,
    }));
    console.log(`${response.status}: ${response.statusText}`);
    clearTimeout(spotifyTimeout);
    return {}
}
else{
    setState(prevState => ({ 
        ...prevState,
        spotifyConnected: true,
    }));
    return response.json()
}
```

This way, regardless of the error on the backend side, if there is no song data, we display the other card.

Lastly, I passed this into the MusicPlayer component using a double spread operator.

```javascript
{...{ ...state.song, spotifyConnected: state.spotifyConnected }}
```

In the actual MusicPlayer.js, I changed the return statement.

```javascript
return(
    <div>
        {props.spotifyConnected ? renderMusicPlayerSong() : renderMusicPlayerNoSong()}
    </div>
);
```

renderMusicPlayerSong() is the excact same code I had in the return statment, I just copy and pasted it into a new function. renderMusicPlayerNoSong() can be anything you want, I made it pretty much the same, but without a picture, and a title and artist saying they werent found. It does not look great, but it gets the idea across, and you can experiment and make it look as you want.

If you want to copy my code, here is what I did.

```javascript
function renderMusicPlayerNoSong(){
return (
<Card >
    <Grid container spacing={3} align='center' >
        <Grid item xs={12}>
            <Typography component='h5' variant='h5'>No Song Found</Typography>
            <Typography color='textSecondary' variant='subtitle1'>No Artist Found</Typography>
            <div>
                <IconButton >
                    <PlayArrow />
                </IconButton>
                <IconButton >
                    <SkipNext /> 0/0
                </IconButton>
            </div>
        </Grid>
    </Grid>
    <LinearProgress variant="determinate" value={100} />
</Card>
)
}
```

Since the votes and votes required come from the backend, they won't show until we connect to Spotify. You could also change this if you want. One way could be when you pass the props to MusicPlayer in Room.js, you pass the votes to skip either from the state or state.song depending on if spotifyConnect is true. That way, you could display 0/votes_to_skip instead. I chose not to.

# The End (for real)