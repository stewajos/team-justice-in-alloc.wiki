_Prepared by: Ethan C. Joshua S. Kyler K._

### Abstract

***

The current world of applied ethics in medicine offers a wide variety of contest on how limited resources should be allocated. Whether it is by the purse of the individual, the amount of dependents, their age and demographic, their likeliness to contribute to society and overall social points, most can agree there isn't a level playing field that makes this choice come easy. That's where Project Alek comes in as a neutral, white-box solution that is random in it's selection. 

Project Alek is a mobile app that aims to allow its users to randomly choose individuals from a population, given an amount of limited supply. Built in Flutter and integrated with Firebase as well as a variety of other resources, it allows each allocation run to be verifiable and provable in a reasonably assured manner. It accomplishes all the major goals that were laid out at the start of the project; lightweight, email integration, verifiable results and effectively allocates resources in a random way.

### Introduction

***

Project Alek was designed with the medical field in mind as Covid-19 has hit the world and scarce amounts of ventilators and other supplies are needed to maintain the health and livelihood of people. This does not mean that it is limited to this application. We designed this application to work under any situation where things need to be distributed in a way where there is no applicable bias. A list is generated with user-inputted names or potentially auto-generated id's. These lists are used to randomly pick an amount of data depending on how much of a resource is available and is then displayed to the user. A PDF with the report data is also automatically generated and sent to whatever email was provided at the start of the application. Firebase is implemented as well and stores a specific hashkey for a run which is displayed to the user at multiple points. This hashkey is unique and insures that a specific run of the data cannot be replicated without having an entirely different hashkey. Local history functionality displays the last runs with the list generated and this hashkey is displayed there as well.

### Project Alek

***

Description

### Flutter Development

***

Description

### Firebase Development

***

Description

### Emailing Services and Domain

***

Description

### Plugins

***

#### Provider

#### PDF

#### Mailgun

### Areas of Technical Growth

***

### Software Engineering Code of Ethics and Professional Practice

***

#### Principle x: DESCRIPT

_x.xx Full name_

Description

### Teamwork Reflection 

***

We had some turmoil due to personal matters that did interfere with the progress of the project but also were very forthcoming about things going on in our personal lives that allowed us to support each other in the project. this gave us an idea of what was reasonable to expect from each team member. Due to varying skills, we weren't able to contribute the same amount of work but did contribute the same amount of effort to the project which gave us a great project in the end. 

### Conclusion

***

conclusion

#### Major challenges

We had some sicknesses / other personal matters that drove our development ability down quite a bit. This was partially countered by the sheer amount of work we all did early but it was still a challenge towards the end of the development cycle. 

Another challenge we had was the overall challenge of learning Flutter. Now that we have worked on this application for awhile there are some aspects of the application that definitely could have been done in a way that would have been even better than it already is. This includes things that were coded in an overly complicated way when it really didn't need to be. It caused some issues with widgets resizing properly / aligning with what the design was supposed to be.

#### Future Work

This project has a lot of integrated services that require maintenance to some degree. The current area of biggest concern is that the Firebase rules need to be updated to only allow read and writes of a certain type. There are some flaws with the UI and some small bugs that cause the keyboard to act weird, but otherwise the application itself is fairly simplistic. 

#### Keys to success

Communicate and start early. You can't start early enough. We had the benefit of starting this project early, which meant that things got done much sooner than they would have otherwise. We ran into some issues later on in the semester and that early start saved us from having to catch up on a lot of work. 

Research is also incredibly important for a project like this. Flutter itself was a hurdle for some of our teammates and that is without all the plugins that we had to use. Being able to accurately search for information saved the team a large amount of time when trying to find solutions. 