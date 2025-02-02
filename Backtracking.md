**SassyNic** uses [Backtracking Algorithm](https://www.geeksforgeeks.org/introduction-to-backtracking-2/) to [Prune](https://github.com/FramedStone/SassyNic/wiki/Pruning) data (extracted class details). As the `Figure 1` shown below, the condition(s) of a valid solution/timetable can be found such as these *base conditions* are met:
1. The solution must use at least one `class` from each `set` 
2. The solution must uses one and only one `class` from each `set` 
3. The solution must have at least 2 `sets` involved
4. The solution must not consist *day and time conflict* within each `sets` 
5. The solution must not consist where `set(s)`'s seats are not available

`set(s)`: cours(es)/subject(s)


![Backtracking Algorithm Figure](backtracking.png)
<p align="center"><em>Figure 1: Backtracking Algorithm</em></p>