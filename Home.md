# DbWebAPI - ASP.Net Core Web Service Demo

This demonstration API uses an in-memory database which holds an archive of mock food industry documents. The governments 'Food Standards Agency' require these documents to be archived and held by catering companies as a record, of their compliance with UK food hygiene regulation.

A Xamarin Mobile Application manages the business requirements of the regulation, and uses the CRUD operations of this REST API to store and retrieve FSA documents from the remote server.

The API demonstrates Three Web Services...

### REST API
The OPEN API Controller exposes the Json Endpoints used by the Xamarin App for CRUD access to the Document Archive database. Written in C# and uses Nswag

### MVC View Pages
Simple Modle-View-Controller web pages allow basic CRUD operations on database. Written in C#, HTML & CSS.

### Razor Pages
Razor web pages allow search & sort of document data and use a single popup modal to navigate the documents and execute Ajax CRUD requests. Written in C#, HTML, CSS & JavaScript.