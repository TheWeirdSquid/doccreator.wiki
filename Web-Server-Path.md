# Web Server Path
This tool is used to generate documentation sections for web server paths.

## Import
```python
from doccreator.webserver.path import *
```

## Section
The section object is the main class that contains all the information about the section of the documentation, as well as the main load, save, and render methods.

```python
Section(
  title: str = 'Untitled Section',
  
)
```

## Helper Methods

### HTTPMethod (Enum)

This enum is used for setting the method of anything where a HTTP method is applicable. The two applicable values are `HTTPMethod.GET` and `HTTPMethod.POST`.

```python
>>> HTTPMethod.GET
<HTTPMethod.GET: 'GET'>

>>> HTTPMethod.POST
<HTTPMethod.POST: 'POST'>
```

When converted to a string using `str()`, the result is either `'GET'` or `'POST'`. 

```python
>>> str(HTTPMethod.POST)
'POST'
```

The `obj` property can be used to get a JSON dumpable version of the num. Its value is either `'GET'` or `'POST'`.

```python
>>> HTTPMethod.GET.obj
'GET'
```

The class method `load(obj)` can be used to turn the value of the `obj` property back into the enum object.

```python
>>> HTTPMethod.load('GET')
<HTTPMethod.GET: 'GET'>
```

### HTTPPath
The `HTTPPath` class represents an open path for a web server. It has two properties: `url`, which is a string that represents the url path on the server, not including the hostname or ports, and `method`, which is an HTTPMethod object representing whether the connection should be `GET` or `POST`.

```python
class HTTPPath:
    url: str
    method: HTTPMethod
```

The initialization function takes one required argument and one optional argument. These arguments directly correlate to the internal properties.

```python
>>> HTTPPath('/test')
<HTTPPath: "/test" via GET>

>>> HTTPPath('/test', HTTPMethod.POST)
<HTTPPath: "/test" via POST>
```

You can also pass `'GET'` or `'POST'` instead of an HTTPMethod object for convenience. It will be internally turned into an HTTPMethod object.

```python
>>> path = HTTPPath('/test', 'POST')
<HTTPPath: "/test" via POST>

>>> path.method
<HTTPMethod.POST: 'POST'>
```

HTTPPath has a custom `str()` and `repr()` value, as seen below:
```python
>>> HTTPPath('/test')
<HTTPPath: "/test" via GET>

>>> str(HTTPPath('/test'))
'<HTTPPath: "/test" via GET>'
```

HTTPPath's `obj` property can be used to access the data stored in the class in a JSON dumpable way. The output of this is shown below:
```python
>>> HTTPPath('/test', 'POST').obj
{'url': '/test', 'method': 'POST'}
```

You can turn the output of the `obj` property back into an HTTPPath object by using the `load()` class method:
```python
>>> data = {'url': '/test', 'method': 'GET'}
>>> HTTPPath.load(data)
<HTTPPath: "/test" via GET>
```
