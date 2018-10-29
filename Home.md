Welcome to the win-visualizer-league-of-legends wiki!

This project queries the League of Legends API By user name, and returning information and statistics to better understand their likelihood of winning in recent games.

From a user name, we will first pull:
1. the user summoner information by **summonername**
  - this data will be stored in my database of users. If a users is found in the db, we won't run an initial api call for accountId

2. fetch most recent 100 (default) matches, as a match list (not actual match info) from api
  - store this data in a backend api schema

3. fetch all most recent games of data for user and parse data for visualization on frontend


## Features:
- Show win % in recent games across different characters
- 
- Show a champions recent win rate across tiers

## Pages:
- Home page
- 

