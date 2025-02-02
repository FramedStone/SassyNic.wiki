### How SassyNic prune the extracted data/class details from `CliC`
In **SassyNic** [background.js](https://github.com/FramedStone/SassyNic/blob/main/extension/scripts/background.js) there's two functions `backtrack_` and `backtrack` that serves the first part of **pruning** the data. It uses [Backtracking Algorithm](https://www.geeksforgeeks.org/introduction-to-backtracking-2/) to **path-find** all the possible timetable combiinations.

<br>

### `backtrack_` function
This is just a pure backtracking function that generates all the possible timetable combinations without any **constraints**.

### `backtrack` function
This is a backtracking function that involves with several **constraints** such as *daytime conflict*, *seats availability* ([constraints.js](https://github.com/FramedStone/SassyNic/blob/main/extension/scripts/helpers/constraints.js))