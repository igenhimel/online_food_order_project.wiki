
<p><b>Software Requirements Specification</b><</p>
<p><b>E-Blogging Web Application</b></p>


<p></b>Prepared By</b></p>


<table>
<th>Name</th>
<th>Id</th>
<tr>
<td>Md. Habib Al Hasan</td>
<td>1812664642</td>
</tr>
<tr>
<td>Sheikh Asiful Islam</td>
<td>1812664642</td>
</tr>
<tr>
<td>Israk Entisar</td>
<td>1812664642</td>
</tr>
<tr>
<td>Alvi Anowar</td>
<td>1812664642</td>
</tr>
</table>



<p><b>North South University</b></p>
<p><b>Software Engineering (CSE - 327)</b></p>
<p><b>4th November 2021 </p></p>

# Content

> Introduction	
<li>1.1 Purpose	        3</li>
<li>1.2 Intended Audience 3</li>
<li>1.3 Intended Use	4</li>
<li>1.4 Product Scope	4</li>
<li>1.5 Risk Definition	5</li>

> Overall Description	
<li>2.1 User Classes and Characteristics	6</li>
<li>2.2 User Needs	6</li>
<li>2.3 Operating Environment	7</li>
<li>2.4 Constraints	7</li>
<li>2.5 Assumptions	7</li>

> Requirements	
<li>3.1 Functional Requirements	8</li>
<li>3.2 Non Functional Requirements	12</li>
                                         

# Chapter 1

## Introduction
We know about Facebook right? Which is created by Mark Zuckerberg. Generally we write lots of posts on FB. We will make a web based application which is similar. The name of our application is Dairy Of Dream. Where user can  write different types of post and view the post  

### 1.1 Purpose
Our project aims to provide a way for individuals  to write  posts regarding their daily life or other and also to communicate with their readers quickly and easily. According to matters of interest the user can get a good experience with our web based application because they can also follow something. There will be different features for registered users where they can explore recent posts. Registered users can also give comments into the posts, and bookmark the post according to their interest.

### 1.2 Intended Audience

* Developer 
* Project Tester
* Marketing Department
* General user

### 1.3 Intended Use

1. Developer: By using SRS developers can get proper ideas regarding the project. If any kind of  maintenance requires developers can do it easily. At the same time they can get proper idea about the project feature

2. Project Tester: Those who are interested to test they can use the SRS because it will make testing more easy and organized. At the same time the tester can find the bug and fix them.

3. Marketing Department: By using this SRS marketing dept can get ideas on how to promote the product using the features of the project. They can convince the user with the project's features.

4. General User: Those who will be interested to use this application can get proper ideas regarding the features of the project which will be so enjoyable and make their leisure time pleasing.

### 1.4 Product Scope
This web application is both for Readers and Writers who intend to share something. This is a new application that we will build from scratch, allowing the users to register themselves and they can write a post where comments, like , bookmarks are also available.


1. Benefits of this software:

* Registered users can find any type of post that they want to see from the search bar.
*  Registered users can bookmark the post if they like it.
*  A registered user also writes their own post.
*  Users can create their own profile and see others also.
*  Users can like and dislike posts.
*  Registered users also comment on a reader's post and also reply to others comments.

2. Objectives of the project:

Give service to the registered users whenever they are interested to read or write something.
Making a new way for the writers who are interested to share their creativity of writing.

3. Goal:

Our main purpose is to ensure that every user can see their favourite post and write about that.
We will provide an interesting and simply user-friendly e-blogging platform for readers and writers. 


### 1.5 Risk Definition
* Network connection should be  stable. Otherwise features actions will not perform properly
* Our web based application may hang sometimes because of the device’s configuration.
* If our application get too many requests at the same time it can be slow.
* Server traffic can happen if  many users are trying to use it at the same time. 








# Chapter 2

## Overall Description
We know sometimes it is difficult to share personal opinions or perspectives directly with others verbally. So we are going to build a web based application so that users can register themself and they can also post their perspective or opinions. Without this they can also comment and like others post and bookmark also. This will be a common platform for writer and reader.
 
### 2.1 User Classes and Characteristics

A user can register themself from our web application and it will  assist the registered users who want to share their analytical and creative writing about anything. At the same  time registered users can read their post. This application is user-friendly. Therefore, anyone can use this system who can love to read and write.

User: Those who want to use our application have to register first and they can use it.

### 2.2 User Needs

Generally we know introverted people can not express themselves verbally but they can share their thinking and feelings by using our application. On the other hand  there are lots of readers and writers who want to write something new and read something new, for them this application can be a good choice. It will be good for them if they can write a post using a rich text editor which can easily manipulate their post with many features. Apart from writing posts, users can also express their rating in others posts by using likes and comments.


### 2.3 Operating Environment

The operating environment for Web based Blogging Application is given below:
* Any operating system which supports internet browsing.
* Database: MongoDB.
* Platform: NodeJS, Express Framework, HTML, CSS, Javascript, Bootstrap 4, EJS template engine.
* Coding Environment: Visual Studio Code.

### 2.4 Constraints

* The project has to be finished within 3 months.
* The system should be developed using NodeJs Express Framework and MongoDB database for back end.
* The developed system has to work on the client’s operating environment, which maybe any.
* Lack of physical interaction among the developers.

### 2.5 Assumptions
* Inter connection should be available for the user
* Users have a device which supports web browsing.
* Users have apt knowledge about writing and reading in English.
* adequate command over web browsing and can handle it.

# Chapter 3

## Requirements

### 3.1 Functional Requirements


Requirements

3.1 Functional Requirements 

1. <p><b>As a new user</b></p> 
   <p><b>I want</b> to register</p>
   <p><b>So that</b> I will be the registered user and  the system can remember me and my data</p>

   <p><b>Confirmation: </b></p> 

   a.Success: registered account and refer to the login page.

   Display message - “Your Registration is Successful! Now You can Login”

   b.Failure: Display message -

   * “Email Address is Already registered”
   * “Incorrect email address format. Please give a valid email address.”
   * “Username already exists. Please try a different username.”
   * “Your re-enter password doesn’t match. Try again.”
   *  “Please fill in all the required fields.”
   *  “Password can contain @, -, * and must be 8 to 20 characters long.”


2. <p><b>As a registered user</b></p>    
   <p><b>I want</b> to log in</p>
   <p><b>so that</b> the system can authenticate me.</p>
       
   <p><b>Confirmation:</b></p>

   a. Federated Login service provide: Google OAuth2.0 API
   <p></p>
   b. Success – valid user logged in and refer to user profile page

   * Always store logged-in user information in cookies and sessions for persistent data availability and continuous login until cookie/session 
     expiration or logout.

   c. Failure: Display Message -

   * “Authentication Failed!.” - display an error message
   * In case the user forgot their password, they can reset their password through their email.
   * “Service is inaccessible. Please try again later”


3. <p><b>As a Registered user</b></p>
   <p><b>I want</b> to create my profile</p>
   <p><b>so that</b>, other users see my profile and check my posts and follow me.</p>

   <p><b>Confirmation:</b></p>

   * User has to provide his/her name
   * Users can set profile pictures.
   * User must provide a title and short biodata
   * User can provide his/her social site links
   * User can update his/her details from the profile section.


4. <p><b>As a registered user</b></p>
   <p><b>I want</b> to see others post</p>
   <p><b>So that</b>, I can learn from other and I can use my leisure time by reading the post</p>

   <p><b>Confirmation:</b></p>
    
   * User can read a  post  by single  post view 
   * User can read most recent post
   * User can read one month/week ago post
   * Users can use a filtering method to read any post. 


5. <p><b>As a blogger</b></p>
   <p><b>I want</b> to create my own post</p>
   <p><b>So that</b> others users see my post from their timeline.</p>
   
   <p><b>Confirmation:</b></p>

   * User can use a rich-text-editor for creating a post
   * Verify that the user must provide a post title.
   * Verify that the user must provide a post body.
   * Users provide a tag name for the post.
   * Users provide a post thumbnail.


   1. Success - After a valid post is created refer user to profile page.

       * Display message - “Your post have been successfully posted”

   2. Failure - After failure post will be drafted.

      Display message - 

   * “Please provide a post title”
   * “Please Provide a post body”
   * “Post title length should less than 100 characters”
   * “Post body length should be less than 5000 characters”
   * “Thumbnail picture should be JPG/JPEG/PNG format”      



 6. <p><b>As a blogger</b></p>
    <p><b>I want</b> to like and dislike feature</p>
    <p><b>So that</b>, I can share my support for a specific post</p>

    <p><b>Confirmation:</b></p>
   
    1. Success : user can like and dislike only if they are logged in

    * User can see a like and dislike button
    * User can check how many like 

    2. Failures:

    * user can’t  like and dislike if they are not registered

7. <p><b>As a blogger</b></p>
   <p><b>I want</b> to comment</p> 
   <p><b>So that</b>, I can share my opinion for a specific post</p>

   <p><b>Confirmation:</b></p>

   1. Success: 
   
   * Blogger must create a profile for doing a comment 
   * Blogger can also reply to others' comments.

   2. Failure:
 
   * Blogger can’t do a comment without a profile

8. <p><b>As a blogger</b></p> 
   <p><b>I want</b> to Bookmarks post</p>
   <p><b>So that</b> I can find the post easily and read it in my preferable time.</p> 

   <p><b>Confirmation:</b></p>

   1. Success: 

   * Success will be happened when user will be logged in  
   * blogger see a bookmarks button on readers post
   * blogger can read the bookmark post later from their profile

   2. Failure:
 
   * User can’t do this action if they have no profile


9. <p><b>As a blogger</b></p>
   <p><b>I want</b> to see others profile</p>
   <p><b>So that</b> I can follow them if I like their activity.</p>

   <p><b>Confirmation:</b></p>

   * Blogger can follow other blogger

10. <p><b>As a user</b></p> 
    <p><b>I want</b> to search post</p>
    <p><b>So that</b> I can easily find my favourite post.</b>
 
    <p><b>Confirmation:</b></p>

    * Users should proper idea regarding the specific post tag that they want to search
    * Users can type freely because the system is not case sensitive. 



11. <p><b>As a blogger</b></p>
    <p><b>I want</b> to see notification</p>
    <p><b>So that</b> I can get idea who are the supporter or commenter of my post.</p>

    <p><b>Confirmation:</b></p>
    
    * Blogger can get recent comment notification.
    * Blogger can see who like their post.
    * Blogger can see who are the commenter.

12. <p><b>As a blogger</b></p>
    <p><b>I want</b> to modify my profile</p>
    <p><b>So that</b> I can update my profile according to my wish.</p>

    <p><b>Confirmation:</b></p>

    * Blogger can change their password 
    * Blogger can update their post
    * Blogger can delete their post
    * Blogger can update their profile biodata




### 3.2 Non Functional Requirements

<h4>Performance Requirements:</h4>

*  The system must not accumulate high numbers of users without any fault.
*  Response to any kind of interaction must not take too long to appear on the screen.

<h4>Security Requirements:</h4>

*  System will use a secure database.
*  Normal users can just read or write information but they cannot edit or modify existing information.

<h4>Error Handling:</h4>

* OS must handle expected or unexpected errors in ways that prevent loss in information and long down time period.

<h4>Safety Requirements: </h4>

* System use must not cause any harm to human users


