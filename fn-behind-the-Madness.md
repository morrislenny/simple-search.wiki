# Description of our Hill Climb
Our hill climbing algorithm starts with a randomly generated solution.  From there, it manipulates the choice of items that will be computed for the final score/value. To do this, it uses a tweak function (see below).  Once the tweak has manipulated the choices, it compares the result (see score section below) of the child (post-tweak) with the parent (pre-tweak).  If the child perform better than the parent, it becomes the parent in the next generation; if not, the parent maintains parent status through the next generation. The algorithm persist though a given number of generations, then returns the best performing offspring. 
* We hope to implement random restarts.

## Tweak
The tweak manipulates the choice of items.  Each tweak consists of randomly mutating a series of choices.  The number of mutations per generation is set by an argument called mutation rate. Our tweak creates a list of random and unique indices of the available choices. This then swaps (0 to 1, 1 to 0) at the indices given by our list. 
* We hope to change the mutation rate dynamically in the future.

## Score
Our score returns the total-value of a given selection of items unless it is overweight.  If the selection is overweight, our score returns the capacity minus the total-weight.  The overweight score reflects the magnitude to which the selection of items is overweight as a negative number.

# Results
for results click this link:
https://github.com/morrislenny/simple-search/blob/master/docs/Tweak.md
