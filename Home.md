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

Kuler, would you mind writing this portion?

### Firebase Development

***

Firebase was an integral tool in this application. We used Firebase Functions to generate a random list derived from set parameters, which allows us to modify it without redeploying the entire app. It also allows us to keep that process off the device, making it more secure from those who would try and alter the results. Anonymous results were then timestamped and sent off to our document based storage with Firestore. We also utilized Firebase configs to store API Keys and other secret information. The client requests these resources before starting their transactions, so an offline use of this application is not possible. Firebase Hosting was also incredibly useful for quick deployment and testing of functionality, when UI was not the most important. It also allowed our sponsor and other users test the Application and find any bugs. 

### Emailing Services and Domain

***

To set up our emailing capability, we used Mailgun as it already had plugin support with Flutter and worked quite well. It's overall usage is quite simple, but does require safe handling of an API key. To be able to send emails to anyone, we were required to provide it with a domain and attach new Hosting documents to it (CNAME, TXT). To do this, we used NameCheap, a popular, cheap and easy to use hosting site. We purchased [projalek.com](projalek.com), which currently hosts the web version of the app. This version is generally more up to date since it can be deployed immediately after any changes. 

### Plugins

***

#### [Provider](https://pub.dev/packages/provider)
Kyler, you were the most familiar with this part. Would you write this one? Thanks. - Ethan

#### [PDF](https://pub.dev/packages/pdf)
Joshua, could you add this? Thanks. - Ethan

#### [Mailgun](https://pub.dev/packages/mailgun)
To use mailgun with flutter, you can use this plugin that greatly simplifies the already existing API options for mailgun.

#### [Crypt](https://pub.dev/packages/crypt)
To encrypt jsons and convert them into a hashkey, we used crypt. It's a neat plugin that does basic functions your computer does for you everyday. 

### Areas of Technical Growth

***
#### Ethan Carter
> Coming into this, I had no flutter experience, and had only used the Firebase's Firestore in a webapp. I had never attempted to do integrate the amount of resources that we had used in this project before. I felt the best in my role architecting the app and managing the project with zenhub. My flutter abilities have improved from non-existent to doable. I don't know if I can put something together in the same amount of time as Kyle, or make it look half as good, but it'll exist. That was good enough for this application. Using a lot of the lessons learned in professional experience before this course, I was able to set up a strong relationship with our sponsor, answering any questions and being consistent with my updates and expectations. My normal work doesn't deal with a lot of pure development, and I'm glad I got this time to do just that, and do it well. 

#### Joshua Stewart
> Lorem Ipsum

#### Kyler Kupres
> Lorem Ipsum

### Software Engineering Code of Ethics and Professional Practice

***

#### Principle x: DESCRIPT

_x.xx Full name_

Description

### Teamwork Reflection 

***

Something something proud

### Conclusion

***

conclusion

#### Major challenges

something something, bad

#### Future Work

 * This project has a lot of integrated services that require maintenance to some degree. The current area of biggest concern is that the Firebase rules need to be updated to only allow read and writes of a certain type. 
 * The Firestore is currently used for write-only. While it possible to search it for transactions, it's increasingly tedious to do so. Some work will be required to either generate a better naming scheme, or make a tool for searching the documents based on their contents. 

#### Keys to success

 * Communicate and start early. You can't start early enough. _- E.C._
 * Plugins plugins plugins. Don't reinvent the wheel. _- E.C._
 * Break down your tasks into the simplest components. Going to integrate a plugin? Add it to your dependencies, try and run it. Find it's simplest function and try and implement, even if that's not what you were intending to use it for. _- E.C._
