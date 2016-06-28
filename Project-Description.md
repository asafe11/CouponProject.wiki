**please view the code for this project in the code tab on the left.**

## Goal

Create an end-to-end Java Application to manage a coupon system (e.g. Groupon).

## Back End

Built a multi-layered application using OOP principles which included a ConnectionPool to establish and manage JDBC connections for CRUD SQL actions in Apache Derby Database. Three facades which incorporated the business logic of different types of clients (Admin, Company, Customer) were created to access the Coupon System which was created using the Singleton design pattern. A cleanup thread was also used to run once daily discarding expired coupons from the system.

## Web Services

The different clients were exposed to the web through web services and Jersey servlet to handle the AJAX http requests. The unique facade was placed on the session and a Session Web Filter was also put in place to protect against unauthorized access. Wrapper Classes to encapsulate information from the front-end user and Uploading and downloading images services were created too.

## Front End

The templates were written in HTML using Bootstrap and the connection between the Web and the Services was done using AngularJS and AJAX to create a Single Page Application.

## J2EE

In the final stage we added functionality to track the incomes from  companies and customers using JPA/hibernate to create Entity Beans. The income was managed with asynchronous calls to a JMS (Message Driven Bean).