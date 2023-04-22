# Technical Documentation
## Technology
A broad overview of the technology that we used for this website. We built the base for the website with ASP.NET Framework, and used C# to manipulate ASP.NET. HTML, Bootstrap and CSS were levied to create the visual appeal of the website, and a SQL database was used to store information. The SQL database was in turn accessed with Enitity Framework to work between ASP.NET and the SQL database itself.

The ASP.NET Framework[1] is an open source web framework that is created by Microsoft for the purpose of building web apps with .NET. This runs on Windows, Linux, macOS, and other operating systems and is a developer platform made up of tools, programming languages and libraries for creating websites and applications. We used this framework as the base to our website as it is cross platform, and is built with developers in mind. The ASP.NET Framework works closely with Entity Framework Core[2], which talks to the SQL Database, that uses an object-relational mapping (ORM) framework that allows the developer to work with objects of a database directly in the code. We manipulate the data within the ASP.NET Framework with what is known as the Model-View-Controller (MVC)[3] pattern, which is used to structure web apps that have significantly high processing requirements. The MVC pattern divides an app into separate components, each with its own set of “concerns,” this is known as separation of concerns. The model is in charge of the data, the view is in charge of the user interface, and the controller is in charge of the flow of data between the two. 

The main programming language that is used is to build out the back end of the app is C#, while the languages that we use to create the interactive portions of the website include, Bootstrap, HTML, CSS and Javascript. This is part of the “view” portion of the MVC pattern. Bootstrap[4], which is what most of the front end is built with, is a “powerful, extensible, and feature-packed frontend toolkit”. This toolkit comes built in with the ASP.NET Framework and can be leveraged to quickly and easily change the front end code of the website. It is also automatically responsive, which in this day and age is a must have for any website or application. We also are using Razor Pages, another built in functionality of ASP.NET Core that allows the routing of the views to the pages from the models.





# Resources/References
[1] Microsoft website - https://dotnet.microsoft.com/en-us/learn/aspnet/what-is-aspnet
Our website
[2] Training and Reference Guide - Delamater, M. Murach, J. (2020). Murach’s ASP.NET Core MVC (pp. 134). Fresno, CA: Mike Murach & Associates, Inc.
[3] Training and Reference Guide - Delamater, M. Murach, J. (2020). Murach’s ASP.NET Core MVC (pp. 10). Fresno, CA: Mike Murach & Associates, Inc.
[4] Bootstrap website - https://getbootstrap.com/
[5] Github - https://github.com/RiggityRussell/Kirtland-Artist-Guild
[6] Stack overflow - https://stackoverflow.com/ 
