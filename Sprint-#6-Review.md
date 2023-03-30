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
  - NHL data is collected through the public NHL-API

## Product Backlog
[Courtside Product Backlog](https://github.com/orgs/cs-utulsa/projects/10/views/1)

## Sprint Goals and Backlog
### Sprint Plan: 
For this sprint, we want to prioritize building out themes on the frontend and finalizing NHL data collection for the backend. We want users to have lots of options for customizing the style of the app, so we plan on adding a dark mode and more options for picking colors. On the backend, we need to finish collecting NHL stats for the league schedule, team rosters, and player stats. We also plan to wrap the MongoDB in an API so the frontend of the application can communicate with our NHL databases.

### Sprint Backlog: 
[Courtside Sprint #6 Backlog](https://github.com/orgs/cs-utulsa/projects/10/views/15)

### Burndown Chart:
<img src="https://user-images.githubusercontent.com/65633851/228726188-1bfb49b6-584e-4f01-a220-55e6bb6c741c.png" alt="burndown" width="600" height="350">

## Sprint Assignment
### Testing
* Frontend:
  - Unit tests for different components throughout the app to ensure they look and function how they are intended to
  - E.g., inputs, buttons, data pages, etc.

* Backend:
  - Integration tests ensuring that API routes return correct data with proper types
  - Test to make sure DB errors are handled gracefully

Here are a couple examples of tests in react and python:

![nba_integration](https://user-images.githubusercontent.com/65633851/228726484-76351f59-cc7a-4d6d-9fb2-0d4afacec670.png)

![nhl_unit](https://user-images.githubusercontent.com/65633851/228726481-23496421-9b6f-4c11-8607-7f3c7bf4739a.png)

## Presentation
[Sprint #6 Presentation](https://docs.google.com/presentation/d/1nlAlvLbgB9wkhWImTyGP0mLPmHUT52uP2BD6V9MsU5o/edit?usp=sharing)