# Introduction
Before venturing into this tutorial, let us expand on understanding REST, REST API, and REST API with Flask.  

# What is an API?
API stands for "**Application Programming Interface**." It is a set of protocols, routines, and tools for building software programs. APIs allow different software applications to communicate with each other and exchange data, as shown in the following infographic. 


</p align="center"> 
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Introduction/blob/main/What%20is%20an%20API%20-%20Application%20A%20Functionality1.2.png" width="1025" height="325">
</p>

# Types of APIs
There are several types of APIs, including:

1. **Web APIs**: These are APIs accessed over the internet using HTTP, also designed to allow different software applications to communicate with each other. Developers often use Web APIs applications to access data from online services, such as social media platforms, weather temperature APIs, or e-commerce sites. 

2. **Operating System APIs**: These are APIs provided by the operating system of a computer or mobile device and are used to access the hardware and software features of the device. Examples of operating system APIs include Windows API, Mac OS X API, and Android API.

3. **Database APIs** are applicable when interacting with a database and allow software applications to read, write, and change data stored in a database. Examples of database APIs include MySQL API, Oracle API, and MongoDB API.

4. **Remote APIs**: The design of these APIs allows software applications to access and control remote services, such as a remote server, device, or software application. Remote Procedure Call (RPC) and Simple Object Access Protocol (SOAP) are examples of remote APIs.

5. **Library APIs**: These APIs are accessible through software libraries and offer access to the library's functions and features; they simplify the development process of software applications, offering pre-built functionality that can easily integrate into the program. Examples of library APIs include the Java API, the .NET Framework API, and the Python library API.

# How does an API work?
Again, An API allows one application to request information or functionality from another application in a standardized way without understanding the underlying technical details of how the other application works.

As mentioned, we have different API types; the standard APIs are web APIs, which use the HTTP protocol to enable communication between applications over the Internet. A web API gives access to endpoints, such as URLs, used by applications to send and receive requests and responses. Each endpoint corresponds to a specific operation or piece of functionality that the API provides.

To use an API, a developer (or a client) must first get an API key or access token (a unique identifier) the API provider uses to track usage and enforce security measures. The client then sends a request to the API using the corresponding endpoint and includes the API key or access token in the request. The API server receives the request, processes it, and sends back a response, usually in JSON or XML format, as shown in the following diagram.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Introduction/blob/main/Application%20A%20Functionality%20-%20How%20does%20an%20API%20work%20-2.1.png" width="1025" height="325">
</p>


## Example: 
This example shows an implemented simple Python library that can save data to a database. The "library" has an API: the **`save_to_db`** and **`get_from_db`** functions, which it makes available to other software programs (or parts of programs); those programs should use these functions to store and retrieve data from a database.


```python
def save_to_db(what_to_save):
    pass


def get_from_db(query):
    pass
````


By exposing these functions through its API, the library makes it easy for other programs to use its functionality without writing their database access code. That helps to reduce code duplication and makes it easier to build more complex applications by leveraging the functionality provided by the library, as highlighted in the following infographic. 

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Introduction/blob/main/What%20is%20an%20API%20-%20Application%20A%20Functionality1.1.png" width="1025" height="325">
</p>


APIs can integrate different software applications, automate workflows, and offer access to data and functionality that would otherwise be difficult or impossible to obtain. They are essential components of web development, mobile app development, and other areas of software engineering.


# What is REST?
**REST** is an acronym for **Representational State Transfer**, a software architectural style for building web applications. It is a set of constraints that define how web services should communicate, built around the concept of **resources** and identified by URIs (**Uniform Resource Identifiers**). Therefore, REST applies when making web APIs, allowing different software systems to communicate over the internet.

The main idea behind REST is to use [HTTP](https://en.wikipedia.org/wiki/HTTP) as a communication protocol between the client and the server. RESTful services allow access and manipulation of a set of resources with a uniform interface, which comprises the following basic operations (HTTP methods):

**GET:** retrieves a resource from the server.

**POST:** sends data to the server for processing; used for creating new resources or submitting data to a server for processing.

**PUT:** updates a resource on the server, applicable when modifying an existing resource, and creates a new one if it does not exist.

**DELETE:** deletes a resource on the server.

**PATCH:** partially updates a resource on the server, applicable when you want to modify only part of a resource without affecting the rest.

**OPTIONS:** retrieves the HTTP methods supported by a resource. That is useful for knowing the operations performed on a resource.

# What is a REST API?
A **REST API** is a web API that follows the principles of the REST architecture (**built around the concept of resources**), uses HTTP (**Hypertext Transfer Protocol**) as its communication protocol, and relies on a **client-server architecture**. 


## What is a Resource?

In a REST API, a resource is an object or representation of data that clients can access and manipulate using HTTP methods (GET, POST, PUT, DELETE, etc.) through a unique URI (Uniform Resource Identifier). A resource can have a unique identifier, such as a user, a product, a blog post, or a photo.

For example, an e-commerce website might have a "**products**" resource that allow clients to retrieve, create, update, or delete products. Each product would have a unique URI, such as **`/products/123`**, where 123 is the product ID.

A client can interact with a RESTful API by forwarding a request to a specific URL, along with any required parameters and authentication credentials. The server will respond with a representation of the requested resource in a particular format, such as JSON, XML, or HTML.

# The main characteristics (or constraints) of a REST API are:

**Client-Server:** The client and server should be separate and interact through a standardized interface.

**Stateless:** Each request from the client to the server should contain all the necessary information to complete the request, and the server should not store any client context between requests.

**Cacheable:** Responses from the server should be explicitly marked as cacheable or non-cacheable, which allows for the efficient use of caching mechanisms.

**Uniform Interface:** The interface between the client and server should be consistent, with resources identified by URIs and represented in a standardized format, such as JSON or XML.

**Layered System:** The system’s design should have multiple layers, each responsible for a specific function. That allows for the separation of concerns and increased flexibility.

# What is a Flask Stores REST API?
It is a web application programming interface (API) built using Flask, a popular Python web framework, which allows users to interact with a database of stores using RESTful principles.

In the case of a Flask Stores REST API, the data store might be a database, file system, or any other type of persistent data storage. The API provides a set of endpoints (URLs) that map to specific resources in the data store, and clients can use HTTP methods such as GET, POST, PUT, and DELETE to interact with these endpoints and perform various CRUD (create, read, update, delete) operations.

For example, Kurro Flask Stores REST API is a store-related website that allows customers to add stores and items. The API provides endpoints for retrieving store and item information, adding items to a shopping cart, and checking out, among other operations. Other applications could also use the API to perform inventory management or order-tracking tasks.

To interact with the Kurro Flask Stores REST API, users can send HTTP requests to specific endpoints defined in the API, such as **`/stores`** to retrieve a list of all stores or **`/stores/string: name/items`** to retrieve a list of items associated with a specific store. The API then responds with data formatted in a specified way, such as JSON.






