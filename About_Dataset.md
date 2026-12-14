Not written by me, pulled directly from [https://www.kaggle.com/datasets/visualize25/valorant-pro-matches-full-data/data](https://www.kaggle.com/datasets/visualize25/valorant-pro-matches-full-data/data)

# About Dataset
## Context
Valorant is still relatively new to the eSports scene, so the data analysis for pro or semi-pro games is still in its infancy stage. One of the biggest issues is sourcing the data. Vlr.gg is similar to CSGO's hltv.org that provides some great information on matches, but extracting its data isn't very accessible. Luckily, they (for now) allow scraping the website as much as you want.

I had a lot of issues because even though the HTML/CSS format is generally the same, there's a bunch of edge cases to account for and even times where the formatting completely breaks my parser. I didn't upload my code because it's honestly super messy, but I might in the future when I clean it up. The data set currently get most matches up to Jan 1, 2022, and I think there's like 400 out of ~11.5k that got errors and I couldn't add to the database. Probably about 200 are from the very first matches that got posted on vlr.gg.

## Content
There is four tables. The top level is Matches that will tell you teams playing and match (map) score. Game is the next level that breaks down the specific maps played. Then Game_Rounds gives a round by round breakdown which shows who won, economy of each team, win type, and buy type, whenever the info is available. The game rounds are packaged in one string that you should be able to cast as a json. Lastly there is Game_Scoreboard which gives you the player performance, as well as things like number of first kills, first deaths, 2Ks, 3Ks, One v Ones, One v Twos, ect.

## Inspiration
https://www.kaggle.com/hidious/valorant-vlrgg-results-and-stats

This dataset scrapes the results pages based on map score, but will only get match score, or map score if they only played 1 map. My data set tries to scrape everything available. 