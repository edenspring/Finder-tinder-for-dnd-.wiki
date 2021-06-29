# MVP Feature List
***
### 1. Create a new account, log in to an existing account, log out, explore app as demo user
***
 * Users are able to sign up, log in, log out
   * Sign up allows user to choose between Player and Group/DM accounts
 * Demo button exists to allow users to try the app without needing to create an account
   * Demo user for both user and Group/DM will be accessible
 * Users are not allowed to view content unless logged in
 * Users will choose between player looking for groups and group looking for players on account creation. 
   * Users are limited to 1 type of account per email -- 1 player account and 1 group account

### 2. Users can create characters tied to their account
***
 * Logged in users can create characters
   * Allow user to describe the character, indicate their class, and optionally upload a character sheet to integrated AWS bucket
 * Users can tag their accounts with keywords that indicate their preferred play-styles or game types
   * Examples include RPer, DiceRollsOnly, Good, Evil, Neutral, Tank, Support, etc
 * Logged in users can edit these characters as needed
 
 ### 4. Users can see groups that are recruiting and potentially match with them 
***
 * Users are able to view and potentially match with groups that are currently recruiting
 * Users can narrow potential groups with the use of tags

### 5. Groups are able to indicate their status and identifying information and search for players to match with
***
 * Groups can set a flag on their account to be actively looking for new players
 * Groups can tag their accounts with keywords that indicate the expected playstyle or atmosphere of the group
   * examples include RP-Heavy, MostlyDiceRolls, NoEvilPCs, TankNeeded, SupportNeeded, HomeBrew, etc
 * Groups able to view players available to them to find potential matches
 * Groups can narrow potential players with the use of tags

### 6. Upon matching group accounts and user accounts are able to message each other
***
 * Chat between users with group accounts and users with player accounts instantiated upon matching
 * Once a match has been made both players and groups have the ability to "unmatch" if they don't feel they're a current good fit
   * If something feels particularly off, players/groups can block the opposite party
 * If players and groups feel they've made a particularly good match, groups can add players to their list of current players
   * all players added to a group share a group chat channel