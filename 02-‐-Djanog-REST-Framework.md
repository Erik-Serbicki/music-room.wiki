Link: https://www.youtube.com/watch?v=uhSmgR1hEwg&list=PLzMcBGfZo4-kCLWnGmK0jUBmGLaJxvi4j&index=2 

### Creating Our First Model

Django's models allow us to store data in a database using Python, instead of an external database. Now, we could connect to a MySQL database or something and sort data in there instead, and if you are comfortable to do that go right ahead. We will focus on Django for this tutorial.

The first model we make will be a Room model, to hold the data we want associated with each room.

Go to the models.py in the api folder, and create a Room class.

```python
class Room(models.Model):
    code = models.CharField(max_length=4, default="", unique=True)
    host = models.CharField(max_length=50, unique=True)
    guest_can_pause = models.BooleanField(null=False, default=False)
    votes_to_skip = models.IntegerField(null=False, default=1)
    created_at = models.DateTimeField(auto_now_add=True)
```

Models in Django are represented by classes. We can give each class attributes and methods, and build out our model.

These are the attributes we will use, although you could add your own or omit ones you don't like. The max lengths of things don't matter too much, I chose 4 for my code while in the video Tim chooses 8. The host will be a generated key that we will get into in a later tutorial.

In general, we want to have most of the code logic in our models, and have our views be relatively sparse. For this project it won't matter a whole bunch, but keep that in mind if your own project is more complex. 

Next, we create a function to generate a random code each time a room is created

First, add these imports

```python
import random 
import string
```

The function will first generate a random list of ASCII characters, then query all the open rooms to see if the codeis in use. If it is, we generate another one and repeat. If not, we've got our code!

```python
# Generate a code, check if it exists already, reapeat
def generate_unique_code():
    # Define the length of the code
    length = 4
    
    # Until we find a unique code, keep generating new ones
    while True:
        # Generate a string of all uppercase letter, choose 4 random ones, and join them into a single string
        code = ''.join(random.choices(string.ascii_uppercase, k=length))
        
        # Get a list of all rooms with a code equal to the generated code. If there are none, BOOM unique code
        if Room.objects.filter(code=code).count() == 0:
            return code
```

In the video, Tim adds a break to the if statement, and returns outside the while loop, I prefer this way.

Since we have changed our model, we need to makemigrations and migrate again.

```bash
python manage.py makemigrations 
python manage.py migrate
```

Make sure you are in the root directory for this. Now, go back to the code attribute, and change default to read `default=generate_unique_code`. Do not add the parentheses. We have to migrate first to actually create the Room model, because we use it in generate_unique_code(). If we tried to change the attribute before migrating, we would get a 'Room is undefined" error. So now just makemigrations and migrate one more time. Tim doesn't do this until a bit later, but I decided to do it now while we are here in the models.py.

Now is a good time to commit to git. In general, it is a good idea to commit every time you make a feature change at least. I won't take the time in the future to remind you, but committing often is good practice. If you think you might break the server, you can make a branch and commit to there. Since I am the only one working on my project, I will commit to the main branch only, but it really is good practice to not do that.

To commit a specific file:

```bash
git add api/models.py
```
And then you could commit as normal. In this case, I recommend -A instead of the file name, because the migrations will have changed as well. BUT if you only change a single file, or a couple files, commit them one by one by filename. Again, for a project this small and working on your own it doesn't matter a whole lot, but it is best practice.

### Creating an API View
First, we need to create a serializer. We will create more than one, but essentially a serializer is a way to translate between JSON data (the type we would get from an HTTP POST request) and the Python code that our model can use.

Start by creating a new file in api called serializers.py. In here, we will create the serializer for the Room model.

```python
from rest_framework import serializers
from . import models

class RoomSerializer(serializers.ModelSerializer):
    class Meta:
        model = models.Room
        fields = ('id', 'code', 'host', 'guest_can_pause', 'votes_to_skip', 'created_at')
```

Here we create the class that will serialize the Room data, we specify what model we want it to use, and what the fields are. Notice the fields are the same as what we created in the model, except we add the 'id' field. This will be auto populated as rooms are created. Since we inherited from the serializers.ModelSerializer class, no further code is required to do what we want, the parent class provides most of the functionality. 

Next, we will create the endpoint api view to display the data. Eventually, these pages won't be visible in the final product, but for now they will be used to not only move data back and forth, but to visualize it at well.

In views.py, create the RoomView class, which will inherit from the CreateAPIView class. Just like with the serilizer, we don't need to add that much functionality, because most of it is in the CreateAPIView class we inherit from. IF you want to see more about what all of these classes do, check out the Django documentation.

We do need to define a queryset (what we want to return), which will just be all of the fields we made for the model, and a serializer to convert from JSON format to python code.

```python
from django.shortcuts import render
from rest_framework import generics
from . import serializers, models

# Create your views here.
class RoomView(generics.CreateAPIView):
    queryset = models.Room.objects.all()
    serializer_class = serializers.RoomSerializer
```

We also need to change the endpoints in urls.py.

```python
urlpatterns = [
    path('room', views.RoomView.as_view())
]
```

Now, if we navigate to api/create_room/ we will see the new APIView. The .as_view() is there because right now we want to see the view in the webpage.

To see our code in action, fill in all the fields, and click POST. You will see the space above the input fields update, and return the JSON of the data you just put in. You can make just one room, or change the host and code, and make multiple.

Now, go back to views.py and change CreateAPIView to ListAPIView. This class will let you view all of the rooms created, but not allow to create new ones.