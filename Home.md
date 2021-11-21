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




