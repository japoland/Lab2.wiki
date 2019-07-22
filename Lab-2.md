### Introduction: Lab 2 Report

### Objectives
* Create a MEAN stack application 
* Allow a user to register 
* Save registration information
* Keep user logged in between page visits
* Have pages that can only be seen by a user that is currently logged in
* Change screen output based on login status

### Approaches/Methods
* Used Mongodb, Express, Angular, and Node to create web application in WebStorm
* Attempted to modify code from MEAN stack application on ICP7
Workflow
* Created index.html page that allowed user to enter First Name, Last Name, Email, User Name, and Password.
https://github.com/japoland/Lab2/blob/master/Lab_2/MEAN_Stack_App/images/index.jpg
* User can enter information and click Create Account button.
https://github.com/japoland/Lab2/blob/master/Lab_2/MEAN_Stack_App/images/register.jpg
* Welcome information is then displayed including Account Details button and Logout button. I used ng-show and the user.status field to show\hide the information.
https://github.com/japoland/Lab2/blob/master/Lab_2/MEAN_Stack_App/images/welcome.jpg
* User can click on Account Details button and it will take them to the account.html page where the First Name, Last Name and email address should be viewable. The back button returns the user to the login screen.
https://github.com/japoland/Lab2/blob/master/Lab_2/MEAN_Stack_App/images/account_details.jpg

### Datasets
* No specific datasets were provided. I attempted to reuse code from ICP7 and modify and add to the code to complete this task.
### Parameters
* I created variables for first name, last name, email address, username, and password. I also created a variable for status. 
* I created functions for validating the user and logging out.
 
### Evaluation & Discussion
* My http post requests were successful and I was able to save a user’s registration information to the Mongodb.
https://github.com/japoland/Lab2/blob/master/Lab_2/MEAN_Stack_App/images/mongodb.jpg
* My get requests were unsuccessful. I tried repeatedly and I’m not sure why they aren’t working. I was not able to display the user’s information on the Account Details screen without a successful get request. I was also unable to validate a user’s email and password. I tried following tutorials and looking at sample code online and the ICP we completed in class, but the solution is not clear to me.
* My intention was to allow the user to modify the account details and save the updated data from the Account Details screen.
* I was unsure how to keep a user logged in between page visits. I created a status “true” when the account was created and intended to change the status to “false” when the user logged out. The welcome information and account details button were to be visible based on the value of the status field. 

### Conclusion

The Lab 2 Task 1 functionality is partly complete. A user is able to register and the application saves the information. The screen display does change after the user logs in and another page is available after login that wasn’t available prior to login. 

