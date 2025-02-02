### How SassyNic display & allow users to manipulate the data
In **SassyNic**, the generated combinations using `Backtracking Algorithm` will be shown as a timmetable format with each combination/set having their own initial `fitness score` for users to manipulate them with built in filters. Each combination will then be sorted again according with their new `fintess score` after each setting made by users within each filters.

(File(s) to reference: [timetable.html](https://github.com/FramedStone/SassyNic/blob/main/extension/timetable/timetable.html), [timetable.js](https://github.com/FramedStone/SassyNic/blob/main/extension/timetable/timetable.js), [table.js](https://github.com/FramedStone/SassyNic/blob/main/extension/scripts/helpers/table.js), [filters.js](https://github.com/FramedStone/SassyNic/blob/main/extension/scripts/helpers/filters.js), [fitness.js](https://github.com/FramedStone/SassyNic/blob/main/extension/scripts/helpers/fitness.js))

<br>

### How Genetic Algorithm / Evolutionary Algorithm is applied in SassyNic
Although **SassyNic** structure methodology is considered as [NP-Hard](https://klu.ai/glossary/np-hardness) problem, it's possible to utilise [Genetic Algorithm](https://www.geeksforgeeks.org/genetic-algorithms/) fitness score section to try and get as close as possible to `global optima`. 

(*Due to the way `CliC` bundle each class details, therefore we don't have to use Genetic Algorithm's Mutation or Pathfinding part*)

<!-- TODO: Reference table and timetable js for refreshing and calling object to update timetables indexes -->