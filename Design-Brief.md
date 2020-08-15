### PRJ7: Web Application Design Brief
### Jason A. W. MacDonald
### Nelson Marlborough Institute of Technology

|Contents|||||
|---|---|---|---|---|
|1.|||Executive Summary|3|
|2.|||Introduction|4|
|3.|||User Requirements|5|
||3.1.||General Functionality|5|
||3.2.||Section Specific Functionality|5|
|||3.2.1.|Account Management|5|
|||3.2.2.|Adventure Gallery|5|
|||3.2.3.|Adventure Library|5|
|||3.2.4.|Adventures|5|
|||3.2.5.|Events|5|
|||3.2.6.|Links|5|
|||3.2.7.|Adventure Play|5|
||3.3.||User Requirement Summary|6|
|4.|||Site Goals|6|
||4.1.||Purpose|6|
||4.2.||Short Term Goals|6|
||4.3.||Long Term Goals|6|
||4.4.||Site Goals Summary|6|
|5.|||User Experience|6|
||5.1.||Audience Definition|6|
|||5.1.1.|Content Creators|6|
|||5.1.2.|Adventurers|6|
||5.2.||Scenarios|7|
||5.3.||Competitive Analysis|9|
|||5.3.1.|Chooseyourstory.com|9|
|||5.3.2.|Squiffy and Quest|10|
|||5.3.3.|Twine|11|
||5.4.||Competitive Analysis Summary|11|
|6.|||Site Content|12|
||6.1.||Content Grouping and Labeling|12|
|||6.1.1.|Adventures|12|
|||6.1.2.|Projects|12|
|||6.1.3.|Account|12|
|7.|||Functional Requirements|12|
||7.1.||Frontend|12|
||7.2.||Backend|12|
||7.3.||Database|12|
||7.4.||Other|12|
||7.5.||Functional Requirement Summary|12|
|8.|||Site Structure|13|
||8.1.||Site Structure Listing|13|
||8.2.||Architectural Blueprints|13|
|9.|||Visual Design|15|
||9.1.||Wireframes|15|
|||9.1.1.|Main Layout|15|
|||9.1.2.|Adventures|16|
|||9.1.3.|My Library|17|
|||9.1.4.|My Projects|18|
|||9.1.5.|Project|19|
|||9.1.6.|Chapter|20|
|||9.1.7.|Links|21|
|||9.1.8.|Adventure|22|
|||9.1.9.|Login / Register|23|
|||9.1.10.|Account|24|
||9.2.||Mock-ups|25|
|10.|||Updates|26|
 
### 1. Executive Summary

This report is the documentation for the Analysis and Design phase for a proposed web-application. 
The purpose of this report is to reveal and establish requirements, goals and content for the project and moves into the initial design of the user interface. 

Blazor is the chosen technology for the front-end user interface. The ASP.NET Blazor feature uses a component-based architecture which allows creation of high-level components that can replicate the same functionality in multiple places.

For example, the list functionality required by the store, user library and projects section can use the same adventure list component. The project can also create a generic list component that can provide the base functionality for different lists. For example, a generic list can be used by and adventure list, or chapter list, and those lists can be used by multiple components.

The purpose of the application is to provide an online user-created content platform for Pen and Paper style adventures for children, beginners or those interested in a more casual tabletop gaming experience. It provides a platform for both creation and play of tabletop adventures, where resources such as character sheets and equipment sheets can be uploaded and printed.

The functional requirements revealed are relatively standard for a web application. The design phase of the SDLC would normally define each system in more detail. As Blazor is an unknown technology, the design of these systems will be revealed during the implementation (research) phase. The Design phase will focus on the user interface as a result. 

An additional outcome of the analysis phase has revealed a supplementary focus for the project which will attempt to minimize the learning curve of its users by displaying the right help and information at the right time. This may be through tool tip style help or hidden information panels that can be displayed when needed.

### 2. Introduction
The purpose of the application is to provide an online user-created content platform for Pen and Paper style adventures for children, beginners or those interested in a more casual tabletop gaming experience.

Current options for tabletop gaming often involve large rule-books, mathematical evaluations and a steep learning curve which may be daunting to newcomers and outside the reach of younger adventurers.

Similar gaming genres such as Collectible Card Games like Magic the Gathering, and even the children targeted Pokémon, have expanded and become more difficult to understand. It can be tough trying to keep up with the evolution and mechanical change.

The proposed application will make use of a small sub-set of table-top gaming rules and concepts which will allow users to generate simple pick a path style adventures online, or use adventures created by others.

Players will be able to print off required resources to supplement the game such as character sheets with an area for recording basic stats (health, attack, defense and brains). The users will also be able to print off equipment and item pages which can be cut out, coloured and attached to the user’s character sheet.

Content creators will be able to generate adventures by forming and connecting a range of events, including:
* Story Event: An event which progresses the narrative of the story.
* Decision Event: An event where players will make decisions, the outcome will be determined by the event details designed by the content creator.
* Stat Check Event: Players are required to roll dice and make small calculations to see if they succeed or fail at a provided task and are presented with an outcome.
* Battle Event: Enemies will have a range of stats, and an attribute. Players are able to fight an enemy by rolling dice, adding their personal value to the attribute of the opponent and see if their value is higher than the enemy’s.
* Additional Event: Future development.

Players will be able to interact with an adventure via computer or mobile device. The players will see a description of the event and choices they can make or actions they can perform. Once players resolve the requirements of the event, they can select an outcome, respond to the outcome, and move on to the next event.
 
#### 3. User Requirements
##### 3.1. General Functionality
* The application will need to be available both on desktop and mobile devices.
* The application will cater primarily for one type of user which will be able to use both content creation and adventure mechanics of the application.

##### 3.2. Section Specific Functionality
Users will need to be able to:

###### 3.2.1. Account Management
* Register a new account,
* Login to an existing account, and
* Edit account details.

###### 3.2.2. Adventure Gallery
* View a gallery of available adventures,
* Add adventures to their library,
* Play adventures directly from the gallery.

###### 3.2.3.Adventure Library
* Remove adventures from their library,
* Play adventures directly from their library.

###### 3.2.4. Adventures
* Create a new adventure,
* View a gallery of their created adventures,
* Edit an existing adventure, 
* Add an image to an Adventure, 
* Add resource images to an adventure, and
* Delete an adventure.

###### 3.2.5. Events
* Create a new event,
* View a list of events,
* Edit an existing event, 
* Add an image to an event, and
* Delete and event.

###### 3.2.6.Links
* Create a new link,
* View a list of links,
* Edit an event, and 
* Delete an event.

###### 3.2.7. Adventure Play
* Download and print any resources,
* View and navigate through events, and
* Save current position in an adventure.

##### 3.3. User Requirement Summary
Several of the sections require similar functionality. ASP.NET’s Blazor feature uses a component-based architecture which allows creation of high-level components that can replicate the same functionality in multiple sections.

#### 4. Site Goals
##### 4.1. Purpose
The purpose of the application is to provide an online platform for users to create and play tabletop adventures. 

##### 4.2. Short Term Goals
* Provide an online content platform for basic pen and paper style adventures for children, beginners or those interested in a more casual tabletop gaming experience.
* Provide an introduction to table-top gaming.

##### 4.3. Long Term Goals
* Provide an online content platform for pen and paper style adventures with a range of adventurer levels and difficulties.
* Provide an online community environment. 

##### 4.4. Site Goals Summary
The scope of the application for the PRJ course is limited to the short-term goals with a deliverable providing proof of concept for the use of Blazor in web development.

#### 5. User Experience
##### 5.1. Audience Definition
Although users will be able to function as both content creators and adventurers, each role can be targeted differently in terms of design and usability. 

###### 5.1.1. Content Creators
Content Creators will be able to navigate through the project section of the application, creating, editing and releasing adventures to the store. Content creators are expected to be at the higher end of the age group between 12 and 18 years old.

###### 5.1.2. Adventurers
Adventurers will come from a range of demographics. The adventures will initially target younger children between 8 to 15 years old. It is expected that many adventurers will be introduced to the platform through parents or siblings.
 
##### 5.2. Scenarios

###### John Smith (Play)
John Smith is and avid player among the Dungeons and Dragons Role Playing community. His children Jane and Joe often watch John playing through adventures with his friends and want to play but at ages 6 and 8, the mechanics of the game are too complicated. 

John heard about the platform through a friend and wants to try it out with the kids. He grabs his mobile phone and searches for an adventure. The adventure he chooses requires a few resources:
* Some printed character and resource sheets,
* Coloring in equipment,
* Scissors, and
* Glue.

John collects the items required and gathers the young adventurers. As they sit down to play, John starts the adventure on the application, reading out the narrative. John then clicks the button to the next event, which explains how to set up for the adventure (Naming characters, sorting stats etc).
The team then set off into the unknown.

Because this is the first time using the application, John has to look up the help system to make sure he is completing stat checks and decision events correctly.

Around an hour later, the kids are getting a little restless and John decides they will have a break for a while and head out for a bike ride, and they can pick up later where they left off.

##### Notes:
* The adventures displayed in the store and user libraries should provide a description of the adventure with a list and links to the required resources. This could be displayed directly on the card or within a new ‘page’.
* A help section should be provided for each event to provide contextual help. This could be hidden until a button is clicked.
* Adventure progress should be recorded so users can leave and come back to the same point of their adventure.

This functionality will require the user to be logged in. As John started an adventure directly from the store page, a notification requesting John to login should be provided, and the adventure added to his library. If John does not have an account or doesn’t want to login, the application should prompt John to create an account to save progress or skip to continue without the ability to save progress. 	

###### Jane Doe (Creator)
16-year-old Jane Doe has decided to create an adventure to share with her friends. She has played around with the application before so has an account and is familiar with the layout. She starts a new project and enters the details.

Jane then creates the first chapter, entering the title, description and uploading an image. But Jane isn’t happy with the image and changes it before deciding that she doesn’t want an image on the first chapter and removes it.

With the narrative finished for the first chapter, Jane creates a new link which will take the user to chapter two. Unfortunately, Jane hasn’t created chapter two, so she is unable to select it from the list of chapters to connect the link to.

Jane is able to create and connect the link to a new chapter directly from the links page.

##### Notes:
* The image functionality should include uploading, changing and deleting images.
* A list of chapters should be included in the links section where the user can select a chapter as the target for a link.
* If the user hasn’t created the chapter that a link will be connected to, they should be provided the option to create and link to a new chapter directly from the links page. This stops the user from having to navigate out to the main project to create a new chapter and navigating back to the chapter links to connect later.
 
##### 5.3. Competitive Analysis
Competition for the RPG or Interactive Story space comes from a range of angles. This analysis will focus on the digital angle which includes both websites and applications.

###### 5.3.1. Chooseyourstory.com
Chooseyourstory.com is an online interactive fiction website which allows users to create and play single player adventures online.

The site design is a little dated, lacks responsiveness and does not respond to changes in screen size. The project requires:
* A desktop experience for content creation, and
* A desktop or mobile experience for adventuring.

The site provides a wide range of help and resources through a list of links. This is bulky and may take time to find required information. Contextual help could filter information for the user and reduce the initial learning curve. Contextual help could be applied for both content creation and adventuring.

The website includes a community forum for users to share ideas and request or provide help. The community aspect is outside the scope of the current project but should be evaluated for future work.

         
*Sourced from: https://chooseyourstory.com/Forums/Search.aspx*
 
###### 5.3.2. Squiffy and Quest
Squiffy and Quest are applications designed to allow users to create and play choose-your-own style adventures. Squiffy is a very lightweight editor and Quest is a more comprehensive application which allows navigation, interaction and inventory systems.

Squiffy is essentially a custom markdown editor which has a small learning curve but is also very limited. This can be a good option for a small interactive story but would become difficult to manage at a larger scale.

Quest has a far greater learning curve but provides the ability to create comprehensive text adventure games as well as interactive stories.
 
###### 5.3.3. Twine
Twine is an interactive story generator with a visual drag and drop system and Markdown editor. Twine is very simple to use, and its visual system makes it ideal to create and manage non-linear stories with many branches.

A visual representation is outside the scope of the current project but should be evaluated for future work.    

##### 5.4. Competitive Analysis Summary
There are many websites and applications that provide functionality which would benefit the project, such as:
* Community Environments,
* Visual Structure Management Tools,
* Custom Markdown Editors, and
* Range of help and tutorials.

Most aspects are outside the scope of this project but should be considered for future work. 

The competitive analysis revealed there is a range of learning curves for each system. The project will focus on minimizing this curve by providing contextual help when and where it might be required. Examples include pop up and hover information and expandable help details for both creating and playing through adventures.
 
#### 6. Site Content
##### 6.1. Content Grouping and Labeling
The initial application will contain three main content groups, adventures, projects and accounts.

###### 6.1.1. Adventures
* Adventures: A gallery of complete adventures that have been released.
* My Library: A gallery of adventures a user has added to their library.

###### 6.1.2. Projects
* My Projects: A gallery of released and unreleased adventures created by the user.

###### 6.1.3. Account
* Account Information: Basic account information for the user.

#### 7. Functional Requirements
##### 7.1. Frontend
* Reactive frontend interface,
* Form validation,
* Markdown compilation,
* Image browsing and uploading, and
* Pagination.

##### 7.2. Backend
* Communication with client, and 
* Communication with database.

##### 7.3. Database
* Account details,
* User library details,
* Store details, and
* Adventure details.
- Events
- Links
- Images

##### 7.4. Other
* Image storage.

##### 7.5. Functional Requirement Summary
The functional requirements revealed are relatively standard for a web application. The design phase of the SDLC would normally define each system in more detail. As Blazor is an unknown technology, the design of these systems will be revealed during the implementation (research) phase. 

#### 8. Site Structure
##### 8.1. Site Structure Listing
- Home
- - Adventures
- - - Adventure (Play)
- - My Library
- - - Adventure (Play)
- - My Projects
- - - Create / Edit Project
- - - Create / Edit Chapter
- - - Create / Edit Link
- - Login / Register
- - -Account

##### 8.2. Architectural Blueprints
The diagram below illustrates a high-level view of the applications architecture. The application uses a very flat architecture with exception of the Project section. Content creation is separated into cascading sections which allows creators to focus on one aspect at a time and enables implementation of contextual help at each level.

The following diagram also includes the components that will be required for each ‘page’. This reveals several components which could be reused throughout the application, including:
* Filters,
* Galleries,
* Pagination, and
* Generic Lists.
 
*The grey background indicates the component uses a form.*
 
#### 9. Visual Design
> see project document
 
#### 10. Updates
Back buttons
Navigation buttons to go back need to be implemented in several areas. This will require a cancel option and a save and close option.
	



