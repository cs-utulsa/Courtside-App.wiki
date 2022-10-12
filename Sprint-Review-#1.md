## Product Vision
### Overall Vision:
 Existing sports apps are either only for specific leagues or contain a lack of customization features for users. The vision of the Sports App is to create a cross-functional application that allows a user to track their favorite teams and players across many different sports. The app would be available on both iPhone/Apple products and android. The main goal of the app would be to allow users to track specific teams and players and show customized schedules which highlight each user's content preferences. The schedules could be customized by users to show specific sports, teams, or players at the top.

The second main feature would be customized stat dashboards. Users will be able to select specific stats for each sport, and the app will display a dashboard containing the preferred information. The final product will include dashboards from all major American sports, showing specified leaderboards for each respective league. Users will also be able to see stats specific to individual teams and players by selecting them on the navigation page. The central goal is creating a fully-customized fan experience that allows users to prioritize the players, teams, and stats most meaningful to them.

### Distinct Qualities:
 A user would be able to add tracking for stat leaderboards, favorite teams, and players that they are interested in watching, having a seamless view of information that is of interest to the user. Existing sports apps are limited in terms of customization for individual players and stats, only containing features to follow their favorite teams. While some leagues have apps specific to their sports, no app exists which provides customization abilities across many major sports, especially to the degree of functionality that we are proposing for the application. The addition of following players and customized leaderboards provides a distinctive service from other apps on the market.

## Hardware and Software
* Frontend:
  - The Figma web application is used to create a wireframe for the application, including what pages should be included and the specific features contained on each page
  - We will use React Native and JavaScript to develop the user-facing application experience
  - This software provides the ability to compile to both iOS and Android devices, helping to simplify the process and scalability to different platforms
* Backend:
  - A SQL database will be created that stores user-specific information
  - The database will contain the content preferences of users, including which teams/players they follow, and the stats they want included in the stat leaders dashboard
  - We will create an API using the Flask python package so the app can access the collected data
  - Flask provides functionality to query the database with SQL and pull information from the flat files
* Data Collection:
  - The majority of sports-specific stats will be collected from the website Sports-Reference
  - This site contains data specific to leagues, teams, and individual players
  - We will scrape the data from the website with Python and the BeautifulSoup web scraping package

## Product Backlog
* Create UML Diagram (2 hours)
* Create architecture diagram (2 hours)
* Create user stories (3 hours)
* Scrape requisite information from Sports-Reference
  - Rosters from each team, including information about the players (1 hour)
  - The schedule for the upcoming season (2 hours)
  - Current leaderboards for all statistics (2 hours)
  - The injured list for each team (1 hour)
* Write backend API 
  - Create Flask functionality for all the required API services (5 hours)
  - Write SQL queries to pull data from the database (5 hours)
  - Access flat files and send information to frontend (3 hours)
* Create database to store user information (~10 hours)
  - Which teams each user is following
  - The individual players they wish to track
  - Which stats to include in their dashboard
* Develop front-end display
  - Pages for selecting teams/players (5 hours)
  - Schedule page which highlights selected items (8 hours)
  - Splash page for user leaderboard preferences (3 hours)
  - Basic/customized dashboard for stats (10 hours)
* Unit tests:
  - Verify correct schedules (2 hours)
  - Verify leaderboards and dashboard (2 hours)

## Sprint Goals and Backlog
Our goal for the first spring is to create a general plan and lay the groundwork for a functional app. We will create a well-detailed architecture that includes the services/software we plan to use and the interaction between the frontend, backend, and databases. This will also include a basic app design, framework for the user database, and a basic idea of how the software will function. This will provide us a good starting point for writing code in the next sprint and filling out the database.

Add backlog table here which includes the tasks, priority, effort, assigned person, and descriptions from above.

Add burndown chart.

## Sprint Assignment
### Sprint Goal:
Create an architecture diagram that explains at a high level how the system is to be designed and how information flows in, out, and between the components

### Sprint Plan: 
We will begin by brainstorming and cementing in our ideas for what we want out of our app and how we want to implement these ideas. After we do this, we will begin on how we want to organize our ideas and architecture in order to satisfy the needs of all of our team.

### Sprint Backlog: 
* Brainstorm ideas for architecture of Application — 15-30 minutes
* Brainstorm how we will implement these ideas — 15-30 minutes
* Organization and choosing roles for sprint — 15-30 minutes
* Create Figma of Application — 15-30 minutes
* Create Presentation for Architecture of Application — 30-45 minutes
* Create first Sprint Update Wiki for future sprint updates to be easier - 45-60 minutes

## Presentation
https://docs.google.com/presentation/d/14vpZpe5kPpLF3RqpsXFYg7_W3mSXDhK_JorFTalK9Aw/edit?usp=sharing
