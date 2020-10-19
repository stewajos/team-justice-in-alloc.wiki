# Sprint 2 Report 
_Prepared by: Kyler Kupres, Ethan Carter, Joshua Stewart_


## Intended Progress 
**Kyler Kupres** - Create the main home page, allocation page, and get all list functionality working as it should. Also should have worked on the saving of calculation history.

**Ethan Carter** - I set up navigation between pages, connected the app to the back end, worked on the result page and settings page. Our zenhub and general project management was not set up correctly either, so I reorganized the sprint plans. 

**Joshua Stewart** - Create the help page, and research/rough draft the Testing plan


## Progress Reflection

**Kyler Kupres** - Finished all tasks except for the saving of history although a history list is all set up and ready to be populated. I managed to save to shared preferences but am waiting for the API side to work before continuing - likely going a different route. Almost completed the home page / allocation page although there are quite a few bugs still in place. Here are some of the pull requests I did: 

Allocation page - https://github.com/stewajos/team-justice-in-alloc/pull/65#issue-503596491
History page - https://github.com/stewajos/team-justice-in-alloc/pull/67#issue-503631519
Home page - https://github.com/stewajos/team-justice-in-alloc/pull/63#issue-503491375

**Ethan Carter** - I felt like I accomplished most of what I set out to do. A long the way I learned a few things that I wish I had known when starting this project, but we have time to implement those better solutions now. 

**Joshua Stewart** - I made a great deal of progress on the testing plan but made little progress on the help page. 

## Problems Encountered

**Kyler Kupres** - Having issues where the list is not accurately updating when an item is deleted. There seems to be an issue with what pages I have set as stateful / stateless and I will continue to mess with these until things work out. There are also some padding / overflow issues as well as bugs that will get addressed later. 

**Ethan Carter** - Navigation at first was set up quite awkwardly, and in some ways still is. We also don't track the state of certain variables properly, so incorporating something flutter redux will allow us to solves these problems.

**Joshua Stewart** - Never drafted a Test plan before but this is a bit more confusing than I thought. there weren't many references in this case for what I was doing so I had to make do with the resources I had. 

## Projected Progress 

**Kyler Kupres** - If the API does not get in that will be the next huge step, I will be helping to get that all hooked up to their respective screens and pass the data to whatever is needed. I will be working on getting the history all set up without temporary data and will also be working on getting the iOS Firebase settings all figured out. Next tasks will include bugs and improvements on what is in place. 

**Ethan Carter** - I expect to implement some type of state management and get the history functionality usable by the end of the next sprint. Our next sprint is also going to start taking feedback from our client, so we will be looking to incorporate a release schedule after this as well. 

**Joshua Stewart** - The testing plan needs to be updated as well as the minor quality of life and UX improvements on the project. I will be taking on a bigger development role in the next sprint. 

## Update of burn down chart

This sprint was pretty overloaded in comparison to the rest, which can be seen in the velocity chart. Overall it still follows more of a cliff format where some of the bigger tasks didn't get wrapped up until the end. 

[img](https://github.com/stewajos/team-justice-in-alloc/blob/dev/burndowns/milestone2.png)

## Teamwork Reflections
**Kyler Kupres** - Tried to do as much as I could on this as I really want to make progress. Assigned tasks to others although I feel that we should have been in communication a bit more than we were despite the progress we made. There were some fixes put in that did not have work items made and I should have done so in order to track everything as best as possible.

**Ethan Carter** - I felt as a team we were all aware and ready to put in the work up front, but a lot of efficiency got lost on where that work was put in. Re organizing the Kanban board helped me personally, and I think that should be our primary mode of communicating what's going on. We had a small chat about the changes that were made, how to take on tasks and measure them. 

**Joshua Stewart** -  I really feel like being ill for a week really affected my progress and I ran into a variety of issues than impacted my team. I did my best to try to catch up on the work expected of me. 

## Conclusion 
Overall, this was a pretty successful sprint. We set out to deliver an MVP, and we did precisely that. There are a few process optimizations that we intend to implement in the coming weeks to make the next sprint better, but overall its worked out. 
