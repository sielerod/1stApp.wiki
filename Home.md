**Welcome to first full-stack application wiki!**

Hey folks! Here I'm gonna share the step by step on building my 1st full-stack application deployment using React and Django with the help of [bradtraversy](https://github.com/bradtraversy) based on his youtube channel.

1. [Full-Stack React & Django - Basic REST API](https://www.youtube.com/watch?v=Uyei2iDA4Hs&t=216s) 
* After installing Django & its requirements, inside the folder of your project, open command the line prompt and type: 
> `pipenv shell`
 
> `pipenv install django djangorestframework django-rest-knox`
 
> `django-admin startproject leadmanager`

* Open the files that have been created in your project using your preferenced editor framework :)
* Generate Django App named as leads. For that... access leadmanager folder thought prompt command line and type the following to create leads folder:
> `python manage.py startapp leads`
* Open **settings.py** within leadmanager folder and include in INSTALLED_APPS list your application name (in this case... leads) and rest framework reference then save it!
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

* Let's go to leads folder and create our models in models.py (classes and its attributes)

* Run bellow command to create those models in the database (leads\migrations\0001_initial.py) : 
> `python manage.py makemigrations leads`

> `python manage.py migrate`
* 
