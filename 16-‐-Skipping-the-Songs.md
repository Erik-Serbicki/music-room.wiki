Link: https://www.youtube.com/watch?v=Lsq9oRZ2WiU&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=16

### View to Skip Songs

Go to spotify/views.py and makea new view to send a request to the API to skip a song.

```python
class SkipSong(APIView):
    def post(self, request, format=None):
        room_code = self.request.session.get('room_code')
        query = Room.objects.filter(code=room_code)
        
        if query.exists():
            room = query[0]
            
            if self.request.session.session_key == room.host:
                skip_song(room.host)
            else:
                pass    
            
            return Response({}, status=status.HTTP_200_OK)
        return Response({}, status=status.HTTP_404_NOT_FOUND)
```

Here we just check if the user is the host, and if they are, we automatically skip the song. We will add the voting system later.

Let's now go to utils.py and write that skip_song() function. Just like the play and pause functions, we just need to send a request to the specific endpoint at the spotify api.

```python
def skip_song(session_id):
    return execute_spotify_api_request(session_id, 'player/next', post_=True)
```

In this case, the endpoint we want is "player/next".

Create a url for it, and then go to the frontend. 

```python
path('skip', SkipSong.as_view())
```

### Making the Skip Button Work

Make a new function in MusicPlayer.js.

```javascript
function skipSong(){
    const requestOptions = {
        method: 'POST',
        headers: {'Content-Type':'application/json'}
    };
    fetch('/spotify/skip', requestOptions)
}
```

Add the onClick property to the skip button.

```javascript
<IconButton onClick={() => skipSong()}><SkipNext /></IconButton> //MAYBE CHANGE
```

We will use the arrow function later, once we implement the voting, but for now you can have it just return the skipSong() function.


### Tracking Votes

Now we will make a new model to track when users vote to skip a song. Go to spotify/models.py and make a new model.

```python
class Vote(models.Model):
    user = models.CharField(max_length=50, unique=True)
    created_at = models.DateTimeField(auto_now_add=True) 
    song_id = models.CharField(max_length=50)
    room = models.ForeignKey(Room, on_delete=models.CASCADE) # ForiegnKey = other model is passed, delete ANYTHING refrencing the room (all votes)
```

Lastly, we will add one more thing to the original room model, in api/models.py. 

```python
current_song = models.CharField(max_length=50, null=True)
```

This is to keep track of which song the votes are for, so we can clear them when the song gets skipped or ends on its own. We have to put the null=True because we already have rooms in the database, and they don't have a current_song, so we need to tell Django that setting surrent_song to null is ok.

Dont forget, we now need to make migrations and migrate, because we made changes to the model.

```bash
python manage.py makemigrations
python manage.py migrate
```

### Updating the current song

Since we added the current_song field to our Room model, let's write a function to track it. Fo to spoify/views.py, and add a new function to the Current Song class.

```python
from .models import Vote

def update_room_song(self, room, song_id):
    current_song = room.current_song
    
    if current_song != song_id:
        room.current_song = song_id
        room.save(update_fields=['current_song'])
        votes = Vote.objects.filter(room=room).delete()
```

Here we just check if the song has actually changed, and if it has we will update the field. Lastly, we delete all the votes for that room, because when the next song plays we want to reset the votes.

We can call that method at the end of the get() method in the same class. Just before the return, add

```python
self.update_room_song(room, song_id)
```

### Making the Votes Work

Here we just add new logic to the SkipSong class.

```python
class SkipSong(APIView):
    def post(self, request, format=None):
        room_code = self.request.session.get('room_code')
        query = Room.objects.filter(code=room_code)
        
        if query.exists():
            room = query[0]
            
            # NEW CODE
            votes = Vote.objects.filter(room=room, song_id=room.current_song)
            has_user_voted = Vote.objects.filter(user=self.request.session.session_key,room=room, song_id=room.current_song).exists()
            votes_needed = room.votes_to_skip
            
            if self.request.session.session_key == room.host or (len(votes) + 1 >= votes_needed and not has_user_voted): # NEW CODE
                votes.delete() # NEW CODE
                skip_song(room.host)
            else:
                # NEW CODE
                vote = Vote(user=self.request.session.session_key, room=room, song_id=room.current_song)
                vote.save()   
            
            return Response({}, status=status.HTTP_200_OK)
        return Response({}, status=status.HTTP_404_NOT_FOUND)
```

The extra stuff I added that Tim does not have in the video is just in the edge case that there are two votes needed. Before, with just Tim's code, if the room needed exactly two votes to skip, a non-host user could skip by pressing the skip button twice (because of the len(votes) + 1). Now, in that if statement, it also checks to see if the user has already voted.

Now, this case also has a bug, in that if the settings change to allow only one vote to skip, the user will not be able to skip at all, because since they already voted, the if statement will not work. You could add code to the room so that when the settings change, the backend looks to see if the votes already voted are the new number needed. 

The logic should work, but we want to actually be able to see the votes in the frontend.

### Seeing the Votes in the Frontend

First, we need a slight change to the CurrentSong class to reflect the votes.

```python
votes = len(Vote.objects.filter(room=room, song_id=song_id))
            
song = {
    'title': item.get('name'),
    'artist': artist_string,
    'duration': duration,
    'time': progress,
    'img_url': album_cover,
    'is_playing': is_playing,
    'votes':votes,
    'votes_required':room.votes_to_skip,
    'id': song_id
}
```

Just add the votes list, changs 'votes' in the song to be the length of that list, and add the votes required field.

Now, go to MusicPlayer.js, and lets display these parameters on the page.

```javascript
<IconButton onClick={skipSong}>
    <SkipNext /> {props.votes} / {props.votes_required}
</IconButton>
```

Here we just added plain text. You could make it smaller/beautify it more, but this is enough to get the point across. 
