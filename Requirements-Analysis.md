# Glossary
**Application**: The whole project as seen by guests, members and users.<br/>
**Article**: Text written by user about trading equipment.<br/>
**Basic User**: Signed up user who can't perform investments inside the application, can be chosen during sign up.<br/>
**Comment**: A body of text, image or links shared in response to an article.<br/>
**Database**: An organized collection of data.<br/>
**Day's Range**:  The range in which a trading equipment traded.  For example, a day's range that reads "48.50-51.25" means that the lowest price the trading equipment reached that day was $48.50/share and the highest price was $51.25.<br/>
**Economic Event**: Events about economy that occurred and posted inside the application, will have a numeric result.<br/>
**Followed User**: A user who accepted other users following request.<br/>
**Following User** A user who's following request has been accepted by other user.<br/>
**Guest**: Unregistered person.<br/>
**Moving Average**: A succession of averages derived from successive segments (typically of constant size and overlapping) of a series of values. <br/>
**Profile Page**: A page where user can see information about user and additionally change the information if it's their own profile page.<br/>
**Prediction Rate**: A rate showed on user's profile page, calculated by their past predictions.<br/>
**Previous Close**: What the price of a trading equipment was when the market closed on the previous trading day.<br/>
**Semantic Search**: A prediction system to improve search accuracy by understanding the searcher's intent and the contextual meaning of terms as they appear in the searchable dataspace.<br/>
**Significance level**: A rating system that describes the importance of an event.<br/>
**System**: The whole project, including design and functionalities.<br/>
**Trading Equipment**: Indices, stocks, ETFs, commodities, currencies, funds, bonds and cryptocurrencies.<br/>
**Trading User**: Signed up user who can make investments inside the application, can be chosen during sign up.<br/>
**User**: Registered basic user or trading user.<br/>

# **Project Requirements**

***
## **1. Functional Requirements**
* ### **1.1 User Requirements**
  * #### **1.1.1 Guests**
    * **1.1.1.1** Guests shall be able to search economic events, articles and trading equipment.
    * **1.1.1.2** Guests shall view the price of trading equipment.
    * **1.1.1.3** Guests shall read comments about trading equipment.
  * #### **1.1.2 Login & Registration**
    * **1.1.2.1 Registration**
      * **1.1.2.1.1** User shall be able to choose between basic user and trading user.
      * **1.1.2.1.2** Basic user shall provide name, surname, email and password.
      * **1.1.2.1.3** Trading user shall additionally provide IBAN and TC identification number.
      * **1.1.2.1.3** User shall provide location with Google Maps.
      * **1.1.2.1.4** User shall validate account via e-mail.
    * **1.1.2.2 Login**
      * **1.1.2.2.1** User shall login via email and password provided upon registration.
  * #### **1.1.3 User Follow System**
    * **1.1.3.1** User shall be able to follow other users.
    * **1.1.3.2** User shall be able to send following request to other users who have private profile.
    * **1.1.3.3** User shall be able to accept following requests.
    * **1.1.3.4** User shall be followed user upon accepting following request.
  * #### **1.1.4 Trading Equipment**
    * **1.1.4.1** User shall be able to follow trading equipment.
    * **1.1.4.2** User shall be able to set alerts for certain levels of trading equipment.
    * **1.1.4.3** User shall be able to comment on trading equipment.
    * **1.1.4.4** Trading user shall be able to invest in trading equipment.
  * #### **1.1.5 Profile**
    * **1.1.5.1** User shall have a profile page.
    * **1.1.5.2** Profile page shall have the prediction rate of user.
    * **1.1.5.3** User shall be able to choose to be public user or private user.
    * **1.1.5.4** Private users profile page content other than prediction rate shall be seen only by following users.
    * **1.1.5.5** Public users profile page content shall be able to be seen by all other users.
    * **1.1.5.6** Users shall see and edit their personal information in profile page.
    * **1.1.5.7** Users shall view their old actions on their profile page. 
  * #### **1.1.6 Articles**
    * **1.1.6.1** User shall be able to share ideas about trading equipment as articles .
    * **1.1.6.2** User shall be able to comment on articles.
    * **1.1.6.3** User shall be able to rate articles.
  * #### **1.1.7 Portfolio**
    * **1.1.7.1** User shall have at least one portfolio
    * **1.1.7.2** User shall be able to have different portfolios
    * **1.1.7.3** User shall be able to rename portfolio
    * **1.1.7.4** User shall be able to add trading equipment to portfolio
    * **1.1.7.5** User shall be able to share portfolio in profile page
    * **1.1.7.6** Other users shall be able to follow other user's portfolio.
  * #### **1.1.8 My Investments Page**
    * **1.1.8.1** Trading users shall have my investments page.
    * **1.1.8.2** Basic users shall not have my investments page.
    * **1.1.8.3** Trading users shall be able to invest on trading equipment in my investments page.
    * **1.1.8.4** Trading users shall be able to create a buy order for a trading equipment for a specified rate in my investments page.
    * **1.1.8.5** Trading users shall be able to set stop/loss limits on trading equipment in my investments page.
  * #### **1.1.9 Profit/Loss Section**
    * **1.1.9.1** Users shall have a profit/loss section.
    * **1.1.9.2** Profit/loss section shall be private to each user.
    * **1.1.9.3** User shall be able to see profit/loss in terms of currency chosen by user.
    * **1.1.9.4** Users shall be able to manually enter investments to see calculated profit/loss .
    * **1.1.9.5** Profit/loss section should include investments made in the platform by a trading user when calculating profit/loss.

* ### **1.2 System Requirements**
  * #### **1.2.1 Trading Equipment**
    * **1.2.1.1** System shall provide following functionalities for a trading equipment:
      * **1.2.1.1.1** Previous close
      * **1.2.1.1.2** Percentage change compared with previous close
      * **1.2.1.1.3** Amount change compared with previous close
      * **1.2.1.1.4** Day's range
      * **1.2.1.1.5** Moving averages
  * #### **1.2.2 Recommendation & Notification**                                                                          
    * **1.2.2.1** System shall recommend users, portfolios, articles and trading equipment to users based on their history in the system.
    * **1.2.2.2** System shall send notification to users according to their alerts.
    * **1.2.2.3** System shall notify trading users according to a transaction which is made because of stop/loss limit.
  * #### **1.2.3 Search**
    * **1.2.3.1** System shall provide searching for users, trading equipment and economic events.
    * **1.2.3.2** System shall support semantic search.
    * **1.2.3.3** System shall sort search results by their significance level and location.
    * **1.2.3.4** System shall also sort users according to their prediction success rate
  * #### **1.2.4 Events**
    * **1.2.4.1** System shall have events page which contains economic events.
    * **1.2.4.2** Events shall be able to have different significance levels
    * **1.2.4.3** Events shall have numerical results.


## **2. Nonfunctional Requirements**
* ### **2.1 Security and Reliability**
    * **2.1.1** User data shall be processed according to 'Law on the Protection of Personal Data'.
    * **2.1.2** User's password shall be stored with encryption in the database.
    * **2.1.3** User shall get notification emails when changing their password.
    * **2.1.4** Weekly backups shall be taken in order to ensure data is safe and sound.
    * **2.1.5** In any case of server failure or any other need, the system shall be restored with any backup.

* ### **2.2 Performance**
    * **2.2.1** The system should be able to respond to requests within 3 seconds.
    * **2.2.2** At least 150 requests per second should be responded.
    * **2.2.3** The system shall be able to serve at least 100000 members.

* ### **2.3 Availability**
    * **2.3.1** The system shall be accessible on both native Android and web platform.
    * **2.3.2** The system shall support English language.
    * **2.3.3** The system should be available 99% of the time.
    * **2.3.4** In the case of failure, the system should recover in at most 30 minutes.
    * **2.3.5** The system shall support Turkish characters.

* ### **2.4 Annotations**
    * **2.4.1** The annotations shall be designed according to <a href="W3C web annotation data model" target="_blank">W3C web annotation data model</a>.
    * **2.4.2** The annotations shall be tested by the test team to ensure that they work correctly.

* ### **2.5 Database**
    * **2.4.1** User data shall be held in a secure database.
    * **2.4.2** Database hierarchy shall be well-constructed so that it shall be efficient and protect the user's privacy.
    * **2.4.3** All changes shall be logged in a database.