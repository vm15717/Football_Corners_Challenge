#### Football Corners Challenge

The dataset contains 23,830 football matches in the training set and 341 matches in the test set, each with 9 provided features. There
were 13 leagues in total and 333 unique teams. A quick data audit found 8 matches (just 0.03%
of the total) with missing home and/or away goals and I removed them rather than impute,
although imputing from recent performance would have been possible.
Exploring league-by-league averages revealed a clear home advantage in both goals and cor-
ners, with only minor variation across leagues. When plotting matches chronologically, I found
six large gaps of over 60 days, typically between November and February. This suggests most
leagues here run from February/March to October/November, similar to competition calendars
in Scandinavia, parts of Asia, and some African leagues. These gaps split the data into seven
seasons: the first six seasons make up the training set, and the final season is the test set.
To ensure feature engineering respected the chronological order, I concatenated the training
and test sets, tagging each row as train or test. This allowed me to compute cumulative, rolling,
league-wide, and head-to-head features that carried forward naturally into the test period without
leaking information from the future. After building these features, shifted by one match to avoid
lookahead bias, I fitted and validated models to predict the mean number of total corners for
each match, then converted these predictions into under/at/over probabilities. Finally, I used
the supplied Asian lines and decimal odds to create a betting strategy, staking from a 341-unit
bankroll using the Kelly criterion with push outcomes handled explicitly
