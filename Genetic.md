**SassyNic** uses [Genetic Algorithm](https://www.geeksforgeeks.org/genetic-algorithms/)'s fitness score section to further manipulate the [pruned](https://github.com/FramedStone/SassyNic/wiki/Pruning) data from [Backtracking](https://github.com/FramedStone/SassyNic/wiki/Backtracking).

<br>

All the `fitness function(s)` are manually crafted based on these **2** formula: 

##### `Raw Fitness Function` 
It's essentially calculated `fitness score` without applying `penalty function`, `O` in this case are each filter's `Objective Function` where each filter(s) will be applied with their own `weight(s)` based on their **priority**. 

Each filter's `weight` will be distributed accordingly such as `w(p) > w(p+1)` and `summation of w(p) = 1`, where `n = priority` and `n > 0`, or else `weight(n) = 1`.

![Raw Fitness Function](raw-fitness-function.png)
<p align="center"><em>Figure 1: Backtracking Algorithm</em></p>

![Final Fitness Function](final-fitness-function.png)
<p align="center"><em>Figure 2: Backtracking Algorithm</em></p>