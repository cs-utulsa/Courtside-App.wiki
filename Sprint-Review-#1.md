## Product Vision
### Overall Vision:
 Existing sports apps are either only for specific leagues or contain a lack of customization features for users. The vision of the Sports App is to create a cross-functional application that allows a user to track their favorite teams and players across many different sports. The app would be available on both iPhone/Apple products and Android. The main goal of the app would be to allow users to track specific teams and players and show customized schedules which highlight each user's content preferences. The schedules could be customized by users to show specific sports, teams, or players at the top.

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
  - The database will contain the content preferences of users, including which teams/players they follow, and the stats they want to be included in the stat leaders dashboard
  - We will create an API using the Flask python package so the app can access the collected data
  - Flask provides functionality to query the database with SQL and pull information from the flat files
* Data Collection:
  - The majority of sports-specific stats will be collected from the website Sports-Reference
  - This site contains data specific to leagues, teams, and individual players
  - We will scrape the data from the website with Python and the BeautifulSoup web scraping package

## Product Backlog
For this first sprint, we split the product backlog into a general table and specific user stories for the pages. There were several tasks that didn't have an associated story so we decided to separate the two. In the future, this will be consolidated into a single table containing user stories, priority, effort, and acceptance criteria for all the features we want to add.

### Backlog Table
| Task | Priority | Expected Time | Acceptance Criteria | 
| --- | --- | --- | --- |
| Create Figma Wireframe | High | 5 hours | Figma depicts all pages wanted for the MVP |
| Create Architecture Diagram | High | 2 Hours | Diagram which depicts interactions among architecture components |
| Create UML Diagram | High | 2 hours | Diagram which depicts interactions among architecture components |
| User Database EER Model | High | 2 hours | EER model which depicts user database |
| Scrape data from sports-reference | High | 3 hours | Store flat files for team rosters, season schedule, stat leaderboards, and current injured list |
| Create User Database | High | 5 hours | Database stores information for each user regarding which teams/players they follow and which stats are selected for their dashboard |
| Write Flask API | High | 8 hours | Flask API capable of querying user database with SQL and flat files with pandas and sending json data to frontend |
| Create React/Expo Environment | Medium | 5 hours | Set up development environment so we can begin creating pages |
| Splash & Select Team Pages | Medium | 5 hours | Page fulfills criteria for user story |
| Follow Players Page | Medium | 5 hours | Page fulfills criteria for user story |
| Schedule Page | Medium | 10 hours | Page fulfills criteria for user story |
| Team Roster Pages | Medium | 5 hours | Page fulfills criteria for user story |
| Stats Dashboard | Medium | 20 hours | Page fulfills criteria for user story |
| Unit Testing | Low | 15 hours | Testing to verify schedules are correct and information on leaderboards |

### User Stories
As a user, I want to follow my favorite teams:
* Begins with a splash screen and "get started" button which transitions into teams page. Allows user to select which teams to follow and contains logos for all 30 squads
* Estimated Time: 5 hours

As a user, I want to follow my favorite players:
* After selecting favorite team, users can either enter a desired player's name or select a specific team and will be provided a list of player options. These players will be split up into the positions guards, forwards, and centers.
* Estimated Time: 5 hours

As a user, I want to view a schedule page which highlights my favorite teams/players competing on a given day:
* The schedule page will contain a list of all games played on a specific day, with options to choose other days. The schedule will be ordered first by a user's favorite teams and second by their favorite players.
* Estimated Time: 10 hours

As a user, I want to search through team rosters and select more players to follow:
* The teams page will include all league teams with a user's favorites listed on top. Each team logo links to a secondary page where the roster shows up, allowing users to click on the images and follow those players.
* Estimated Time: 5 hours

As a user, I want to construct a custom stats dashboard containing specific leaderboards:
* Users will begin on the selection page for the first user. This page allows them to select which stats to follow that then appear on the dashboard.
* Estimated Time: 20 hours 

## Sprint Goals and Backlog
### Sprint Goal
Our goal for the first spring is to create a general plan and lay the groundwork for a functional app. We will create a well-detailed architecture that includes the services/software we plan to use and the interaction between the frontend, backend, and databases. This will also include a basic app design, framework for the user database, and a basic idea of how the software will function. This will provide us a good starting point for writing code in the next sprint and filling out the database. The architecture diagram will explain at a high level how the system is to be designed and how information flows in, out, and between the components.

### Sprint Plan: 
We will begin by brainstorming and cementing our ideas for what we want out of our app and how we want to implement these ideas. After we do this, we will begin on how we want to organize our ideas and architecture in order to satisfy the needs of all of our team.

### Sprint Backlog: 
| Task | Assignee | Sprint Points | Priority | 
| --- | --- | --- | --- |
| Figma Wireframe | Rylee | 5 | High |
| Architecture Diagram | Benji | 2 | High |
| UML Diagram | Kameron/Steve | 2 | High |
| Data Scraping | Rylee | 2 | High |
| Burndown Chart | Steve | 2 | High |
| User Database/Model | Jake | 7 | High |
| Flask API | Rylee | 2 | High |
| Expo/React Environment | Benji | 5 | Medium |
| Splash/Select Teams Page | Peng/Kameron | 5 | Medium |

### Burndown Chart:
<img src="https://user-images.githubusercontent.com/65633851/195761024-063c8578-ff3c-4c4a-ac2a-68e8bee37eb1.PNG" alt="burndown" width="650" height="400">

## Sprint Assignment
### Architecture Diagram:
![app_architecture](https://user-images.githubusercontent.com/65633851/195761130-64b7e45e-7808-4fd2-a00e-a34cf4802d0c.jpg)

## Presentation
https://docs.google.com/presentation/d/14vpZpe5kPpLF3RqpsXFYg7_W3mSXDhK_JorFTalK9Aw/edit?usp=sharing
