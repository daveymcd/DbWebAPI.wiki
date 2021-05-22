# DbWebAPI - ASP.Net Core Web Service Demo

This demonstration OpenAPI uses an in-memory database which holds an archive of mock food industry documents. 

The governments 'Food Standards Agency' require these documents to be archived and held by catering companies as a record, of their compliance with UK food hygiene regulation.

A Xamarin Mobile Application manages the business requirements of the regulation, and uses the CRUD operations of this REST API to store and retrieve FSA documents from the remote server.

The API demonstrates Three Web Services...

### REST API
REST API Controller provides CRUD access of the document archive database to a Xamarin App. Written in C# and uses Nswag to expose the Json Endpoints

![OPEN API Web Service](https://github.com/daveymcd/DbWebAPI/blob/master/Img/Swagger.JPG)



### Razor Pages
Razor web pages display the list of documents, allow search & sort of document data and use a single popup modal to navigate the documents and execute Ajax CRUD requests. Written in C#, HTML, CSS & JavaScript.

![Razor Web Pages](https://github.com/daveymcd/DbWebAPI/blob/master/Img/Razor.JPG)




### MVC View Pages
Simple Model-View-Controller web pages display a list of documents and allow basic CRUD operations on the database. Written in C#, HTML & CSS.

![Model-View-Controller View Pages](https://github.com/daveymcd/DbWebAPI/blob/master/Img/MVC.JPG)



### Xamarin Mobile App
The Android version of the App is shown using the REST API service to scaffold out the directory structure of the document archive, based on Date/Time/Document/Department.

![Mobile App uses RESTful API CRUD operations to access Document Archive ](https://github.com/daveymcd/DbWebAPI/blob/master/Img/DateItemsPage.jpg)