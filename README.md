# Super Bowl halftime shows and TV viewership

Looking at Super Bowl game data next to TV viewership and advertising spend: do one-sided games lose viewers, how have viewership and ad prices moved since the 1960s, and which musicians have played the halftime show most often.

**Data:** `datasets/super_bowls.csv`, `datasets/tv.csv`, `datasets/halftime_musicians.csv`, Super Bowl I to LII.

**Tools:** pandas, matplotlib.

**What the notebook does:** merges the game and TV tables on the Super Bowl number (Super Bowl I is dropped because it was shown on two networks and the viewership figure is split), plots the distribution of point differences, compares viewership against the margin, then groups the halftime musicians to count appearances and songs.

**What the numbers say:** a 30-second ad goes from $37,500 at Super Bowl I to $5,000,000 at Super Bowl LII, and average US viewership from 24.4 million to 103.4 million, but neither line is monotonic - viewership peaks around 2015 and falls after it. The correlation between the point difference and viewership is about -0.07, so blowouts do not explain the audience.

Originally a guided project from the DataCamp Data Analyst track (2020). The notebook is the original analysis, re-run so the charts display on GitHub.
