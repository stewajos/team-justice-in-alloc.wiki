[Test plan](https://docs.google.com/document/d/17VulEi47IJB3x1e-cNGJ_IjGA57DrR2_KFr16kPQnc8/edit#)


Team Justice in Allocation
Kyler Kupres
Ethan Carter
Joshua Stewart


 
 
Table of contents
 
Analyze the Product	3
Define Scope of Testing	4
Identify Testing Type	4
Document Risk & Issues	4
Suspension Criteria	6
Exit Criteria	6











Analyze the Product
Who will use the Application?
Ideal end users are Medical professionals. But does not stop there as it may be used in many situations to avoid many bias toward any group
What is it used for?
Alek is a non-bias fully randomized resource allocation app that will allow users in the medical field to randomly allocate scarce resources to those that need it. During this time of Covid-19 spreading around the world, we have seen unprecedented needs for scarce medical resources. It has been found that the most ethical way to handle this dilemma is to allocate resources in a completely random way. This would be done to avoid any biases / transgressions that may fuel a person to supply these resources to one party over the other despite being in the same situations. Our initial audience is the medical field but the application of this could be used for many related situations.
How will it work?
Randomization algorithm. The algorithm will not be black box
What are software/ hardware the product uses?
This is an application intended for IOS and Android applications as well as a web application that will be available.
 
 
 
 
Design the Test Strategy
Define Scope of Testing
The scope of testing will encompass the usage of outside tools such as mailgun and firebase calls within the application. We will be end to end testing. 
Identify Testing Type
Unit Testing
Unit tests support functional tests by exercising the code that is most likely to break.
System Testing
System testing is testing conducted on a complete, integrated system to evaluate its compliance with the specified requirements.
UAT testing
UAT actual software/app users test the software to make sure it can handle required tasks in real-world scenarios.
Document Risk & Issues
HIPPA
There is no storage of sensitive data so there is no need for this. But in the future there is a decision to store any personal information there would need to be the inclusion of HIPPA 
Repeated use
We will address the issue of users repeatedly running the same set of data to get they’re desired results. 
 
 
 
 
Define the Test Objectives
Successfully sends email 
Once the allocation has be decided a PDF should be sent to the specified email
PDF creation
There should be a PDF generated for the selected results
The PDF should have the correct number of :
Users
resources
Limited input fields
Not all input should be accepted in the criteria. No alpha characters.
The email field on the first page should only allow a valid email address (i.e @something.com)
History preserved 
Once a test has been completed there should be a new entry on the history page that corresponds to the previous results. This should hold true on multiple runs.
Selection of correct # of users
# of users to be selected and are selected should be the same. 
The correct parameters must remain true throughout the process of selection. 










Define Test Criteria
Suspension Criteria
When a defect is found that does not allow further testing
Unavailability of external systems(Firebase, Mailgun) 
Exit Criteria
Submit allocation and PDF id generated and sent to associated email with the allocation showing up in the history tab. 
Resource Planning
Human resource
 
Test Manager
Manage the whole project

Define project directions

Acquire appropriate resources
Tester
Identifying and describing appropriate test techniques/tools/automation architecture

Verify and assess the Test Approach

Execute the tests, Log results, Report the defects.
Developer in test
Implement the test cases, test program,
 
System resources
 
Computer
Allows connection to internet
Phone
Allows connection to internet
 
Plan Test Environment
 
Schedule & Estimation
 Schedule Estimation is an indispensable activity performed on the project planning phase. By this activity we aim to give a maximally accurate appraisal to the project timeline. Schedule estimating is composed from putting in order and estimating durations of the smaller schedule elements, such as activities or task
Due to the constraints of the course the Estimation will be the semester. Our initial estimation is that  a minimum viable product will be completed in late November. The remaining time will be used to polish the application as well as deploy the application. 
Determine Test Deliverables
A fully functional application is to be delivered that passes the determined test criteria. 

