# MEN Project Kickoff: Idea & Data Brainstorming

## 1. Brainstorm Project Ideas

- Idea 1- Game Library: A platform to track and review video games.
- Idea 2- Book platform: A platform to organize and review books.
- Idea 3- Movies platform: A platform to track and review movies and TV series.

## 2. Choose a Project

**What is your application about?**

My application is a personal game library where gamers can keep track of
all the games they have played, whether they have completed them or not.
It allows users to look back at their gaming history, see which games
they enjoyed the most, check game ratings, and share their game lists
with others.

**Who would use your application?**

Anyone who plays video games.

**What problem does your application solve, or what does it help users accomplish?**

It brings gamers opinions together in one place, allowing anyone to
search for a specific game, check its ratings, and read about other
players experiences. It also serves as a personal reference where users
can rate games and record their own feedback after playing or trying
them.

**What are three things users should be able to do in your application?**

-   Browse games by category.
-   Add games to their personal libraries and manage their gaming status.
-   View other users' ratings and feedback.

## 3. Brainstorm Your Data

### Your First Additional Schema: Game

- title — String
- image — String
- category — String
- platform — String
- releaseYear — Number
- owner — ObjectId 

### Your Second Additional Schema: GameEntry

- user — ObjectId 
- game — ObjectId 
- rating — Number
- status — String (Playing, Completed, Dropped, Wishlist)
- liked — Boolean
- feedback — String

## 4. Think About Your User Schema 

**What additional information, if any, would you like to store about your users? (Put NONE if you don't want to change the User schema at all)**

 - bio — String 



## 5. Think About Relationships

**Which of your schemas will be related to the User schema?**
-   Game and GameEntry


**Describe the relationship in a sentence.**

Each game belongs to the user who created it, and each game entry
belongs to the user who added the game to their personal library.

## 6. Think About Functionality and Permissions


**Which model will have full CRUD functionality?**

GameEntry

**What actions should require a user to be signed in?**

-   Adding games to personal libraries.
-   Adding new games.
-   Editing games.
-   Deleting games.
-   Writing game reviews and ratings.

## 7. Choose a Visual Theme

**Which style would suit your application?**
Modern, clean and gaming design

**What colors would you like to use?**

-   Charcoal Gray
-   Slate Gray
-   Soft Purple
-   Off-White

**Are there any websites or applications that inspire you?**


  Steam 
  Metacritic 

## 8. Explore Stretch Goals



**Are there any additional features or APIs you would be interested in exploring?**

- Game Recommendations

**How would these features benefit your application's users?**
Helps users discover new games that match their interests and preferences.

## 9. Start Thinking About User Stories
1.  As a new user, I want to create an account and browse available
    games so that I can explore the gaming community.
2.  As a gamer, I want to add games to my personal library, rate them,
    and record my completion status so that I can track my gaming
    experience.
3.  As a registered user, I want to access, edit, and delete entries in
    my personal library so that I can keep my game collection organized.
