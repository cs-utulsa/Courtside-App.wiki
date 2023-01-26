## Product Vision
### Overall Vision:
Existing sports apps are either only for specific leagues or contain a lack of customization features for users. The vision of Courtside is to create a cross-functional application that allows a user to track their favorite teams and players across many different sports. The app would be available on both iPhone/Apple products and Android. The main goal of the app would be to allow users to track specific teams and players and show customized schedules that highlight each user's content preferences. The schedules could be customized by users to show specific sports, teams, or players at the top.

The second main feature would be customized stat dashboards. Users will be able to select specific stats for each sport, and the app will display a dashboard containing the preferred information. The final product will include dashboards from all major American sports, showing specified leaderboards for each respective league. Users will also be able to see stats specific to individual teams and players by selecting them on the navigation page. The central goal is creating a fully-customized fan experience that allows users to prioritize the players, teams, and stats most meaningful to them.

### Distinct Qualities:
A user would be able to add tracking for stat leaderboards, favorite teams, and players that they are interested in watching, having a seamless view of information that is of interest to the user. Existing sports apps are limited in terms of customization for individual players and stats, only containing features to follow their favorite teams. While some leagues have apps specific to their sports, no app exists which provides customization abilities across many major sports, especially to the degree of functionality that we are proposing for the application. The addition of following players and customized leaderboards provides a distinctive service from other apps on the market.


## Hardware and Software
* Frontend:
  - The Figma web service is used to create a wireframe for the application, including what pages should be included and the specific features contained on each page
  - We will use React Native and TypeScript to develop the user-facing application experience
  - This software provides the ability to compile to both iOS and Android devices, helping to simplify the process and scalability to different platforms
* Backend:
  - All data related to Courtside is stored in a NoSQL MongoDB
  - The database contains the content preferences of users, including which teams/players they follow, and the stats they want to be included in the stat leaders dashboard
  - To access data from mobile devices, we deployed a Flask API using pythonanywhere.com which serves updated stats/user data on request
* Data Collection:
  - The majority of sports-specific stats will be collected from the NBA-API python package
  - Some additional player information was scraped from NBA.com using Python and the BeautifulSoup web scraping package

## Product Backlog
[Courtside Product Backlog](https://github.com/orgs/cs-utulsa/projects/10/views/1)

## Sprint Goals and Backlog
### Sprint Plan: 
The main goal of this sprint was to find a new data source, incorporate feedback from the showcase, and continue building out the core pages of the app. Our old data source put limits on the amount we could scrape, which prevented us from collecting a large amount of relevant data. Finding a new source will ensure we can regularly collect data and update the app accordingly. Moreover, we want to continue building out the main pages of the app that we designed last semester and make sure no bugs persist in our codebase.

### Sprint Backlog: 
[Courtside Sprint #4 Backlog](https://github.com/orgs/cs-utulsa/projects/10/views/10)

### Burndown Chart:
<img src="https://user-images.githubusercontent.com/65633851/214927866-85d62848-c283-4b91-a97b-4246e8f6058b.png" alt="burndown" width="600" height="350">

## Sprint Assignment
### Open House Review
Our reviewers gave an average rating of 4.75/5 score for both the layout of the app and the control over displayed stats. In the written responses and general feedback, our reviewers said that they would want to be able to filter stats by players; also, reviewers stated wanting to see Football, Soccer, Hockey, and Table Tennis added in the future. The survey results led us to add functionality to follow specific players and teams over this past sprint. Additionally, we are aiming to work on modularization to allow for multiple sports as well as cleaning up the interface to increase appeal for control of stats and overall layout.

### SWOT Analysis
#### Strengths:
* The potential market for our application is going to be mainly Sports fans and more specifically fantasy sports league players as well as individuals who sports bet in states where this is legal.
* Our unique selling point is that we want our users to experience as much customization as possible by tailoring the app to their own individual desires. 
* Our team has a very broad set of skills that we utilize to our advantage such as having multiple different backgrounds and experiences, as well as all having great technical skills in separate areas. 

#### Weakness:
* Our team throughout this sprint has been very optimistic with our new features coming out, meaning that currently we have a couple of separate features in the works such as 3 new pages we are currently working on.
* We are working with huge amounts of data on the backend using MongoDB for our data storage which could always have errors at anytime due to the sheer size of our data we are collecting.
* I do not think that our team is specifically lacking any skills, but I guess RJ and Steve are learning React Native to make new pages on the Frontend which is technically a skill that they lack at the moment.

#### Opportunities:
* Some other markets that our team could reach would be just casual sports fans that just want to keep up with their favorite players. This app will be very difficult to reach markets outside of our main target market. 
* Recently, there has been a huge trend in sports betting which benefits our application in a huge way. 

#### Threats:
* Courtside has many very profitable competitors that have made sports application, such as ESPN, fanduel, draftkings, etc.
* An obstacle in the coming future that our team must think about, is if we need copyrights for certain statistics, facts, pictures, etc. At the moment it is not too important, but as we move closer to completing our project, we may need to start thinking about this.

## Presentation
[Sprint #4 Presentation](https://docs.google.com/presentation/d/15YpZXnfOzP3xmTWcvW06JG3_qbo5yURt_8_atZleB00/edit?usp=sharing)
