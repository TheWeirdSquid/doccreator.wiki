# Web Server Path
This tool is used to generate documentation sections for web server paths.

- [Import](#import)
- [Section](#section)
- [Helper Methods](#helper-methods)
  - [HTTPMethod](#httpmethod-enum)
  - [HTTPPath](#httppath)
  - [Parameter](#parameter)
  - [Parameters](#parameters)

## Import
```python
from doccreator.webserver.path import *
```

## Section
The section object is the main class that contains all the information about the section of the documentation, as well as the main load, save, and render methods.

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

>>> str(HTTPPath('/teams'))
'"/teams" via GET'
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

### Parameter
The `Parameter` class represents a parameter that a path will take, whether it's a query parameter or a request parameter. For an object representing all the parameters a path will take, see [Parameters](#parameters)

The `Parameter` class has the following settable internal properties:
```python
class Parameter:
    name: str
    value_type: str
    required: bool
    default: str
    description: str
```

The initialization method's arguments are the same as its internal properties, but they're all optional. Full syntax:
```python
Parameter(name, value_type, required, default, description)
```

A list of each argument's default is below.

| Name | Default Value |
|---|---|
| `name` | `''` |
| `value_type` | `'null'` |
| `required` | `False` |
| `default` | `None` |
| `description` | `None` |

The `Parameter` object has a custom `repr()` value, as shown below:
```python
>>> Parameter('test', 'bool', False)
<Parameter: test>
```

The `Parameter` object has a custom `str()` value which changes depending on whether or not the `required` property is `True`:
```python
>>> str(Parameter('test', 'bool', False))
'optional parameter "test"'

>>> str(Parameter('test', 'bool', True))
'required parameter "test"'
```

The `obj` property of a Parameter object is a JSON dumpable representation of the data stored in the class. The `default` field will only appear if `required` is set to `False`, and the `description` field will only appear if the description is set.
```python
>>> Parameter('test', 'bool', False, True).obj
{'name': 'test', 'value_type': 'bool', 'required': False, 'default': True}

>>> Parameter('test', 'bool', True, True).obj
{'name': 'test', 'value_type': 'bool', 'required': True}

>>> Parameter('test', 'bool', False, True, "A test parameter for use in the documentation.").obj
{'name': 'test', 'value_type': 'bool', 'required': False, 'default': True, 'description': 'A test parameter for use in the documentation.'}
```

The `load()` class method can be used to get a Parameter object from the output of the `obj` property.

```python
>>> data = {'name': 'test', 'value_type': 'bool', 'required': True}
>>> Parameter.load(data)
<Parameter: test>
```

### Parameters
The `Parameters` class represents a list of parameters, as well as having a `notes` property that can be used to store extra information about a parameter set. This class contains many convenience features.

The `Parameters` class contains the following internal properties:
```python
class Parameters:
    parameters: list[Parameter]
    notes: str
```

Initialization takes two arguments: `parameters` and `notes`. Both of these are optional. If not set, `parameters` is set to an empty list, and `notes` is set to `None`. `parameters` must be a list of `Parameter` objects, while `notes` must be a string

When initializing a `Parameters` object with only one `Parameter` object, you can simply set `parameters` to the single object rather than a list with only one entry. This is a convenience feature and is optional.
```python
>>> param = Parameter('test')

>>> Parameters([param]) # "technically correct" way
<Parameters: [<Parameter: test>]>

>>> Parameters(param) # convenient way
<Parameters: [<Parameter: test>]>
```

`Parameters` objects have custom `repr()` and `str()` values that allow for a better visualization of the parameters contained in the object.
```python
>>> Parameters([Parameter('test1'), Parameter('test2')])
<Parameters: [<Parameter: test1>, <Parameter: test2>]>

>>> Parameters([Parameter('test1'), Parameter('test2')], "Test parameters.")
<Parameters: [<Parameter: test1>, <Parameter: test2>, notes: "Test parameters."]>

>>> str(Parameters([Parameter('test1'), Parameter('test2')]))
'[<Parameter: test1>, <Parameter: test2>]'

>>> str(Parameters([Parameter('test1'), Parameter('test2')], "Test parameters."))
'[<Parameter: test1>, <Parameter: test2>, notes: "Test parameters."]'
```

`Parameters` objects can be accessed like arrays. Using array accessors on the object itself is a shortcut for the `parameters` property. This works for both getting and setting, but not for the `del` keyword.

```python
>>> a = Parameters(Parameter('test'))
<Parameters: [<Parameter: test>]>

>>> a.parameters[0]
<Parameter: test>

>>> a[0]
<Parameter: test>
```

You can get the number of parameters in a `Parameters` object by using the `len()` function.
```python
>>> a = Parameters(Parameter('test'))
<Parameters: [<Parameter: test>]>

>>> len(a)
1
```

`Parameters` objects are iterable. Iterating over the `Parameters` object itself is a shortcut for iterating over the `parameters` property.
```python
params = Parameters([
    Parameter('test1'),
    Parameter('test2'),
    Parameter('test3')
])

for param in params:
    print(param)
```
Output:
```
optional parameter "test1"
optional parameter "test2"
optional parameter "test3"
```

You can add multiple `Parameter` objects after initialization by using the `add(*params)` function.

The `obj` property contains a JSON dumpable representation of the data in the class. The `notes` field will not appear unless `notes` is set.
```python
>>> Parameters([Parameter('test1'), Parameter('test2')]).obj
{'parameters': [{'name': 'test1', 'value_type': 'null', 'required': False, 'default': None}, {'name': 'test2', 'value_type': 'null', 'required': False, 'default': None}]}

>>> Parameters([Parameter('test1'), Parameter('test2')], "Test parameters.").obj
{'parameters': [{'name': 'test1', 'value_type': 'null', 'required': False, 'default': None}, {'name': 'test2', 'value_type': 'null', 'required': False, 'default': None}], 'notes': 'Test parameters.'}
```

The `load()` class method allows you to get a `Parameters` object from the output of `obj`.