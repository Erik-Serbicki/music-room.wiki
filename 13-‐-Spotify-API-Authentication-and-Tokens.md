Link: https://www.youtube.com/watch?v=rYDDWVuv-kI&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=13

GO WATCH THE VIDEO!!!

As remarked at the beginning of the video, this section is the most complex, with the most potential to get little things wrong. I will not be describing in detail the process of getting the Spotify API set up. I promise you, if you follow just this guide, you will get things wrong.

### Setting up Spotify API

Go to https://developer.spotify.com/dashboard/ and log in with your spotify account. Click create an app, and enter the required details. One note is for now, make the redirect uri the localhost with some extra stuff (https://localhost:8000/spotify/redirect). It is required to create the app, but we will be able to change it later. Check the boxes next to Web API and MAYBE Web SDK.

Once you have created the app, go to settings and sit there till we move on to the next step.

### Setting up the Server
Now let's do some setup on our web server. 

First, create a new Django app to deal handle interacting with spotify.

In the terminal navigate to where manage.py is.

```bash
python manage.py startapp spotify
```

Add credentials.py and urls.py to the folder.

To credentials.py add the fields we need for the api.

```python
CLIENT_ID = ""
CLIENT_SECRET = ""
REDIRECT_URI = "https://localhost:8000/spotify/redirect"
```

Paste in your own client id and secret from the settings page. The redirect uri will make sense later, essentially its just the url to redirect the user to after they have connected to spotify.

Like Tim says in the video, for sensitive information like this it is better to use environment variables, rather than in a file like this. However, he does not use them for the tutorial, so I will not either. If you are using this tutorial to build something for yourself, definetly look into environment variables instead. If you are following simply to learn, using the file is fine.

Lastly, make sure to add the new django app to the list of installed apps.

In music_controller/settings.py, go to the list of installed apps and add

```python
"spotify.apps.SpotifyConfig",
```

### The First View

Go to spotify/views.py. Here , we will create the first view to authenticate our application with spotify.

Import everything.

```python
from .credentials import REDIRECT_URI, CLIENT_ID, CLIENT_SECRET
from requests import Request, post
from rest_framework import status
from rest_framework.response import Response
from rest_framework.views import APIView
```

Create the view.

```python
class AuthURL(APIView):
    def get(self, request, format=None):
        pass
```

First, we will define the scopes. These are predefined (by Spotify) keywords that tell the api what users on our application are allowed to do.

```python
scopes = 'user-read-playback-state user-modify-playback-state user-read-currently-playing'
```

Next, we create a variable that the api view will return. This is the url that we want to go to to authenticate. THe reason we aren't going to the url right now is that we want the frontend to handle that part. So here, we just return the url, and then the frontend will grab it and go to it.

```python
class AuthURL(APIView):
    def get(self, request, format=None):
        scopes = 'user-read-playback-state user-modify-playback-state user-read-currently-playing'
        
        url = Request('GET', 'https://accounts.spotify.com/authorize', params={
            'scope': scopes,
            'response_type': 'code',
            'redirect_uri': REDIRECT_URI,
            'client_id': CLIENT_ID
        }).prepare().url
        
        return Response({'url': url}, status=status.HTTP_200_OK)
```

Add the url to urls.py.

```python
from django.urls import path
from . import views

urlpatterns = [
    path('get-auth-url', views.AuthURL.as_view())
]
```

Let's also add the spotify django app to the urls.py of the main project. For me, that is in music_controller/urls.py.

```python
path('spotify/', include('spotify.urls'))
```

Next, we create a callback function to send a request to get the access and refresh tokens.

```python
def spotify_callback(request, format=None):
    code = request.GET.get('code')
    error = request.GET.get('error')
    
    response = post('https://accounts.spotify.com/api/token', data={
        'grant_type':"authorization_code",
        'code':code,
        'redirect_uri':REDIRECT_URI,
        'client_id': CLIENT_ID,
        'client_secret': CLIENT_SECRET
    }).json()
    
    access_token = response.get('access_token')
    token_type = response.get('token_type')
    refresh_token = response.get('refresh_token')
    expires_in = response.get('expires_in')
    error = response.get('error')
```

Make sure this function is not in the AuthURL class.

Essentially, the AuthURL will autohrize our app and return a response in the form of a code, which we use here in this function to get the tokens.

### Model to Store the Tokens

Now, we need to store the tokens. But, we will need to store tokens for each user, and so we will create a model.

Navigate to spitify/models.py, and create a new model to store the access tokens.

```python
class SpotifyToken(models.Model):
    user = models.CharField(max_length=50, unique=True)
    created_at = models.DateTimeField(auto_now_add=True)
    refresh_token = models.CharField(max_length=150)
    access_token = models.CharField(max_length=150)
    expires_in = models.DateTimeField()
    token_type = models.CharField(max_length=50)
```

Since we have made changes to our models, we now need to make a migration.

```bash
python manage.py makemigrations
python manage.py migrate
```

### Saving the Tokens

Here Tim makes a new file in spotify/ called utils.py to store some functions in, instead of doing everything in views.py. You could also create a new file, or you could create all these functions in views.py if you wanted. I will go along with the video and create a new file, but it is up to you whether or not to follow along.

First, import the model we just made.

```python
from .models import SpotifyToken
```

Next, make a function to get a users tokens. We will use this to check if they already have tokens, and if they do, to retreive them so we can update them.

```python
def get_user_tokens(session_key):
    user_tokens = SpotifyToken.objects.filter(user=session_key)
    if user_tokens.exists() : return user_tokens[0]
    return None
```

If no user tokens exist, this function will return None. Otherwise, it will return the tokens.

Now, we can use that in a nother function to either update an existing entry in the database, or create a new one.

```python
from django.utils import timezone
from datetime import timedelta

def handle_user_tokens(session_key, access_token, token_type, expires_in, refresh_token):
    tokens = get_user_tokens(session_key)
    expires_in = timezone.now() + timedelta(seconds=expires_in)
    
    if tokens:
        tokens.access_token = access_token
        tokens.refresh_token = refresh_token
        tokens.expires_in = expires_in
        tokens.token_type = token_type
        tokens.save(update_fields=['access_token', 'refresh_token', 'expires_in', 'token_type'])
    else:
        tokens = SpotifyToken(user=session_key, access_token=access_token, refresh_token=refresh_token, token_type=token_type, expires_in=expires_in)
        tokens.save()
```

### Using utils.py

Back in views.py, import the function we just made.

```python
from .utils import handle_user_tokens
```

And finally, go back to def spotify_callback(), and let's finish up that function with help from handle_user_tokens().

```python
from django.shortcuts import redirect

if not request.session.exists(request.session.session_key):
        request.session.create()
    
handle_user_tokens(request.session.session_key, access_token, token_type, expires_in, refresh_token)

return redirect('frontend:')
```

### Connecting the Backend to the Frontend

Add the callback function to urls.py.

```python
path('redirect', views.spotify_callback),
```

To make our callback function actually redirect to the frontend, we need to go frontend/urls.py and add some code just above the urlpatterns.

```python
app_name = 'frontend'
```

And in urlpatterns, add a name to the root path.

```python
path('', views.index, name=""),
```


Here, we are letting Django know that these urls belong to the app 'frontend', so our redirect will take us here. Specifically, it will take us to the root page, because in the callback function, we didnt specify any url past the colon. 

### Finishing the Backend

Next, we have to write a few more utility functions for specific things. I will just add a code snippet of all the new functions. Definetly watch the video if you are confused about any of these functions.

```python
from .credentials import CLIENT_ID, CLIENT_SECRET
from requests import post

def is_spotify_authenticated(session_key):
    tokens = get_user_tokens(session_key)
    if tokens:
        expiry = tokens.expires_in
        if expiry <= timezone.now():
            refresh_spotify_token(session_key)
        return True
    return False

def refresh_spotify_token(session_key):
    refresh_token = get_user_tokens(session_key).refresh_token
    
    response = post("https://accounts.spotify.com/api/token", data={
        'grant_type':'refresh_token',
        'refresh_token':refresh_token,
        'client_id': CLIENT_ID,
        'client_secret':CLIENT_SECRET
    }).json()
    
    access_token = response.get('access_token')
    token_type = response.get('token_type')
    expires_in = response.get('expires_in')
    
    handle_user_tokens(session_key, access_token, token_type, expires_in, refresh_token)
```

Lastly, we need to make one more view to tell the frontend if we are authenticated. Right now the is_spotify_authenticated() function returns true or false, now we need to create a view that will send a response to the frontend.

```python
class IsAuthenticated(APIView):
    def get(self, request, format=None):
        is_authenticated = is_spotify_authenticated(self.request.session.session_key)
        return Response({'status': is_authenticated}, status=status.HTTP_200_OK)
```

Remember to import is_spotify_authenticated() from .utils.

Add the view to urls.py.

```python
path('is-authenticated', views.IsAuthenticated.as_view())
```

### Frontend

Go to Room.js, and here we will add a new state variable.

```javascript
spotifyAuthenticated: false,
```

Create a new function to authenticate with spotify when loading the page.

```javascript
function authenticateSpotify(){
    fetch('/spotify/is-authenticated').then((response) => response.json()).then((data) => {
        setState(prevState => ({
            ...prevState,
            spotifyAuthenticated: data.status,
        }));
        if (!data.status){
            fetch('/spotify/get-auth-url').then((response) => response.json()).then((data) => {
                window.location.replace(data.url);
            });
        }
    });
}
```

This will redirect the page to the spotify login page, once the user logs in and allows the site to access their spotify account, it will redirect back to the redirect uri we specified earlier.

We want to call this function after we have set the state in getRoomDetails().

```javascript
function getRoomDetails(){
    fetch(`/api/get-room?code=${roomCode}`).then((response)=>
        response.json()
    ).then((data) => {
        setState(prevState => ({ 
            ...prevState,
            votesToSkip: data.votes_to_skip,
            guestCanPause: data.guest_can_pause,
            isHost: data.is_host,
        }));

        // NEW CODE
        if (data.is_host){
            authenticateSpotify();
        }

    });
}
```