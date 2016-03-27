#SDS - Software Design Specification
_________________________________________________________________________________________________
###[SDS]() - in hebrew
_________________________________________________________________________________________________

##Introduction Document Goals

##Main Product Features & Capabilities

##Related Documentation

- [Risk Management]()
- [user manual]()
- [SDS Review Summary]()

##UML Modeling

##Deployment Diagram

This diagram shows the use of the Mongo DB in which all the relevant data is to be stored. 
The application will consist of a user interface, logic class, connection to DB and connection to email service. 

![Deployment Diagram pic](https://raw.githubusercontent.com/alonaya/Pina-Chama/master/docs/Deployment%20Diagram.png)

##CRC Cards & Class Diagrams
This diagram shows the CRC cards presenting the main classes that will be on site.
The content of the cards shows the class's area of responsibility.
The diagram expresses the system's structure by presenting its classes, their features and relations between the classes. 
* There may be changes / additions.

![Class Diagrams pic](https://github.com/alonaya/Pina-Chama/raw/master/docs/CRC.png)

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

##Non-functional Requirements

##Initial Test Plan (optional)