# How To

This page describes how to do different things in the development flow, frontend, and backend so everything gets set up in a way that is consistent with the rest of the project.

## Development Flow

### How to: Create a Feature

1. Create a new branch off the dev branch called `feature/<feature-name>`. This is done with the command `git checkout -b feature/<feature-name>`. For example, if you are going to develop the dark mode feature run `git checkout -b feature/dark-mode`.

2. Start developing! Make sure you continuously pull new changes from the repo onto your local machine!

### How to: Merge feature into the app

1. Go onto the dev branch using the command `git checkout dev`.

2. Make sure the dev branch is up to date by using the command `git pull origin dev` to get the latest code from the dev branch.

3. Run the command `git merge <branch-name>` where `<branch-name>` is the name of your feature branch.

4. Fix any merge conflicts that occur due to the combination of the code and commit the fixes.

5. Go onto the Courtside Github and go to the Pull Request tab. Click on **New Pull Request**.

6. Create a pull request from the `dev` branch.

7. Wait for your code to be reviewed and you're good!

## Frontend

### How to: Make a new component

**To be written**

### How to: Make a new page

**To be written**

## Backend

### How to: Make a new route

**To be written**