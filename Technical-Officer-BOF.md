BOF Notes
* Tech Talk 1.2 - Accessing data Asynchronously
* Accessing data that is persistent is divided into MVC…
* Model has a function where we retrieve data.  Model Definition has a Class where we define and store data in a Table (Python/SQLite).  This includes Filtering and returning dictionary data from the Database.  Details on Model definition will be a future Tech Talk. 
* View is a form to search the data (HTML/JavaScript).  The Javascript includes a fetch for sending data from User to Backend.  BootStrap infused HTML, JavaScript Fetch, and dynamically building result Container.
* Control is where we set up routes and direct traffic between Model and View.   Receiving request header, formatting response JSON, and handling success/errors are responsibilities of control.
* The foundations of the database are defining a Table and building Create, Read, Update Delete (CRUD) operations.  
* A "Table" is a Data Structure within a Database.  
* A "Table" definition in Python/SQLAlchemy is manifested with a "Class" in Python.
* A Class is the combination of many data structures (ie list + dictionary),  
* A Class has many Functions (see def indents inside Python Class
* A Class inherits code and functionality of packages (see class Users(db.Model)).
* Review this code to understand concepts so far…
* Defining the Table Class
* Defining the function to support CRUD operations
* Python Control Methods for Create, Read, Update, Delete
* or Alternative CRUD API definitions
