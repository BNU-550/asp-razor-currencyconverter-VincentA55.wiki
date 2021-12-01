# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git

_1. What is it?_

Git is software for tracking changes in a set of files, usually used for coordinating work among programmers developing source code during software development.


_2. What is commit, push and pull_

Commit is the process which records changes in the repository.
Pushing sends the recent commit history from your local repository up to GitHub.
A pull grabs any changes from the GitHub repository and merges them into your local repository.


_3. What is clone_

Cloning a GitHub repository creates a local copy of the remote repo. This allows you to make all of your edits locally rather than directly in the source files of the origin repo


_4. What is branching_

Stores a branch as a reference to a commit. Creating a fork of the original that can be edited freely and merged back if the code is good enough


_5. What is a pull request_

Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened you can review the potential changes before your changes are merged into the base branch.


_6. What is an Issue_

Issues let you track your work on GitHub, where development happens. When you mention an issue in another issue or pull request, the issue's timeline reflects the cross-reference so that you can keep track of related work.


## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is the process of minimizing code and mark up in your web pages and script files. It's one of the main methods used to reduce load times and bandwidth usage on websites. Minification dramatically improves site speed and accessibility, directly translating into a better user experience.


## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a free and open source development framework for the creation of websites and web apps. It is an HTML, CSS & JS Library that focuses on simplifying the development of informative web pages.
It useful when developing typography, forms, buttons, navigation, and other interface components.
Bootstrap's 12 column grid system uses a series of containers, and rows to layout and align content.


## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

ASP.net already has user validation and login / registration systems in place that were developed by microsoft



[INSERT ANSWER HERE]

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

It means the int id can be null. 


## Question 6 (8 marks) – demonstrate your understanding of MVC

_a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. _

* A Model is responsible for managing the data of the application. It receives user input from the controller.

* View means the presentation of the model in a particular format.

* Controller responds to the user input and performs interactions on the data model objects. The controller receives the input, optionally validates it and then passes the input to the model.

_b) Where should your business logic predominantly reside (Models, Views, or Controllers)?_

The Controller


_c) Can you use C# code in your Views? (yes/no – and then explain)_

Yes

A view can contain HTML content and scripts written in C#



_d) Explain the MVVM design pattern used by Razor Pages_

In Model-View-ViewModel a Controller is replaced with a ViewModel
MVVM pattern is applied to applications where the presentation and model share the same layer


