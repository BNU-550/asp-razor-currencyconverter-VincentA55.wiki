# ASP.NET Web Applications
# Logbook 1 (Unit 2)


## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Pages/Index.cshtml
https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Pages/Index.cshtml.cs  

![Email1](https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Images/Email1.png)
![Email2](https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Images/Email2.png)
![Email4](https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Images/Email4.png)
![Email3](https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Images/Email3.png)

## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Pages/Converter.cshtml.cs
https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Pages/CurrencyConverter.cshtml.cs

![Converter1](https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Images/Converter1.png)
![Converter2](https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Images/Converter2.png)
![Converter3](https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Images/Converter3.png)
![Converter4](https://github.com/BNU-550/asp-razor-currencyconverter-VincentA55/blob/master/Images/Converter4.png)

## Question 3 (2 markS)

_Explain the difference between client-side code and server-side code._

Client-side code refers to the users browser and the Front-end code.
Server-side code is the back-end code where the actual source code and relevant data is stored. 


## Question 4 (2 marks)
_What is the purpose of a database in a web application?_

The database stores and displays information for the application. That information can then be used to fulfil requests 
and display results from searches or execute code.


## Question 5 (4 marks)
_Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)_

The Razor in Razor Pages refers to a templating engine that is server side that allows for the use of C# to generate data-driven markup. Both Razor pages and MVC Web Forms use this engine to generate its views.
ASP.NET Core applications use a startup class to register services and configure the HTTP request and while Razor Pages are mapped with endpoint routing,
the MVC uses controller routing.(Brind,M,2019) 
One major difference between MCV Web Forms and Core Razor pages is in the name, Razor PAGES. Web Forms organize themselves into Views and Models, where the HTML code will be written in the View and the C#, or other supported languages, are put into the Model. The Model is then referenced from the View in order to execute its code. Razor Pages however create Pages which come prepacked with a "HTML side" and a "C# side" or markup file and a C# code file. The backside is referred to at the beginning of the file with its @page directive, giving the front side access to its features and functions. This is a much more compact method for programming because requests are sent straight to a page, where as with a MVC the request first goes through a controller which generates a model for a view to data bind.(Rob,J,2020) Traditional MVC controllers quickly become bloated as more “actions” are required, where as each Razor Page only controls its own requests allowing them to be smaller and more focused.
Another reason for our use of Razor Pages is because simply, it is more intuitive. The idea of Razor Pages is much easier to visualise in your head, page-focused and a clear separation of markup and page model. A separation that is lacking in the Web Forms framework. 


* Rob,J _Comparing ASP.NET Core Razor Pages with MVC_ (https://espressocoder.com/2020/09/01/comparing-asp-net-core-razor-pages-with-mvc/)
* Brind,M _Razor Pages: the Natural Successor to Web Forms_ (https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms)




# ASP.net Web Apps Logbook 2

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:


[ASP.NET Core 5.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-5.0)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/Q4VLQ4bn)

Provide suitable evidence in the form of screenshots that you have:


**Razor Movies VincentA55 master3 Branch** 

1. Successfully created a Razor Pages App
![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/movies1.png)

2. Added a model

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/movies2.png)

3. Scaffolded the model 

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/movies3.png)

4. Added your 3 favourite movies


![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/movies4.png)
![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/movies5.png)


Links to code:

Data
https://github.com/BNU-550/asp-razor-movies-VincentA55/tree/master3/Data

Pages
https://github.com/BNU-550/asp-razor-movies-VincentA55/tree/master3/Pages

Model
https://github.com/BNU-550/asp-razor-movies-VincentA55/tree/master3/Models
 


***


## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/mvc4.png)


2. Added and model

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/mvc2.png)

3. Scaffolded a model

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/mvc1.png)

4. Added your three favourite movies


![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/mvc3.png)

Master : https://github.com/BNU-550/asp-mvc-movies-VincentA55/tree/master

Movie Views : https://github.com/BNU-550/asp-mvc-movies-VincentA55/tree/master/Views/Movies

MoviesController  : https://github.com/BNU-550/asp-mvc-movies-VincentA55/blob/master/Controllers/MoviesController.cs


## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

ASP.NET Core 5.0 Razor Pages Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:

5. Successfully setup the ASP.NET core web app

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/razorcontoso7.png)


6. Configured a model

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/razorcontoso4.png)

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/razorcontoso1.png)

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/razorcontoso2.png)

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/razorcontoso3.PNG)



7. Scaffolded the model 

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/razorcontoso5.png)


8. Initialised a database and seeded the database

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/razorcontoso6.png)


Use test data where the first five student names are people you know.

![](https://github.com/BNU-550/asp-razor-movies-VincentA55/blob/master3/Images/razorcontoso8.png)

Screenshot your code and working UI where appropriate

Main Repository : https://github.com/VincentA55/ContosoUniversity

Data : https://github.com/VincentA55/ContosoUniversity/tree/master/Data

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

[ASP.NET Core 5.0 MVC Contoso Tutorial ](https://youtu.be/vPUGZELyy9c)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

Main Repository :https://github.com/BNU-550/asp-mvc-contoso-VincentA55


[INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME]

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

[INSERT ANSWER HERE]

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

[INSERT ANSWER HERE]

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

[INSERT ANSWER HERE]

