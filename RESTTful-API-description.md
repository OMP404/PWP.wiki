# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>


<li>
The API is for finding the cheapest drinks in bars near the users location. The API could be a part of a larger system which includes a website and a mobile app where you can set parameters for finding the best suited bar for you, e.g. the distance to the bar, price of the wanted drink, how crowded it is etc. This could also be a part of a system that includes table reservations to clubs, browse the bars and clubs' entrance fees, the cloakroom fees and all things related to spending the night out with your friends, while trying to save some money in the progress. Buying drinks from a bar that has a multiple hour happy hour sales vs a bar with no sales can total out to a large savings at the end of the night. 

The API itself gathers available clubs and bars from a given location, with the prices of a drink specified by the user and as a response ranks the clubs and bars by prices of the drinks. The database includes the drink prices, locations of the bars, happy hour duration's etc. which is updated by users through the API. From the list of suggested bars the user can choose the best ranked place, or decide some other bar or club to go to, by looking at the distance to it and prices of the wanted drink.
</li>



## Main concepts and relations
![relations](https://user-images.githubusercontent.com/55877330/215557755-7eb5b883-c696-4a5c-911a-fbb9b4e0e3e9.svg)

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>


</summary>

<bloquote>
Define the main concepts and describe the relations among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be:

"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it.
</bloquote>

</details>

---



:pencil2: As the main purpose of our application is to provide an interactive and customizable basis for interacting with our database. The API provides e.g. POST interfaces for (verified) key-users to add information about new places and sites to be added, this functionality is also being planned to extend to external APIs, for example geolocation based mass-extraction of places.
GET-request will be most commonly used in the user-API interaction where the client price info is being updated.
DELETE request will be suitable for manual deletion by key-users as well as inside logic for maintaining the good quality data (A.K.A. deleting false, and/or misleading info including spam) 


:pencil2: Gathered information is planned to be built up from distinct locations (establishments) under witch a number of relativistically subordinate price points (UPDATE's) from different clients are placed. From this data, an internal logic selects the relevant price-points and at this stage the accuracy of the said data is verified against the nest available information. 
By default, the price UPDATE function is available to all clients, but the underlying logic allows us to control whether the submissions of certain individual users (id, other fingerprint) is substantially inconstant with existing data to the point that formulated cut-off will be used. Rating of said rogue publishers also affects the import of their respected update request, ultimately marking them as spam, thus ignoring price-point update. 

![verifying](https://user-images.githubusercontent.com/55877330/215572929-731fe4e8-d688-4bbb-8f24-c0dac086619b.svg)


---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: A client could be a group of friends that want to find from which local establishment they could buy the cheapest beverages. The client could ask for the bear price information and the API fould provide the table. One possible service could be an company developing an application that recomends a drinking spot. The user could set their drink preference and the application would fetch the bar information from our API after which it could recommend an establishment based on the price of the drink and the distance to the user. The app could ask the API for the drink price table, and the table of establishments that contains the addresses. 



## Related work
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



:pencil2: BARZZ REST API. THe API allows users to retrieve detailed bar and nightclub venue information including bar type, location, amenities, hours, daily specials, and more. The BARZZ API supports both Business and Search requests.  barzz.3scale can be used for registeration to get the user key. As the name suggests BARZZ is a REST API. The API utilizes CRUD so we are dealing with CRUD REST. The API does not utilize hypermedia. This API is utilized by the BARZZ app. The information of this API can be found here https://www.programmableweb.com/api/barzz-rest-api

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Olli Paananen|| 
||Saku Antikainen|| 
||Joose Yrjänäinen|| 