## Importing

Two methods of importing classes are discussed in the following.

**Method One**

To import a class found in another module, one can specify the module and import the class by doing the following:

`from <path_to_python_module> import <class_object_inside_the_module>`

So to import a class object in SpyDrNet, one can do the following:

`spydrnet.ir.**module** import **class**`

See [this line](https://github.com/byuccl/spydrnet/blob/2cfc33ae367771cd2f3a15f240ebd0ec76841b5f/spydrnet/ir/pin.py#L1) in the SpyDrNet repo for an example. This imports the Element class straight from the Element module found in the spydrnet/ir directory.

**Method Two**

On the other hand, one can also specify the directory in which the class is defined. Like this:

`from <path_to_directory> import <class_object_inside_a_module_in_the_directory>`

So in SpyDrNet it would be:

`spydrnet.ir import **class**`

See [this line](https://github.com/ganeshgore/spydrnet/blob/10c3d8c19e904eba6231b9787e085160db8ebe56/spydrnet/ir/pin.py#L1) for an example. This imports the Element class from the IR directory. The [*\_\_init\_\_.py*](https://github.com/byuccl/spydrnet/blob/master/spydrnet/ir/__init__.py) file in the directory makes this possible.

## What is the *\_\_init\_\_.py* file?

> “The *\_\_init\_\_.py* file lets the Python interpreter know that a directory contains code for a Python module...The role of the *\_\_init\_\_.py* file is similar to the *\_\_init\_\_* function in a Python class. The file is essentially the constructor of your package or directory without it being called such. It sets up how packages or functions will be imported into your other files.” Source: Career Karma

See [this article](https://careerkarma.com/blog/what-is-init-py/#:~:text=The%20__init__.py%20file%20lets%20the%20Python%20interpreter,code%20for%20a%20Python%20module.&text=The%20file%20essentially%20the%20constructor,imported%20into%20your%20other%20files) for the whole description.

Also, the [Python documentation](https://docs.python.org/3/tutorial/modules.html) says:

> "The import statement first tests whether the item is defined in the package; if not, it assumes it is a module and attempts to load it."

So when someone tries to import something from a directory, items defined (by the *\_\_init\_\_.py* file) take precedence over modules with the same name that may also be present in the directory. For example:

`from spydrnet.ir import Element`

will return the Element class, and not the *element.py* module itself.

## Importing with SpyDrNet's Extension System

With the new extension system, the [*\_\_init\_\_.py*](https://github.com/ganeshgore/spydrnet/blob/main/spydrnet/ir/__init__.py) file inside of the IR directory is used to handle extending the classes. When one imports a class using 

`from spydrnet.ir import **class**`

the imported class is the one made discoverable by the *\_\_init\_\_.py* file. But before it returns the class, the functions in *\_\_init\_\_.py* look for other available plugins to extend it. This is how we obtain the extended class. If one imports it using the first method, they will get the normal, unextended version straight from the module’s code. 

