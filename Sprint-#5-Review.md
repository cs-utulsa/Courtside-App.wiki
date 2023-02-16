## Product Vision
### Overall Vision:
Existing sports apps are either only for specific leagues or contain a lack of customization features for users. The vision of Courtside is to create a cross-functional application that allows a user to track their favorite teams and players across many different sports. The app would be available on both iPhone/Apple products and Android. The main goal of the app would be to allow users to track specific teams and players and show customized schedules that highlight each user's content preferences. The schedules could be customized by users to show specific sports, teams, or players at the top.

The second main feature would be customized stat dashboards. Users will be able to select specific stats for each sport, and the app will display a dashboard containing the preferred information. The final product will include dashboards from all major American sports, showing specified leaderboards for each respective league. Users will also be able to see stats specific to individual teams and players by selecting them on the navigation page. The central goal is creating a fully-customized fan experience that allows users to prioritize the players, teams, and stats most meaningful to them.

### Distinct Qualities:
A user would be able to add tracking for stat leaderboards, favorite teams, and players that they are interested in watching, having a seamless view of information that is of interest to the user. Existing sports apps are limited in terms of customization for individual players and stats, only containing features to follow their favorite teams. While some leagues have apps specific to their sports, no app exists which provides customization abilities across many major sports, especially to the degree of functionality that we are proposing for the application. The addition of following players and customized leaderboards provides a distinctive service from other apps on the market.


## Hardware and Software
* Frontend:
  - We used Figma to create a wireframe for the application, including what pages should be included and the specific features contained on each page
  - React Native and TypeScript are utilized to develop the user-facing application experience
  - This software provides the ability to compile to both iOS and Android devices, helping to simplify the process and scalability to different platforms
* Backend:
  - All data related to Courtside is stored in a NoSQL Document-Oriented MongoDB
  - The database contains the content preferences of users, including which teams/players they follow, and the stats they want to be included in the stat leaders dashboard
  - To access data from mobile devices, we deployed a Flask API using pythonanywhere.com which serves updated stats/user data on request
  - Note: We are planning on upgrading our cloud provider to AWS to be in-line with industry-standard services.
* Data Collection:
  - The majority of sports-specific stats will be collected from the NBA-API python package
  - Some additional player information was scraped from NBA.com using Python and the BeautifulSoup web scraping package

## Product Backlog
[Courtside Product Backlog](https://github.com/orgs/cs-utulsa/projects/10/views/1)

## Sprint Goals and Backlog
### Sprint Plan: 
We had several goals for this sprint: develop and deploy an ML model to predict scores for NBA teams, identify a source for NHL stats to collect, continue fine-tuning the frontend, and research new cloud providers to upgrade our deployment. We want to begin adding new features and visuals which are unique to Courtside, and the score prediction model is a good intro project to accomplish this. We also want to start integrating an additional sport into the application, so the NHL data provides an excellent way to begin expanding our service. For the frontend, we will not add any additional pages for this sprint, but instead focus on debugging and making the user experience more seamless.

### Sprint Backlog: 
[Courtside Sprint #5 Backlog](https://github.com/orgs/cs-utulsa/projects/10/views/12)

### Burndown Chart:
<img src="https://user-images.githubusercontent.com/65633851/219502517-d38e6dd4-3164-40d5-9eb2-82d6393fd1af.png" alt="burndown" width="600" height="350">

## Sprint Assignment
### Testing
* Frontend:
  - Since our app is mainly component-based (rather than using functions), the testing for the frontend was fairly straightforward. We wrote ~20 tests to verify all page functionality works correctly and returns the correct information.
  - Specifically, we developed tests for email input/authorization, buttons on all pages, and navigation between pages.

* Backend:
  - For the API, we developed several tests to ensure all endpoints function correctly and return the correct data types. 
  - We also wrote error-detection tests to ensure the API returns a '400' code when incorrect endpoints are called.

Here are a couple examples of tests in react and python:

![image](https://user-images.githubusercontent.com/65633851/219506056-16ac476f-ef5e-4ca3-b55e-3e0219a49c5a.png)

![image](https://user-images.githubusercontent.com/65633851/219506157-42611406-5f99-42f6-b708-853e477e9bbb.png)


## Presentation
[Sprint #5 Presentation](https://docs.google.com/presentation/d/1g9miN27hhKU0odjPjwdZdkzc6EzewsVqKtPC-cocISQ/edit?usp=sharing)