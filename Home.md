# DbWebAPI - ASP.Net Core Web Service Demo

This demonstration API uses an in-memory database which holds an archive of mock food industry documents. The governments 'Food Standards Agency' require these documents to be archived and held by catering companies as a record, of their compliance with UK food hygiene regulation.

A Xamarin Mobile Application manages the business requirements of the regulation, and uses the CRUD operations of this REST API to store and retrieve FSA documents from the remote server.

The API demonstrates Three Web Services...

### REST API
The OPEN API Controller exposes the Json Endpoints used by the Xamarin App for CRUD access to the Document Archive database. Written in C# and uses Nswag

![OPEN API Web Service](https://github.com/daveymcd/DbWebAPI/blob/master/Img/Swagger.JPG)



### Razor Pages
Razor web pages allow search & sort of document data and use a single popup modal to navigate the documents and execute Ajax CRUD requests. Written in C#, HTML, CSS & JavaScript.

![Razor Web Pages](https://github.com/daveymcd/DbWebAPI/blob/master/Img/Razor.JPG)




### MVC View Pages
Simple Model-View-Controller Web Views allow basic database CRUD operations. Written in C#, HTML & CSS.

![Model-View-Controller View Pages](https://github.com/daveymcd/DbWebAPI/blob/master/Img/MVC.JPG)



### Xamarin Mobile App
The Android version of this App is shown using the OPEN API to scaffold out the directory structure of the document archive, based on Date/Time/Document/Department.

![Mobile App uses RESTful API CRUD operations to access Document Archive ](https://github.com/daveymcd/DbWebAPI/blob/master/Img/DateItemsPage.jpg)