# Introduction
Suppose you develop a product and launch it into the market as a website. You develop such website using any technologies like ASP.NET MVC, PHP, ASP.NET Core, JSP, etc. along with a database such as MySQL, Oracle, SQL Server, etc. to store the entire business data of your product. So, by combining the website and the database, you will have a fully functional dynamic website that interacts with the database. 
Now after some time, your business grows so you also want to offer Android App and iOS Apps. So, all these three applications have to interact with the database. This may cause the following problems if you don't use a Web API:
1. Duplicate logic for each Application: The business should have some business logic. And for each type of application, we will write the same logic which means repeating the same logic for each type of application. This will duplicate our code.
1. Error-Prone Code: The business logic has been written in each type of application. In our example, we have to write the code in three different applications. So, there are chances you might miss some code or logic in some applications. This will add more errors to your application.
1. Some Front-end frameworks cannot communicate directly with the Database: If you are developing the website (i.e. front-end) using the angular framework, then the angular framework cannot communicate with the database directly. Angular is a front-end framework.
1. Hard to Maintain: This type of structure is hard to maintain. This is because we have written the code in many places and if we want to improve something in our application, then we need to do the same thing in many places.
Need for Web APIs:

As our goal is to establish communication between all these three applications and the database we may add a new Web API Project. This Web API Project will interact with the database. And all three applications will only interact with the Web API Project.

# Tutorial: create an API
This tutorial teaches the basics of building a controller-based web API that uses a database. [Start](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-6.0&tabs=visual-studio) 
# Tutorials: develop a Web API
In this set of videos (3-4 minutes) you will learn the basic concepts for developing Web APIs with .NET. [Start](https://m.youtube.com/playlist?list=PLdo4fOcmZ0oVjOKgzsWqdFVvzGL2_d72v)
# ASP. NET Web API Videos
This short set of videos will provide with an interestping view about the construction of Web API.
[Start](https://learn.microsoft.com/en-us/aspnet/web-api/videos/)
# OpenAPI
Swagger (OpenAPI) is a language-agnostic specification for describing REST APIs. It allows both computers and humans to understand the capabilities of a REST API without direct access to the source code. [Start](https://learn.microsoft.com/en-us/aspnet/core/tutorials/web-api-help-pages-using-swagger?view=aspnetcore-6.0)
# Set TimeZone
how to change [timezone](https://learn.microsoft.com/en-us/answers/questions/936124/azure-function-app-timezone-issue)
