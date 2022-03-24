## Django Codes Windows

_Creating Environment_
> Python -m env env

_Activating Environment_
> Env\Scripts\activate

_Creating Django Project_
> Python -m Django startproject projectname

_Creating Django Application like posts carts users_
> Python -m django start app app name

_Makemigrations_
> Python manage.py makemigrations

_Migrating_
> ( always try to migrate when you make changes to views.py models.py )
Python manage.py migrate

_Running the server_
> Python manage.py runserver

```
If any errors like module not found
Pip install that module name
```

## Django Codes Mac

_Creating Environment_
> Python3 -m env env

_Activating the Environment_
> Source env/bin/activate

_Install Django_
> Pip install Django

_Making migrations_
> Python3 manage.py makemigrations

_Migrating_
> Python3 manage.py migrate

_Running the server_
> Python3 manage.py runserver

_Create super User_
> Python3 manage.py createsuperuser

# DjangoRestFramework

### Generic views

```
Developed as a shortcut for common usage patterns.
    - Take common idioms and patterns found in view development and abstract them to quickly write common views of data without having to repeat it 

```

>  Example
```
from django.contrib.auth.models import User
from myapp.serializers import UserSerializer
from rest_framework import generics
from rest_framework.permissions import IsAdminUser

class UserList(generics.ListCreateAPIView):
    queryset = User.objects.all()
    serializer_class = UserSerializer
    permission_classes = [IsAdminUser]
```
### GenericAPIView 

* Extends REST framework’s APIView class.
* Used for adding commonly required behaviour for standard and detail views.
* It is built by combining GenericAPIView with one or more mixin classes

### Attributes 

> The following attributes control the basic view behaviour.

* **queryset** - The queryset that should be used for returning objects from this view. Typically, you must either set this attribute or override the `get_queryset()` method. If you are overriding a view method, it is important that you call `get_queryset()` instead of accessing this property directly, as queryset will get evaluated once, and those results will be cached for all subsequent requests.

* **serializer_class** - The serializer class that should be used for validating and deserializing input, and for serializing output. Typically, you must either set this attribute or override the `get_serializer_class()` method.

* **lookup_field** - The model field that should be used for performing object lookup of individual model instances. Defaults to `'pk'`. Note that when using hyperlinked APIs you'll need to ensure that both the API views and the serializer classes set the lookup fields if you need to use a custom value.

* **lookup_url_kwarg** - The URL keyword argument that should be used for object lookup. The `URL conf` should include a keyword argument corresponding to this value. If unset this defaults to using the same value as `lookup_field`.

### Pagination

> Attributes for controlling Pagination

* **pagination_class** - Pagination class should be passed when paginating with list results. The value will be the same as that of the default
`DEFAULT_PAGINATION_CLASS` setting.

[More Details about views](https://www.django-rest-framework.org/api-guide/generic-views/)

# Mixins

Mixin class provides the actions that are used to provide the basic view behavior.
Mixin classes provide action methods rather than defining the handleer methods like `.get()` and `post()` directly.
Allows for a more flexible composition of behavior.
- Imported from `rest_framework.mixins`

### CreateAPIView

Used for create-only endpoints.
Provides a `post` method handler.

**Extends:** `GenericAPIView`, `CreateModelMixin`

### ListAPIView

Used for read-only endpoints to represent a collection of model instances.
Provides a get method handler.

**Extends:** `GenericAPIView`, `ListModelMixin`

### UpdateAPIView

Used for update-only endpoints for a single model instance.
Provides put and patch method handlers.

Extends: `GenericAPIView`, `UpdateModelMixin`

[More about Mixins](https://www.django-rest-framework.org/api-guide/generic-views/#mixins)














