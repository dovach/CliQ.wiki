#Performance

As instructed, we focused our efforts for performance improvements in simple and small changes. 
## First Try 
One of the execution parameters is the minimal clique size, which means that vertices that have less "neighbors" then the given parameter - do not need to be checked since they cannot be a part of any relevant clique.
So, we tried to save time by leaving-out vertices that have less neighbors then the minimal requirement.
At first we tried to implement this at the very beggining of the program - where the file is processed into a graph, but this required significant changes and seemed to lose a lot (all vertices with less then the minimal size were not inserted into the graph) and gain very little efficiency' if at all.
## Second Try 
Eventually the most efficient improvement eas gained by changing the AllC_seed method as follows:
