# What is it?
**Aluminum** is a binding utility for metal function arguments. 

Metal's API is efficient and spartan.<br>
It lacks some high level abstractions that could make it easier to work with, and this is what Aluminum tries to provide.

# What does it do?

**Aluminum** allows you to rapidly bind arguments to functions.<br>
It removes the need to provide attributes such as `[[id(...)]]` or `[[buffer(...)]]`.<br>
Since it is written in Swift, additions such as Generics and function overloading allows to provide an intuitive API.<br>
Unlike in Metal, wrong binding calls will result in exceptions with information about what went wrong.