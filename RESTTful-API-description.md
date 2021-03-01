# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write your text here*

This Web API provides functionalities as listing nearby events and making reservations for them. Events can be listed by location and each event provides information about their available tickets. The Web API keeps control of the user and event details and keeps count about user's reservations. System also provides more specific information about the events like the schedule and area. Also status for the events and for the reservations are shown and 
manageable by the users. Users are registered by their personal information and the API keeps them controlled as profiles to make the reservation information reliable and trustful for clients.

For RESTful API, it is a web service which uses REST technology. It's commonly used architecture style in communications in terms of web services development. RESTful API uses HTTP requests for managing data. Used methods are GET where data is retrieved, PUT where data is modified, POST where data is created and DELETE where data is deleted.

In case of our Web API – Ticket System – it provides some functionalities to users such as; retrieve events and their information by listing them together when user searches events by wanted location. Users can add and edit reservations online for the events that have available tickets left. Event keeps information that is beneficial for users and organizers. The Web API gives information for users that helps to plan their event schedules and possible other related arranging. User profiles makes the system reliable for users and gives more details for organizers. 

Our Web API is useful for the need of making a market system for events that provide real time information about them. With this API system users can provide information as schedule and location to help then system users to make their arrangements. Also it provides the selling possibility as a market for the event organizers to show customers the upcoming events. System is simple and smooth service with low cost to provide a perfect customer experience.

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text and draw the diagram*

The API is intended to be used by human users via an interface and provide specific functionalities to each user. The environment that the API provides has lists of events and users where users can manage the events.

Events are goods that users can request to make a reservation for or create new ones for other users to make reservations. Every event contains detailed information for the event area, status, schedule, event managers, available tickets for reservations and also the information for the additional resources like locations and reservations.

Available tickets are connected to its parent event and represents the reservation availability of them. Tickets get unique information about theirselves so they are only reserved ones and only for one user. After the reservation ticket becomes unavailable to reserve any other user and it starts keeping a reference to the user who made the reservation.

For completion of a reservation, a user must send a request where a payment of a specific amount of currency will get transferred for the event. Request gets accepted by the event if the ticket is available. Ticket gets its payment status as paid. A request has an event user, a buyer profile and a reference to the ticket that is wanted to be reserved.

Users are agents in the environment in which they perform actions for the events and requests. A consumer user can add or delete reservations for tickets. It has a user profile which contains additional information for recognizing it's person. The consumer user can add, delete and modify his/her user profile details. An event organizer user can add and delete events or modify existing ones. Users can also access the information for the events and additional details without changing them.

Diagram of the concept relations:

![Database diagram](https://github.com/mitjakarki/pwp-speedrunning/raw/master/DataBaseDiagram.png)

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*
API uses

Our developed API – Ticket System - can be used by large number of clients such as; festival ticket system, cinema ticket system, a theater ticket system, a conference reservation system, and so on.

Client – 1: For a festival ticket system, our API is probably the most targeted. In festival ticket systems users are most likely searching their wanted events with location and content. Events are mostly detailed with schedule, availability and additional information for buyers. So a consumer can see the details that are the most important for decision making. Are there tickets left, how much is the ticket and when and where the event will be performed. 

Client – 2: We also think our API would be useful for any ticket reservation types as; Movie theater. In terms of going to movies, people can see the available time slot and the movie and they can reserve the ticket for the movie they prefer. For the theater they set up the events when movies are shown and see how the events get full by viewers.

Also possible ideas may be for having this kind of system for reservations for conferences that have participation fees.


## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

#### Ticketmaster Discovery API:
https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/

The API gives access to a huge database (>230K events) with multiple concert ticket platforms as event sources.
Events can be retrieved by country, keyword, genre, location, date and venue in several different ways (radius, postal code etc.). In addition to just events, the API provides search functionalities for the listed keywords as well. In other words, the user can for example search for nearby venues or occurences of their favorite genre in their holiday location.

Since this is a global service, the API needs to be quite extensive as well to serve all the different user groups and use cases.

This is a REST API. The available HTTP methods are listed in the documentation. In addition, the docs resemble the course exercise materials a lot.

https://www.ticketmaster.com/
The ticketmaster client searches for events nearby a selected location by zip code or area name. Additionally the search can be narrowed by providing the time range or artist or venue name.

Ticketmaster helps to sell event tickets and help to get visibility for the client events. It is also possible to personalize the ticket selling per event. Ticketmaster offers custom solutions for partners.


#### Eventbrite API (additional example):
https://www.eventbrite.com/platform/docs/introduction

Eventbrite API is a REST API as well since its listed interface is HTTP methods POST, GET and DELETE.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|db diagram and finding related work|Eetu Laukka|2h| 
|Writing description|Mitja Kärki|2h| 
|||| 
|||| 
|||| 