## Product Vision
### Overall Vision:
Existing sports apps are either only for specific leagues or contain a lack of customization features for users. The vision of the Courtside App is to create a cross-functional application that allows a user to track their favorite teams and players across many different sports. The app would be available on both iPhone/Apple products and Android. The main goal of the app would be to allow users to track specific teams and players and show customized schedules which highlight each user's content preferences. The schedules could be customized by users to show specific sports, teams, or players at the top.

The second main feature would be customized stat dashboards. Users will be able to select specific stats for each sport, and the app will display a dashboard containing the preferred information. The final product will include dashboards from all major American sports, showing specified leaderboards for each respective league. Users will also be able to see stats specific to individual teams and players by selecting them on the navigation page. The central goal is creating a fully-customized fan experience that allows users to prioritize the players, teams, and stats most meaningful to them.

### Distinct Qualities:
A user would be able to add tracking for stat leaderboards, favorite teams, and players that they are interested in watching, having a seamless view of information that is of interest to the user. Existing sports apps are limited in terms of customization for individual players and stats, only containing features to follow their favorite teams. While some leagues have apps specific to their sports, no app exists which provides customization abilities across many major sports, especially to the degree of functionality that we are proposing for the application. The addition of following players and customized leaderboards provides a distinctive service from other apps on the market.

## Hardware and Software
* Frontend:
  - The Figma web application is used to create a wireframe for the application, including what pages should be included and the specific features contained on each page
  - We will use React Native and JavaScript to develop the user-facing application experience
  - This software provides the ability to compile to both iOS and Android devices, helping to simplify the process and scalability to different platforms
* Backend:
  - We will utilize a NoSQL database through MongoDB as the server for storing user information
  - The database will contain the content preferences of users, including which teams/players they follow, and the stats they want to be included in the stat leaders dashboard
  - We will create an API using the Flask python package so the app can access the collected data
  - Flask provides functionality to query the database with SQL and pull information from the flat files
* Data Collection:
  - The majority of sports-specific stats will be collected from the website Sports-Reference
  - This site contains data specific to leagues, teams, and individual players
  - We will scrape the data from the website with Python and the BeautifulSoup web scraping package

## Product Backlog
[Courtside Product Backlog](https://github.com/orgs/cs-utulsa/projects/10/views/1)

## Sprint Goals and Backlog
### Sprint Goal
The goal of the second sprint is to create the minimum viable product for the Courtside app. For this sprint, we will focus on building out the core set of features using React Native and deploying the app to a demo emulator. This will provide us a foundation for building further features and connecting the application to the FLask API and MongoDB during the next sprint.

### Sprint Plan: 
Our plan is to build the base functionality for entering the app and the three main pages. This involves a user entering on the splash page, selecting their teams/players, and choosing which stats to display on the dashboard. After completing the preference pages, we will construct the schedule, team roster, and stat dashboard pages with dummy data to display in the demo. The minimum viable product should be able to display data in the same format the Flask API will produce so the platform is easily scalable once the database and API are officially deployed.

### Sprint Backlog: 
[Courtside Sprint 2 Backlog](https://github.com/orgs/cs-utulsa/projects/10/views/4)

### Burndown Chart:
<img src="https://user-images.githubusercontent.com/65633851/199637284-d46920aa-38f9-4d1c-95b5-0ecf66c0fc26.png" alt="burndown" width="600" height="350">

## Sprint Assignment
### Architecture Diagram:
![app_architecture](https://user-images.githubusercontent.com/65633851/195761130-64b7e45e-7808-4fd2-a00e-a34cf4802d0c.jpg)

### UML Diagram:
<img src="https://user-images.githubusercontent.com/65633851/199637373-6eec5b2d-33d2-41ef-b4c6-f3574c8c27f7.png" alt="burndown" width="600" height="450">

### EER Diagram:
<img src="https://user-images.githubusercontent.com/65633851/199308511-6bac720f-1107-435d-8fc6-6947915036b3.png" alt="eer-diagram" width="750" height="460">

## Presentation
[Sprint 2 Presentation - Courtside App](https://docs.google.com/presentation/d/1qXkPMD2aQLo293BeaBsBhHK0skGLBirQF62vRuFST-Q/edit?usp=sharing)
