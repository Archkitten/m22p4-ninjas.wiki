1. Binary/Hexadecimal, Bit, Nibble, Byte: Binary is 0's and 1's used to represent a number. hexadecimal is a 16 symbol system using 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F. A bit is one 1 or 0. A nibble is 4 bits. A byte is 8 bits(Below gets the biary string using the value of the bits)
```
function getBits() {
        let bits = "";
        for(let i = 0; i < BITS; i++) {
            bits = bits + document.getElementById('digit' + i).value;
        }
        return bits;
    }
    function getBits2() {
        let bits = "";
        for(let i = 0; i < 2*BITS; i++) {
            bits = bits + document.getElementById('digit2' + i).value;
        }
        return bits;
    }
    function getBits3() {
        let bits = "";
        for(let i = 0; i < 3*BITS; i++) {
            bits = bits + document.getElementById('digit3' + i).value;
        }
        return bits;
```
2. Data, Data Abstraction: Data is information on something and data abstraction is making data smaller into a simpler way of showing the whole. For example taking a lot of info and only providing the important stuff
3. Lossless/Lossy Compression: Lossless compresses the file to make it smaller while Lossy removes data from the file
4. Metadata: Meta data is data on other data. For example data about a picture like the photographer and the time it was taken
5. Computer Network, Parallel/Distributed computing: A computer network is a group of computers that work together to do tasks. Parallel computing uses mutiple processors to do one task while distributed uses multiple devices to do all tasks
6. Protocol, TCP/IP, HTTP, GET, POST:Protocol is a set of rules computers follow that describes how data is transmitted between devices TCP (Transmission Control Protocol) Transfers data through the internet using the address found by the internet protocol (IP) HTTP is Hypertext transfer protocol and helps us view, exchange, and fetch data  on the internet. GET gets the information from somewhere, GET could be used in a API to get the information from a rapidAPI.(Below is code used to get the covid informtion in the covid api on Reinhardt's page)
```

        const response = await fetch("https://covid-19-data.p.rapidapi.com/totals?format=json", {
            "method": "GET",
```
   POST does the opposite and pushes something out.

7. Library, Dependencies, Import: Libraries are sets of functions so people don't have to keep writing the same code over and over but instead they can just reference what has already been made Dependencies are needed libraries or pieces of code used for a line of code. Import allows you to reference another python file or function in the file you are working on. (Below are the imports used in main.py)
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
8. Web API, REST, FETCH, Async, Request, Response: API stands for Application Program Interface
  - Web API: a framework that helps create and develop HTTP and accesses the web using HTTP protocol
  - REST: a framework based on werkzeug to build Restful API
  - FETCH: a JavaScript interface for accessing HTTP pipelines, such as requests and responses
  - Async: CRUD Database, MVC, used as a foundation for multiple Python asynchronous frameworks that provide network and web-servers, database connection libraries, and more (below async is used so the code does not get stuck waiting for the fetch response from the api.)
```
async function getcovid() {
        const response = await fetch("https://covid-19-data.p.rapidapi.com/totals?format=json", {
        })
```
  - Request: Use GET request by using get() function; requires 1 argument, provides data, and contains all of the info within the URL.
  - Response: GET request, using the function .Response(), provides data straight to the server rather than the URL.
9.  Blueprints: Similar to Flask Application, a software design or outline that is utilized prior to the actual creation of the software.
```
app.register_blueprint(app_crud)
```
```
app_crud = Blueprint('crud', __name__,
                     url_prefix='/crud',
                     template_folder='templates/crud',
                     static_folder='static',
                     static_url_path='assets')
```
10. MVC: Stands for Model-View-Control, the model is how the page works, the view is what you see, the control is how the user interacts with the 
    website.
11. Code Sequence, Procedures/Functions, Procedural Abstraction:
  - Code Sequence: Carry out operations with several phases by changing the sequence in which commands are performed.
  - Procedures/Functions: Steps: Determine the parameters, Name the procedure, Write the procedure.(Below is the tester function used to 
```
def is_palindrome(self):
        c = self._az09
        # Run loop from 0 to len/2 of string (middle is exit point)
        tests = int(len(c) / 2)
        for i in range(0, tests):
            front = c[i];
            back = c[len(c) - i - 1]
            if front.lower() == back.lower():
                self.logger(front, back, True)
                self._tests += 1
            else:
                self.logger(front, back, False)
                return
        self._is_a_palindrome = True
        return
```
  - Procedures Abstraction: Data that is separated and simplified from its original source.
12. OOP, Class, Attribute, Method, Object
  - OOP: Object-Oriented Programming, consists of both data and code, and is based on classes.
  - Class: Data and Functions, a template for constructing objects and adding functions or attributes to them.
```
class Palindrome:
```
  - Attribute: A variable that can be set to different values.
  - Method: A process for defining the objects that make up a class.
  - Object: A section of code to which classes and attributes can be given in order to conduct operations.
13. CRUD: (Create, Read, Update, Delete), meant for database
14. Sort, Search-Linear/Binary:
  - Sort: For the efficiency of other algorithms that require organized data, order a list or database.
  - Search-Linear/Binary: Identifies a middle number and splits the list of numbers into 2 bounds.