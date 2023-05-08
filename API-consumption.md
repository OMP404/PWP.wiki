# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
Our client is a simple GUI application created with [Python](https://www.python.org/) and [CustomTKinter](https://github.com/TomSchimansky/CustomTkinter) library. The application allows to use the API to display all bars and drinks available, and modify them (edit & delete). The application also prevents the user from entering any non-fitting information to the bars or drinks (e.g. a string for the price of the drink) and warns the user from such errors. In the case of a error happening with the API or database, they will be displayed to the user with the corresponding reason for the error.

The client is an easy way of looking through the prices of nearby bars in the Oulu area, and to see where are the cheapest drinks and cocktails. Users can also update the database with new drinks and updating old ones for everyone else to see. 

The functionality provided by the API are:
  - GET: for fetching all the bars and drinks from the database
  - POST: for creating a new bar or drink into the database
  - PUT: for editing a bar or a drink in the database
  - DELETE: for deleting a bar or a drink from the database

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>
---


![Use case diagram](https://www.imagehost.at/images/2023/05/08/Blank-diagram.png)

---
In the cases above, User X uses GET, followed by POST, to add the bar to the database using the API, and then with PUT, the user updates the database.
User Y then uses GET, to check available bars and drink prices, followed by a decision to go to a bar that is cheaper than others.
---

## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*


<img width="350" alt="client1" src="https://user-images.githubusercontent.com/55877330/236812679-45dc2c6e-5364-482d-9319-bc6c1e76046a.PNG">
<img width="350" alt="client2" src="https://user-images.githubusercontent.com/55877330/236812681-8f659e68-49e5-469d-92f2-6291512e20f1.PNG">
<img width="350" alt="client3" src="https://user-images.githubusercontent.com/55877330/236812684-fc838f75-8e6b-4da1-a8cc-98064910df45.PNG">


---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*
![client](https://user-images.githubusercontent.com/55877330/236810802-e47ad67b-a58d-4013-8518-30047c589846.png)


## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

### Installation

Use the package manager to install the requirements for the client.
```bash
pip install -r requirements.txt
```
### Usage

Make sure the API server is running with a working database before proceeding.
In case the server is being run on a non-local server, change the **"BASE_URL"** on the top of **main.py** -file accordingly.
After the server is up and running, simply run the client with python file **main.py**
```bash
python3 main.py
```



---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

:pencil2: Most important goal set by us in he making of the auxillary service was that in the context of this project is to show the usage of the main BAR API and workings how it can be used in practice in another (simple) API. 
In practice, a GET request can be sent to the auxillary /topdrinks API and the response will grant user with a response generated from information from the main BAR API, regardless of the location of this auxillary API.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: 
![aux_service](https://user-images.githubusercontent.com/55877330/236668280-88e463c4-2f0a-4497-a0a0-a05dd8be1b55.svg)
![auxillary](https://user-images.githubusercontent.com/55877330/236810671-5b9db6ac-2617-4d97-9b79-44aabea0166d.png)


---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

### Installation of auxillary service

To install depencencies:
|**Depencency** | **Version**|
|:------: |:----------:|
|Flask|2.2.2| 
|Flask_Caching|2.0.2|
|Flask_RESTful|0.3.9|
|Requests|2.30.0|
|Werkzeug|2.2.2|

```bash
pip install -r requirements.txt
```

### Usage

Make sure the API server is running with a working database before proceeding or at least know where its currently hosted.
You don't have to host it yourself, as this aux API is meant to use the main BAR API to show its capabilities.

Simply cd to directory & run python file **main.py**

```bash
cd resc
python main.py
```

you can specify address and port by:

```bash
python main.py address port
```

after running this service you can GET request for example http://ip:port/topdrinks/1 to get the best tip for evening refreshments.


:pencil2: *Do not need to write anything here. Implement your service*

---
### Demo
---
Youtube link:
https://youtu.be/Cnwz5U6APD4
---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Olli Paananen|| 
||Saku Antikainen|| 
||Joose Yrjänäinen|| 