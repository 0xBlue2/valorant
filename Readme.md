# process

I want to work in game telemetry / analytics / quantitative user analytics, so I found a dataset about professional esports matches in Valorant (an online shooter game).

[Kaggle Link](https://www.kaggle.com/datasets/visualize25/valorant-pro-matches-full-data/data)

I'm also learning to use Tableau, and after I realized I couldn't import an sqlite file, I wanted to convert it to a `.csv` file(aka "Text File" in the Tableau user interface).

[Relevant StackOverflow Post](https://stackoverflow.com/questions/6076984/sqlite-how-do-i-save-the-result-of-a-query-as-a-csv-file)

After converting it using the `sqlite3` command-line tool, I looked back at the Kaggle page for context, and then imported the files into Tableau. I had generated a `.csv` file for each table, which left me with 4 files to import.

After scrolling through the `Matches` table, I looked at the `Games` table and saw different maps. I decided to find the total occurrences of each map, along with their percentages, and graph it in Tableau

![bar chart of map occurrence rates](/images/tableau.png)

Since I'm learning SQL, I also wanted to do the same in SQL too.
```bash
> sqlite3 valorant.sqlite 
SQLite version 3.54.0 2026-04-09 12:25:13
Enter ".help" for usage hints.
SQLite-3.54 valorant.sqlite-> SELECT Map, COUNT(*) as Total, COUNT(*) * 1.0 /SUM(COUNT(*)) OVER ()  as Percent FROM Games GROUP BY Map ORDER BY COUNT(*) DESC;
```

![terminal gif of the above commands](/vhs/sqlite.gif)

### Insights
In the game _Valorant,_ different playable characters are often better at different roles. For example, "Duelists" are usually best for winning direct fights. In the pro matches examined, these characters had the highest average ACS (a measure of how well your fights went).

![the duelist characters - raze, reyna, jett, phoenix, and yoru - had the highest combat scores](/images/Valorant_Graphic.png)
