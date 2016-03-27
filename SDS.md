#SDS - Software Design Specification
_________________________________________________________________________________________________
###[SDS](../../raw/master/docs/SRS.docx) - in hebrew
_________________________________________________________________________________________________

##Introduction Document Goals

This document specifies the formats in which we manage the system architecture.
The purpose of this document is to organize the system diagrams, working on the charts assists in planning the various system components, interfaces and relations between them.
Distribution departments – building the relations between the departments as simple as possible.
Connections between the different layers - database, logic, users, GUI interface. 
 
####The main objectives: 
- Preparation for clear implementation code.
- Assistance in division of implementation tasks between the team members.
- Assistance in analysis of the designs' correctness. 
- Avoid coding cumbersome.
- Planning the system behavior to be organized and efficient. 
- Emphasis on developments advised to be of thought preceding the implementation. 


####Diagrams included in this document:

**1. Deployment Diagram:**

The diagram describes the connection between the hardware components and software components.

**2. CRC Cards & Class/Object Diagrams:**

Class diagrams are static diagrams describing the systems' structure by presenting its classes, their features and the relations between the classes. The diagrams' two main purposes: general conceptual modelling of the systematics of the application, and translating the models into programming code for detailed modelling.

**3. Sequence Diagrams:**

The sequence diagram uses UML to describe the way the system makes a process. 
Sequence diagrams intend to describe a process and explain how the system and its components perform this process. 


####In addition, the document consists of:

- Data retention - how to save the data and the type of files the system will keep. 
- Non-functional requirements – we will explain how the design meets the requirements.
- Risk management – we will present a table reviewing the risks that may arise during the project. We will discuss the severity of the risks' impact on the project, the probability that the risk will occur, and describe the steps we will take in lowering the risk and dealing with the risk should it occur.
- Product documentation - documentation is scheduled to be delivered with the system and contains user manual.

##Main Product Features & Capabilities
| |Primary capability|Degree of risk if not done|Brief description|
|:---:|:---:|:---:|:---|
|1|Login|medium|Managers, volunteers, bakers and visitors are able to login – each according to his/her kind. The user type is important - each type has different options.|
|2|Logout|low|Managers and donors are able to logout.|
|3|Registration|high|Every user needs to register. Managers will have to put in a key number in order to be recognized.  Donors must enter their personal information to be inserted into DB.|
|4|Donor database|high|The managers are able to view the donors DB and keep in touch with them.|
|5|Inventory update|low|Managers, volunteers and bakers are able to update inventory (lack of equipment etc.)|
|6|View volunteer and bakers shifts|medium|Managers, volunteers and bakers will be able to view the donors shift arrangement (who's shift it is and when, who should bake a cake and when etc.)|
|7|Request shift|low|Volunteers and bakers will be able to view the needs of the system and request a shift according to that.|
|8|Visitors' book|medium|Managers and donors will be able to view the visitors' book – nice things written about the organization, the visitors will be able to add their own experiences and good words.|
|9|Send and view messages|high|Managers will be able to post messages on site for the different type of donors. The donors will be able to view the messages.|
|10|Send email|low|Managers will be to email the donors directly from the site.|
|11|guidebook|medium|Volunteers will have manuals for the machines and the bakers will have different kind of guidance and instructions.|
|12|Update personal information|low|All registered to the site will be able to update their personal information. In addition, they will be able to indicate active\inactive.|
##Related Documentation

- [Risk Management](https://github.com/alonaya/Pina-Chama/wiki/Inception#risk-management)
- [user manual](https://github.com/alonaya/Pina-Chama/wiki/User-Manual)

##UML Modeling

##Deployment Diagram

This diagram shows the use of the Mongo DB in which all the relevant data is to be stored. 
The application will consist of a user interface, logic class, connection to DB and connection to email service. 

![Deployment Diagram pic](https://raw.githubusercontent.com/alonaya/Pina-Chama/master/docs/Deployment%20Diagram.png)

##CRC Cards & Class Diagrams
This diagram shows the CRC cards presenting the main classes that will be on site.
The content of the cards shows the class's area of responsibility.

The diagram expresses the system's structure by presenting its classes, their features and relations between the classes.

According to the diagram, you can see there are four classes that inherit from the user.
Classes: Bakers, Volunteers, Managers implement the classes - Donors Arrangements, Manual. Each class implements different methods according to its needs and capabilities.
All four classes inheriting from the 'User' use the guestbook, each one according to its authorization. Guests have authorization to use all methods of the class. Rest of the classes are only able to view. 

* There may be changes / additions.

####Class Diagram:
![Class Diagrams](https://github.com/alonaya/Pina-Chama/raw/master/docs/class diagram.png)
####CRC:
![CRC](https://github.com/alonaya/Pina-Chama/raw/master/docs/CRC.png)

##Behaviour : Sequence Diagrams
####1 - Publishing a new message:
![Sequence Diagram 1 pic](https://github.com/alonaya/Pina-Chama/raw/master/docs/Sequence%20Diagram.png)
####Steps:
1.	Login to the site - manager connects to the site.
2.	Manager continues to homepage.
3.	Manager requests to add a new message.
4.	The class (messages) receives the message and for whom it is intended.
5.	Testing is performed whether all fields are completed properly; the Manager is informed of approval or rejection.
6.	The class (messages) – enters the message into the database, where the message is saved in the correct table.
7.	The message is added successfully to the database.

####2 - Update Lack in stock:
![Sequence Diagram 2 pic](https://github.com/alonaya/Pina-Chama/raw/master/docs/Sequence%20Diagram%202.png)
####Steps:
1.	Login to the site - the Volunteer / Manager / Visitor connects to the site (login).
2.	User continues to lack in stock page.
3.	User requests to add missing items to lack in stock page.
4.	The class (LackInStack) receives the the product name, quantity and other notes.
5.	Testing is performed whether all fields are completed properly and user is informed of approval or rejection.
6.	The class (LackInStack) enters the missing product into the database, where it is saved in the correct table.
7.	The missing product is added successfully to the database.

##Persistence
Below is a diagram detailing the method of data retention and the connections between the tables:
![Persistence Diagram](https://github.com/alonaya/Pina-Chama/raw/master/docs/Persistence.png)

##Non-functional Requirements
1. Sending email to Managers and Donors – out of our control – depends on the service providing the email service (Google, Walla etc.)  
2. Windows Azure – cloud storage for the project.  
3. Google API - user authentication through Google.  
4. Performance - simple user interface with high performance.  
5. Backup - secure the database in case of lost data.  
6. Extensibility - adding features and customization depending on customer's feedback.