# **Welcome to first full-stack application wiki!**

Hey folks! Here I'm gonna share the step by step on building my 1st full-stack application deployment using React and Django with the help of [bradtraversy](https://github.com/bradtraversy) based on his youtube channel.

# [Full-Stack React & Django - Basic REST API](https://www.youtube.com/watch?v=Uyei2iDA4Hs&t=216s) 
## 1. Initial setup

After installing Django and its requirements, access your project folder with command the line prompt and type: 
> `pipenv shell`
 
> `pipenv install django djangorestframework django-rest-knox`
 
> `django-admin startproject leadmanager`

Open the files that have been created in your project using your preferenced editor framework and take a look on it :)

Now you can generate Django App named as leads: 
* Access leadmanager folder through the prompt command line and type the following to create leads folder:
> `python manage.py startapp leads`

Open **settings.py** within leadmanager folder and include in **INSTALLED_APPS** list your application name and rest framework reference, then save it!

> INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    **'leads'**,
    **'rest_framework'**
]

Let's go to leads folder and create our models in models.py (classes and its attributes):

* Run bellow command to create those models in the database (leads\migrations\0001_initial.py) : 
> `python manage.py makemigrations leads`

> `python manage.py migrate`

Now that our database is configured we can start the steps to create our API.

## 2. Create API ([api-guide/serializers](https://www.django-rest-framework.org/api-guide/serializers/))
With the rest framework, let's create the *serializer* which allows complex data such as querysets and model instances to be converted to native Python datatypes that can then be easily rendered into JSON, XML or other content types.

* Create within leads folder the file serializers.py to import serializers package and Lead class, as well as create the LeadSerializer class
> `from rest_framework import serializers`

> `from leads.models import Lead`

> `class LeadSerializer (serializers.ModelSerializer): (...)`

* Create within leads folder the file api.py and import the following:
> `from leads.models import Lead`
> `from rest_framework import viewsets, permissions`
> `from .serializers import LeadSerializer`

* Still in api.py, create the viewset ([api-guide/viewsets](https://www.django-rest-framework.org/api-guide/viewsets/)) which allows the creation of a full API able to create, delete or view without the need to specify the explicit method. My VS Code was not identifying Lead.objects.all(); to solve that, I have created in Lead class defined on models.py file the attribute objects as:
> `objects = models.Manager()` 

## 3. Create URLs
Goes to urls.py, adjust import classes to also bring include from django.urls and modify the urlpatterns:
> `urlpatterns = [
    path('', include('leads.urls')),
]` 

Now we can include in the leads folder the file with URLs (urls.py)
> `from rest_framework import routers`

> `from .api import LeadViewSet`

> `router = routers.DefaultRouter()`

> `router.register('api/leads', LeadViewSet, 'leads')`

> `urlpatterns = router.urls` 

Save and test it by running the local server with the following command line:
> `python manage.py runserver`

You can use [postman](https://www.postman.com/downloads/) to make your request for tests.  Open postman and run a get request to your running server URL.
The get request will return just an empty array because we don't have yet any leads.

Next, let's test the post request to create a lead using the same URL. 
> Header:
![](https://github.com/sielerod/1stFullstackApp/blob/master/print_post1.PNG)

> Test post method:
![](https://github.com/sielerod/1stFullstackApp/blob/master/print_post2.PNG)

> Test delete method:
![](https://github.com/sielerod/1stFullstackApp/blob/master/print_post3_delete.PNG)