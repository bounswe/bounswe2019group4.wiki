# Glossary
**Application**: The whole project as seen by guests, members and users<br/>
**Event**: Events about economy that occurred posted inside the application<br/>
**Followed User**: A user who accepted other users following request<br/>
**Following User** A user who's following request has been accepted by other user<br/>
**Guest**: Unregistered person<br/>
**Significance level**: A rating system that describes the importance of an event<br/>
**System**: The whole project, including design and functionalities<br/>
**Trading Equipment**: Indices, stocks, ETFs, commodities, currencies, funds, bonds and cryptocurrencies<br/>
**User**: Registered basic user or trading user<br/>

# **Project Requirements**

***
## **1. Functional Requirements**
### **1.1 Guests**
* **1.1.1** Guests shall view the price of trading equipments
* **1.1.2** Guests shall read comments about trading equipments
### **1.2 Login & Registration**
**1.2.1 Registration**
* **1.2.1.1** User shall be able to choose between basic user and trading user
* **1.2.1.2** User shall provide name, surname, email, password
* **1.2.1.3** Trading user shall additionally provide IBAN and TC identification number
* **1.2.1.3** User shall provide location with Google Maps
* **1.2.1.4** User shall validate account via e-mail

**1.2.2 Login**
* **1.2.2.1** User shall login via email and password provided upon registration
### **1.3 User**
* **1.3.1** User shall be able to follow other users
* **1.3.2** User shall be able to follow trading equipments
* **1.3.3** User shall be able to set alerts for certain levels of trading equipment
* **1.3.4** User shall be able to comment on trading equipments
* **1.3.5** User shall be able to choose to be basic user or trading user
  * **1.3.5.1** Trading user shall be able to invest in trading equipments
* **1.3.6** User shall be able to choose to be public user or private user
  *  **1.3.6.1** Private users profile page content other than prediction rate shall be seen only by following users
  *  **1.3.6.2** Public users profile page content shall be able to be seen by all other users

### **1.4 User Follow System**
* **1.4.1** User shall be able to send following request to other users
* **1.4.2** User shall be able to accept following requests
* **1.4.3** User shall be followed user upon accepting following request
### **1.5 Trading Equipments**
* **1.5.1** Trading equipments shall have following functionalities:
  * **1.5.1.1** Previous close
  * **1.5.1.2** Percentage change compared with previous close
  * **1.5.1.3** Amount change compared with previous close
  * **1.5.1.4** Day's range
  * **1.5.1.5** Moving averages
### **1.6 Articles**
* **1.6.1** User shall be able to share ideas about trading equipments as articles 
* **1.6.2** User shall be able to comment on articles
* **1.6.3** User shall be able to rate articles
### **1.7 Portfolio**
* **1.7.1** User shall have a portfolio
* **1.7.2** User shall be able to have other portfolios
* **1.7.3** User shall be able to rename portfolio
* **1.7.4** User shall be able to add trading equipment to portfolio
* **1.7.5** User shall be able to share portfolio in profile page
* **1.7.6** Other users shall be able to follow user's portfolio
### **1.8 Profile Page**
* **1.8.1** User shall have a profile page
* **1.8.2** Profile page shall have the prediction rate of user
### **1.9 Events Page**
* **1.9.1** Events Page shall contain events
* **1.9.2** Events shall be able to have different significance levels
### **1.10 My Investments Page**
* **1.10.1** Trading users shall have my investments page
* **1.10.2** Basic users shall not have my investments page
* **1.10.3** Trading users shall be able to invest on trading equipments in my investments page
* **1.10.4** Trading users shall be able to create a buy order for a trading equipment for a specified rate in my investments page
* **1.10.5** Trading users shall be able to set stop/loss limits on trading equipments in my investments page
### **1.11 Profit/Loss Section**
* **1.11.1** Users shall have a profit/loss section
* **1.11.2** Profit/loss section shall be private to each user
* **1.11.3** User shall be able to see profit/loss in terms of currency chosen by user
* **1.11.4** Users shall be able to manually enter investments to see calculated profit/loss 
* **1.11.5** Profit/loss section should include investments made in the platform by a trading user when calculating profit/loss
### **1.12 Search**
* **1.12.1** Search results shall include users, trading equipments and events
* **1.12.2** User shall be able to search other users by location
* **1.12.3** User shall be able to search events by country or by significance level
### **1.13 Recommendation**
* **1.13.1** Application shall recommend articles and trading equipment to users based on their history in the application

## **2. Nonfunctional Requirements**
## **2.1 Annotations**
* **2.1.1** The annotations shall be designed according to W3C.
## **2.2 Accessibility**
* **2.2.1** The system shall be accessible on Android and web platforms.
* **2.2.2** The system shall support English language.
## **2.3 Availability**
* **2.3.1** The system will be available to users for 24 hours everyday. (Except during maintenance or unexpected errors.)
* **2.3.2** The system shall notify present users about the start and end hours of maintenance 1 day before start of maintenance.
## **2.4 Security**
* **2.4.1** The system shall store passwords encrypted.
* **2.4.2** Passwords shall be at least 7 characters long.
