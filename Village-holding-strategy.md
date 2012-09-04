See the table of contents at [[AI Strategy Narrative]] how the CA scores compare to other CAs

All possible village/village-taker combination are rated as follows:
* +10 for every enemy that can get to the village
* +1000 for an unowned village
* +2000 for an enemy-owned village
* +1 if the village taker is a grunt (to prefer grunts if all else is equal)
* +unit HP / 100 (to get strong units onto the villages all else being equal; is this good?  The motivation is that we want units to be able to hold the villages, so we want strong units on them.  Note that villages that are threatened by lots of enemies get priority above.  Retreating injured units is dealt with elsewhere.)
* +2 if village taker is the side leader, unless it is unsafe, in which case this combination is disregarded altogether.

At this point, we have the following ratings:
* < 10: villages that we own already and that are not threatened by an enemy
** Don't do anything about that.
* 10 <= rating < 1000: villages owned by us, but threatened by an enemy
** Only go to those is you have nothing else to do with the unit: CA return score: 300,000 
* >= 1000: UO and EO villages, with a higher rating for those also threatened by an enemy
** At night (dusk to second watch): do rush and attacks first: score 300,000
** During Day: grab those villages as highest priority, second only to retreating injured units: 465,000
