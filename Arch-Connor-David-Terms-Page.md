# Arch Connor David Terms Page
## Arch
### Computer Network, Parallel/Distributed computing
* Computer Network - Connected with Routers, Modems, Switches, and End Devices.
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRpS8p-bTALlpw9JzbB_XHo3IwtDemAPkAeQw&usqp=CAU)
* Parallel Computing - Solving algorithms using smaller computations/processes running at the same time.
* Distributed Computing - Computers over different networks communicating in order to efficiently use processing power.

### Protocol, TCP/IP, HTML, GET, POST
* TCP/IP - Transmission Control Protocol, handling transportation of data across networks, often creating an established connection between a client and server or client and client. Internet Protocol, handling the source and destination of information across the internet.
* HTML - HyperText Markup Language, displaying information found in the internet in a human readable format, like text and images.
* GET - Grabbing information from somewhere.
* POST - Sending information somewhere.

### Web API, REST, FETCH, Async, Request, Response
* Web API - Application Programming Interface, a framework or concept that provides REST functionalities across the web, supported by many programming languages.
* REST - Representational state transfer, the transferal of data across HTTP using a client/server model.
* FETCH - Getting data from somewhere.
* Async - Retrieving data without requiring a website refresh or reload.
* Request - Asking for data.
* Response - The data received after a request.

### Blueprints
```
from flask import Blueprint, render_template, abort
from jinja2 import TemplateNotFound

simple_page = Blueprint('simple_page', __name__,
                        template_folder='templates')

@simple_page.route('/', defaults={'page': 'index'})
@simple_page.route('/<page>')
def show(page):
    try:
        return render_template(f'pages/{page}.html')
    except TemplateNotFound:
        abort(404)
```

```
from flask import Flask
from yourapplication.simple_page import simple_page

app = Flask(__name__)
app.register_blueprint(simple_page)
```
Code blocks taken from here: [https://flask.palletsprojects.com/en/2.0.x/blueprints/](https://flask.palletsprojects.com/en/2.0.x/blueprints/)
* Blueprints - Similar to an abstract code block. It can be used to call a registered blueprint that renders an HTML page from outside main.py, allowing the sorting of @app.routes in main.py to become easier. There might be other uses or functionalities, but this one applies to our project the most.

### OOP, Class, Attribute, Method, Object
* OOP - Object Oriented Programming, using Classes and Objects in order to... create code. Probably multiple Classes and multiple Objects calling the methods inside of those Classes can be considered OOP. Object Oriented Programming makes the code much easier to read and much easier to work with, as the data is sorted into relevant or similar Classes and easily readable when Objects call them.
* Class - A container that holds attributes and methods. It doesn't run on it's own and requires an Object to be instantiated of the same Class type, and only then can code be ran through using the Object to call one of it's methods.
* Attribute - Uh, variables. Anything else?
* Method - Otherwise known as Functions or Procedures. Contains actual logic and code, but it doesn't run by itself. If it's a standalone method, it needs to be called in order to run. If it's part of a Class, it requires an Object to first be instantiated by the corresponding Class type, then the Object needs to be used to call the method.

## Connor
### Lossless/Lossy Compression
Compression is the process of reducing file sizes and changing attributes of a file, which include file type, resolution, dimensions, and bit depth. In lossless compression, file sizes are reduced without changing the quality, and can be restored to their original size without a loss of quality. Lossless compression uses more bandwidth and a larger file size. By contrast, lossy compression removes data while reducing file size. It uses less bandwidth and a smaller file size, but has lower quality. ".png" images and ".zip" archives are lossless compression types, and ".jpeg" and ".mp3" are lossy.
### Library, Dependencies, Import
A library uses existing code to improve the easy and efficiency of coding. It is a collection of precompiled routines (called modules and stored in object format) that a program can use. A dependency is a specific library that a line of code references directly in an application (this is called importing).
```
# import "packages" from flask
from datetime import datetime
from flask import Flask, render_template, request
from image import image_data
from pathlib import \
    Path  # https://medium.com/@ageitgey/python-3-quick-tip-the-easy-way-to-deal-with-file-paths-on-windows-mac-and-linux-11a072b58d5f
import http.client
import requests
import json
import random
from crud.app_crud import app_crud
```
### Code Sequence, Procedures/Function, Procedural Abstraction
A sequence in code just means that there is a logical order in which commands are executed in code in order to complete a desired task. A procedure (AKA function) in code is a set of coded instructions that informs a computer how to run a program. Procedural abstraction is knowing what a procedure does and how to implement it without knowing all the details of how the procedure works. For example, we know what the "print" function does and how to use it, but not how it works. 
```
def combine_text(x, y):
  first_word_and_space = add_together(str(x), ' ')
  return add_together(first_word_and_space, str(y))
```
### MVC
MVC stands for Model, View, Controller. MVC is a way to organize code with the idea that each code section has a unique purpose. Model code holds raw data or defines essential components of an application. It is the central component and directly manages the data, logic, and rules of an app. View code is what the user sees and interacts with. Controller is the brains of the application, tying together Model and View. It receives user input and converts it into commands for the model or view. \
![](https://media.geeksforgeeks.org/wp-content/uploads/MVC-Design-Pattern.png)
### Sort, Search-Linear/Binary
A linear search involves searching every list element individually until the item is found. Binary search involves recursively finding the middle element in each list. We can eliminate the half that does not include the desired element. The process repeats until the middle element matches the desired element. This process requires sorted data (meaning data is is order). \
![](https://i2.wp.com/algorithms.tutorialhorizon.com/files/2019/08/Linear-Search-VS-Binary-Search.png?resize=548%2C462&ssl=1)
## David
### Binary/Hexadecimal, Bit, Nibble, Byte
Binary and hexadecimal are both numbers used by computers to store data. A binary digit, or bit , is the smallest unit of data in computing. It is represented by a 0 or a 1. Hexadecimal is a base 16 system used to simplify how binary is represented. This means an 8-bit binary number can be written using only two different hex digits - one hex digit for each nibble. A nibble is four binary digits or half of an eight-bit byte. A nibble can be conveniently represented by one hexadecimal digit. A byte is the basic unit of information in computer storage and processing. A byte consists of 8 adjacent binary digits (bits), each of which consists of a 0 or 1.
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.oreilly.com%2Flibrary%2Fview%2Fccna-routing-and%2F9780133381351%2Fapp01.html&psig=AOvVaw1JS2ucRT63ZbHo_zrSyG0e&ust=1643316705562000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCLj49Pal0PUCFQAAAAAdAAAAABAN)
### Data, Data Abstraction
Data is simply information that has been translated into a form that is efficient for movement or processing. Data abstraction is a principle of data modeling theory that emphasizes the clear separation between the external interface of objects and internal data handling and manipulation.
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fafteracademy.com%2Fblog%2Fwhat-is-data-abstraction-in-dbms-and-what-are-its-three-levels&psig=AOvVaw2v8qkOYklm_OihyIh3t39v&ust=1643316783647000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCNj03p2m0PUCFQAAAAAdAAAAABAD)
### Metadata
Metadata is data that provide information about other data. Metadata summarizes basic information about data, making finding & working with particular instances of data easier.
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fdataedo.com%2Fkb%2Fdata-glossary%2Fwhat-is-metadata&psig=AOvVaw1QFT-wD-mkJL5GvJ420zMB&ust=1643316831142000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCICB2rOm0PUCFQAAAAAdAAAAABAD)
### CRUD
Stands for Create, Read, Update, and Delete. CRUD are the four functions that are considered necessary to implement a persistent storage application.
```
def create(self):
        try:
            # creates a person object from Users(db.Model) class, passes initializers
            db.session.add(self)  # add prepares to persist person object to Users table
            db.session.commit()  # SqlAlchemy "unit of work pattern" requires a manual commit
            return self
        except IntegrityError:
            db.session.remove()
            return None

    def read(self):
        return {
            "userID": self.userID,
            "name": self.name,
            "description": self.description,
            "password": self.password,
            "phone": self.phone
        }

    def update(self, name, password="", phone=""):
        """only updates values with length"""
        if len(name) > 0:
            self.name = name
        if len(password) > 0:
            self.password = password
        if len(phone) > 0:
            self.phone = phone
        db.session.commit()
        return self

    def delete(self):
        db.session.delete(self)
        db.session.commit()
        return None
```