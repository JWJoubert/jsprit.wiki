#### Meta-Heuristic
The meta-heuristic was developed by <a href="http://www.sciencedirect.com/science/article/pii/S0021999199964136" target="_blank">Schrimpf et al. (2000)</a>] who formulated the \emph{ruin-and-recreate} principle. The <em>ruin-and-recreate</em> approach is a large neighborhood search that combines elements of simulated annealing and threshold-accepting algorithms \citep[pg. 142]{Schrimpf00}. Starting with an initial solution, it disintegrates parts of the solution leading to (i) a set of customers who are not served by a vehicle anymore and to (ii) a partial solution containing all other customers. Thus, this step is called \emph{ruin} step. Based on the partial solution (ii) all customers from (i) are reintegrated again, which is therefore referred to as \emph{recreation}. This yields to a new solution. If the new solution has a certain quality, it is accepted as new best solution, whereupon a new \emph{ruin-and-recreate} iteration starts. These steps are repeated over and over again until a final solution is reached.



The algorithm config description is based on the algorithm behind the SchrimpfFactory. You can find the algo-config.xml [here](https://github.com/jsprit/jsprit/blob/master/jsprit-core/src/main/resources/schrimpf.xml). Copy this file locally to play with the algorithm config.


The algorithm config building blocks:

![configBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/algoBuildingBlocks.png)

What is the structure of the overall search strategy?

![overallStrategyBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/strategyBuildingBlocks.png)

How does the individual modules look like?

![searchStrategyBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/searchStrategy.png)

Now that you know the algorithm config, discover the effects of a config-change - and thus different algorithm - for your own. Try out and change for example
- the share of services to be removed,
- the probability of search strategies or
- even copy a searchStrategy and add it to the overall strategy such that you have three searchStrategies.
If you try out the latter, note that you have to change the probabilities then. 

If you have finnished modifying the algorithm-config, read and create the algorithm as follows:
<pre><code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(yourProblem,"yourPath/yourAlgorithmConfig.xml");
</code></pre>
