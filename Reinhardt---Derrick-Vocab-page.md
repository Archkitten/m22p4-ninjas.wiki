1. Binary/Hexadecimal, Bit, Nibble, Byte: Binary is 0's and 1's used to represent a number. hexadecimal is a 16 symbol system using 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F. A bit is one 1 or 0. A nibble is 4 bits. A byte is 8 bits
2. Data, Data Abstraction: Data is information on something and data abstraction is making data smaller into a simpler way of showing the whole. For example taking a lot of info and only providing the important stuff
3. Lossless/Lossy Compression: Lossless compresses the file to make it smaller while Lossy removes data from the file
4. Metadata: Meta data is data on other data. For example data about a picture like the photographer and the time it was taken
5. Computer Network, Parallel/Distributed computing: A computer network is a group of computers that work together to do tasks. Parallel computing uses mutiple processors to do one task while distributed uses multiple devices to do all tasks
6. Protocol, TCP/IP, HTTP, GET, POST: TCP (Transmission Control Protocol) Transfers data through the internet using the address found by the internet protocol (IP) HTTP is Hypertext transfer protocol and helps us view, exchange, and fetch data  on the internet. GET gets the information from somewhere, GET could be used in a API to get the information from a rapidAPI.(Below is code used to get the covid informtion in the covid api on Reinhardt's page)
```
async function getcovid() {
        const response = await fetch("https://covid-19-data.p.rapidapi.com/totals?format=json", {
            "method": "GET",
            "headers": {
                "x-rapidapi-host": "covid-19-data.p.rapidapi.com",
                "x-rapidapi-key": "e6bd77677amsh90e6e0d99503c97p115f93jsn608379db2bc4"
            }
        })
```
   POST does the opposite and pushes something out.

7. Library, Dependencies, Import: Libraries are sets of functions so people don't have to keep writing the same code over and over but instead they can just reference what has already been made Dependencies are needed libraries or pieces of code used for a line of code. Import allows you to reference another python file or function in the file you are working on.
8. Web API, REST, FETCH, Async, Request, Response: API stands for Application Program Interface
  - Web API: a framework that helps create and develop HTTP and accesses web using HTTP protocol
  - REST: a framework based on werkzeug to build Restful API
  - FETCH: a JavaScript interface for accessing HTTP pipeline, such as requests and responses
  - Async: CRUD Database, MVC, used as a foundation for multiple Python asynchronous frameworks that provide network and web-servers, database connection 
           libraries, and more
  - Request: Use GET request by using get() function; requires 1 argument
  - Response: GET request, using function .Response()
9. Blueprints: Similar to Flask Application, a software design or outline that is utilized prior to the actual creation of the software.
10. MVC: Stands for Model-View-Control,
11. Code Sequence, Procedures/Functions, Procedural Abstraction:
  - Code Sequence:
  - Procedures/Functions: Steps: Determine the parameters, Name the procedure,  Write the procedure
  - Procedures Abstraction:
12. OOP, Class, Attribute, Method, Object
  - OOP: Object-Oriented Programming
  - Class: Data and Functions
  - Attribute:
  - Method:
  - Object:
13. CRUD: (Create, Read, Update, Delete),
14. Sort, Search-Linear/Binary:
  - Sort: For the efficiency of other algorithms that require organized data, order a list or database.
  - Search-Linear/Binary: Identifies a middle number and splits the list of numbers into 2 bounds.