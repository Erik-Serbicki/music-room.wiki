Link: https://www.youtube.com/watch?v=ZP8ZMlKjT4o&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=9

### Styling

Right now, our Home page is a single paragraph. Let's change that. We could add a sperate component like we did for Create, Join, and Room, but do do something different, let's create a function instead.

This function is going to be inside the HomePage, and we will call it in our browser router.

```javascript
import { Button, Grid, Typography, ButtonGroup} from "@mui/material";

function renderHomeScreen(){
    return (
        <Grid container spacing={3} align="center">
            <Grid item xs={12}>
                <Typography variant="h2" component="h2">
                    Listen Together
                </Typography>
            </Grid>
            <Grid item xs={12}>
                <ButtonGroup disableElevation variant="outlined" color="primary">
                    <Button color="primary" to="/create" component={ Link }>
                        Create a Room
                    </Button>
                    <Button color="secondary" to="/join" component={ Link }>
                        Join a Room
                    </Button>
                </ButtonGroup>
            </Grid>
        </Grid>
    );
}
```

Finally, replace the element for the home page in the browser router.

```javascript
element: renderHomeScreen(),
```

### Redirects

If a session has already connected to a room, then if that user leaves the webpage and comes back, we want to send them to the room instead of the home page. We will make a new endpoint to check this, and then add a function to our home page to connect to the endpoint.

First, in api/views.py, lets add a new endpoint.

```python
from django.http import JsonResponse

class UserInRoom(APIView):
    def get(self, request, format=None):
        if not self.request.session.exists(self.request.session.session_key):
            self.request.session.create()
            
        data = {
            'code': self.request.session.get('room_code')
        }
        
        return JsonResponse(data, status=status.HTTP_200_OK)
```

Don't forget to add a url for the view.

```python
path('user-in-room', views.UserInRoom.as_view())
```

Now we can add the logic on how to handle and use this new endpoint in the frontend.

In the version of React I am using, my logic looks a bit different from Tim's. The createBrowserRouter comes with a 'loader' property that can specify data to load before rendering. We can also use the 'redirect' method from react router to redirect INSIDE loaders and actions only. Don't try to use redirect in a regular function, use useNavigate instead.

In the loader, we can specify an async function, use fetch() to connect to the api endpoint, and then wither render the home screen or redirect if the code is null or not.

```javascript
loader: async () => {
    const code = await fetch('/api/user-in-room').then((response) => response.json().then((data) => data.code));
    return code ? (redirect(`/room/${code}`)) : renderHomeScreen();
}
```

We don't need to use any hooks for this, we can stick to the basic loader actions. What should happen, with the async and await, is the regular element should render while our code is fetching the data, and then once the data is fetched we return something from the loader. In this case, one of the things we return is a redirect, but it could be some other data we want to use on the page.