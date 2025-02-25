**SassyNic** uses [Genetic Algorithm](https://www.geeksforgeeks.org/genetic-algorithms/)'s fitness score section to further manipulate the [pruned](https://github.com/FramedStone/SassyNic/wiki/Pruning) data from [Backtracking](https://github.com/FramedStone/SassyNic/wiki/Backtracking).

<br>

All the `fitness function(s)` are manually crafted based on these **2** formula [Raw Fitness & Final Fitness Function](https://en.wikipedia.org/wiki/Fitness_function#Weighted_sum_and_penalty_functions): 

##### `Raw Fitness Function` 
It's essentially calculated `fitness score` without applying `penalty function`, `O` in this case refers to each filter's `Objective Function` where each filter(s) will be applied with their own `weight(s)` based on their **priority**. 

Each filter's `weight` will be distributed accordingly such that `w(p) > w(p+1)` and `summation of w(p) = 1`, where `p = priority` and `p > 1`, or else `weight(p) = 1` if `p = 1` and only if `p != 0`.

![Raw Fitness Function](raw-fitness-function.png)
<p align="center"><em>Figure 1: Raw Fitness Function Equation</em></p>

<br>

##### `Final Fitness Function`
It's essentially calculated `fitness score` after applying `penalty function`, where each `penalty function(s)` can be applied with `hard constraint(s)` or `soft constraint(s)` or `both`.

- `hard constraint(s)` will always return **0** if penalty are given, **1** if no penalty are given.
- `soft contraint(s)` will return based on each `R (restriction/constraint)`'s normalised weight(s) in this case, such that `normalised weight(s) = w(p) / total of filters` and `p > 1` or else `normalised weight(p) = 1` if `p = 1` and only if `p != 0`.

The `Final Fitness Score`'s equation in this case would be `Objective * (1 - Penalty)`.

![Final Fitness Function](final-fitness-function.png)
<p align="center"><em>Figure 2: Final Fitnes Function Equation</em></p>

<br>

### Objective & Penalty Functions for each filters
#### Day Filter
![Day Objective Function](day-objective-function.png)
<p align="center"><em>Figure 3.1: Day Filter Objective Function</em></p>

![Day Penalty Function](day-penalty-function.png)
<p align="center"><em>Figure 3.2: Day Filter Penalty Function</em></p>

<br>

#### Time Filter
![Time Objective Function](time-objective-function.png)
<p align="center"><em>Figure 4.1: Time Filter Objective Function</em></p>

- `delta` = deviation time frame

![Time Penalty Function](time-penalty-function.png)
<p align="center"><em>Figure 4.2: Time Filter Penalty Function</em></p>

#### Class Gap Filter
##### `Final Fitnes Score` for Class Gap Filter = `Objective - Penalty`.
![Class Gap Objective Function](class-gap-objective-function.png)
<p align="center"><em>Figure 5.1: Class Gap Filter Objective Function</em></p>

![Class Gap Penalty Function](class-gap-penalty-function.png)
<p align="center"><em>Figure 5.2: Class Gap Filter Penalty Function</em></p>

#### Instructor Filter
![Instructor Filter Objective Function](instructor-objective-function.png)
<p align="center"><em>Figure 6.1: Instructor Filter Objective Function</em></p>

![Instructor Filter Penalty Function](instructor-penalty-function.png)
<p align="center"><em>Figure 6.2: Instructor Filter Penalty Function</em></p>