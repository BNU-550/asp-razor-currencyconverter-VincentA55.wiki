# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding
 
_Research and explain what ASP.NET Scaffolding is and why it is useful_

A code generation framework for ASP.NET Web applications which enables the quick creation of code that interacts with data models. 
It is useful for reducing the time taken to develop standard data operations and CRUD pages for entities. 
Scaffolding consists of filter templates, page templates, entity page templates and field page templates.
Designed for use with data driven websites


## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting) 
    
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view


Razor 
![](https://github.com/VincentA55/ContosoUniversity/blob/master/Images/razorContoso6.PNG)
https://github.com/VincentA55/ContosoUniversity







MVC 
![](https://github.com/BNU-550/asp-mvc-contoso-VincentA55/blob/master/ContosoUniversity/Screenshots/mvcContoso6.PNG)
https://github.com/BNU-550/asp-mvc-contoso-VincentA55/tree/master



## Task 3 (4 marks) Overposting

_Explain what over posting is and how to protect against it._

Also known an Mass assignment, is an attack used on websites that includes model-binding to a request.
A malicious user can edit properties that may not even be visible on the form.
BindAttribute can be used to specify which properties we are allowing to be changed but it requires the every property 
be specified.
Another method to avoid being affected by these attacks is by using two different models. One that can be edited and one behind the scenes that holds the rest of the actual data for an entity. That way if one property is the target of an attempted change, the editable model may not even have that property and the attack fails. 


## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students

![](https://github.com/VincentA55/ContosoUniversity/blob/master/Images/razorContoso7.PNG)



-	Searching or filtering students

![](https://github.com/VincentA55/ContosoUniversity/blob/master/Images/razorContoso8.PNG)



-	Paging the student results

![](https://github.com/VincentA55/ContosoUniversity/blob/master/Images/razorContoso9.PNG)


-	Student statistics page

![](https://github.com/VincentA55/ContosoUniversity/blob/master/Images/razorContoso10.PNG)


https://github.com/VincentA55/ContosoUniversity