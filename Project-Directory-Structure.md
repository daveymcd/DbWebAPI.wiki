# Project Directories &Files  

### REST API Web Service code.

     DbWebAPI.Controllers.SCxItemsController.cs
     DbWebAPI.Models.SCxItems.cs

### MVC View Web Service code (Views project folder).


      DbWebAPI.Controllers.SCxViewController.cs
      DbWebAPI.Models.SCxItems.cs
      DbWebAPI.Views.SCxView.Index.cshtml

### Razor Page Web Service code (Pages project folder).
    
        DbWebAPI.Models.SCxItems.cs
        DbWebAPI.Pages.Index.cshtml.cs
        DbWebAPI.Pages.Shared._PopupEdit.cshtml

### Controllers & Models

    SCxItem.cs           - Document Archive Class. 
                           holds the food hygiene document data. 
                           Each document is time stamped and typed. 
 
    SCxItemController.cs - REST API's endpoints controller.
                           Services App CRUD requests.
   
    SCxViewController.cs - MVC View controller.

### Project Directory Structure

![Project directories](https://github.com/daveymcd/DbWebAPI/blob/master/Img/Project.JPG)