# Ethan Carter - Journal

### 09/05/2020 - .25 hours
Team communications and setting up meeting with Dr. Byrnes

### 09/08/2020 - .5 hours
Meeting with Dr. Byrnes and the rest of the team

### 09/10/2020 - 2.25 hours
Met with the team to finish the prospectus and begin setting up the project

### 09/11/2020 - 1.50 hours
Built android studio, got the AVM running. Set up tasks on Zenhub.

### 09/15/2020 - .5 hours
Prospectus meeting and set up new Slack channel.

### 09/16/2020 - 3.00 hours
Worked on sorting out all my build issues. Set up Dart, Flutter and Java SDK, working on accepting android studio licenses.

### 09/19/2020 - .5 hours
Time spent and receiving communications and other documentation. 

### 09/20/2020 - 6.5 hours
Sorted out my build issues and documented steps to build in the README. Met with the team to do a feasibility study. Tidied up our presentation and added presenters notes, and created a unifying theme and logo for the future. 

### 09/21/2020 - 2.5 hours
Helped Josh get his build up and running, and then worked on hosting the project as a webapp.

### 09/22/2020 - 5 hours
Prepared some notes and met with Dr. Byrnes and the team to go over progress, a technical overview and get some feedback. Updated the mock up design based on feedback and tidied up the feasibility presentation.

### 09/23/2020 - 2.5 hours
Added firebase to project, created a projalek account for it and shared it with the team. Made some presentation changes and presented the project to the class.

### 09/29/2020 - .75 hours
Met with the team to go over the backlog and assign tasks to each other as well as organize them by sprint. 

### 09/30/2020 - .5 hours
Got the color scheme details to Kyler.

### 10/4/2020 - 5 hours
Got firebase and firestore functions running and connected it to the app. Updated the sprint report to reflect my work.

### 10/6/2020 - 2.5 hours
Met with Dr. Byrnes, reworked our zenhub and project management to be more intuitive and friendly. Broke up tasks and set up better tracking. 

### 10/11/2020 - 3.5 hours
Added all base pages and routing between them, at the cost of undoing some previous merges. 

### 10/12/2020 - 2 hours
Worked on some bugs with routing and deployment issues, started making settings page content

### 10/14/2020 - 2 hours
Kept working on the settings page, got stuck with some state items and passing values back and forth. 

### 10/16/2020 - 1.5 hours
Wrapped up settings page, put in a ticket for making a state manager in milestone 3. Started getting into firebase functions and getting those hooked up properly. 

### 10/17/2020 - 1.5 hours
Added some basic functions, made sure they work. Added a billing account (blaze plan).

### 10/18/2020 - 9.25 hours
Added a report page, connected the form to a fire base function and sent filtered data to the report page for display. Created a report Model for future use, as wall as a mapping service for pulling jsons from an API in the future. 

### 10/19/2020 - 2.25 hours
Worked on deploying to web before presentations, ran into firebase versioning issues.

### 10/21/2020 - 2.5 hours
Had a small update with Dr. Byrnes, went over Sprint 3 with Kyler and added tasks, figured out firebase versioning for web deployments. Make sure all your imports are coming from the same firebase version!!! And you need to manually import each service that you intend to use. Updated meeting documents, deployed web version, and made a google form for people to record issues they met. 

### 10/22/2020 - 1 hour
Got firebase data posting ahead of our meeting with Dr. Byrnes

### 10/23/2020 - 2 hours
Did some PR reviews for Kyler and merged the history functionality with my own backend changes, this took awhile. Gotta rebase next time. Had a capstone meeting with Dr. Byrnes (moved from Tuesday to Friday for this iteration) where we covered a broad range of topics.

### 10/26/2020 - 1 hour
Ran a flutter deploy and ironed out a few bugs. New features and bug fixes have been pushed to staging. 

### 10/27/2020 - 4.75 hours
Setup our email services with MailGun, met with Dr. Byrnes to go over the project lifecycle and his first steps to getting an MSA and SoW setup for later parties. Had a team meeting to go over our major objectives and get all milestone tasks assigned. Should have happened last week, but midterms were blocking us. Added hashing functionality to push unique hash codes to the db.

### 11/01/2020 - 2 hours
Wrapped up our Sprint 3 report, finished and deployed email validation on the backend and frontend.

### 11/03/2020 - .5 hours
Met with Dr. Byrnes and did some documentation. 

### 11/04/2020 - 2.5 hours
Merged PDF and email services so that emails can contain attachments that we generate. Fixed an email validation bug.

### 11/05/2020 - 4 hours
Did some PR Reviews, met with Kyler and Josh and we went over tasks and the roadmap for Sprint 4. Got started on some of my tasks. 

### 11/11/2020 - 1 hours
Ran some people through the app and got some feedback. Verified their issues on my end. Added these issues as bug requests. 

### 11/12/2020 - 1 hour
Finished the FAQ getter in the DB Service for the help page. 

### 11/13/2020 - 2 hours
Worked on adding CI/CD

### 11/20/2020 - 12/1/2020
Out with a mild cold and simultaneous lower back injury.

### 12/1/2020 - .5 hours
Met with Dr. Byrnes to go over end of project expectations.

### 12/2/2020 - 1.5 hours
Met with Kyler, we restructured our Kanban and setup end of project tasks, as well as finished some bug issues. Got started on unit testing. 

### 12/3/2020 - 3.5 hours
Wrote some unit tests, and explored attachment and database testing. This is harder to implement, so we may put in only 1 test for each of these to show that they work. This also bring up the issue of firebase rules, which will need to be updated promptly to only allow access given the content of data (we don't have a user system).

### 12/4/2020 - 4.5 hours
Built up a mostly working pipeline for android deploys with Github Actions. There's a lot of trial and error, but it's made more annoying that I am not the owner of the main repository, and must fork to include updated commits from the team. 

### 12/6/2020 - 3 hours
Began implementing a hotfix for a minor issue on the email entry page (make it skip if an email exists), and prepared the abstract statement for the team. 

### 12/7/2020 - 1.5 hours
Worked on the pipeline issues. Still running into issues building out a bundle due to issues with keytool. May need Kyler's help on this. 

### 12/8/2020 - 4.5 hours
Had a meeting with Dr. Byrnes where we went over the last few things that are needed, and transferred billing over to his name. Setup a namecheap domain for extended emailing services, updated DNS records and am still waiting for those to propagate before continuing. Prepared some code to test and push once the email service is online. Continued looking into issues with the pipeline bundling, may have to do only apks for now.

### 12/9/2020 - 2 hours
Worked on the final presentation and getting resources buttoned up from the team. 

### 12/11/2020 - 2 hours
Resolved DNS issues with the domain, and updated the emailing service to utilize it. This finished the last major requirement, which is to be able to send emails to any valid email.

### 12/16/2020 - 6.5 hours
Wrapped up final documentation, got the team together and ran the presentation.

# Total Time - 109.00 hours