The algorithm config description is based on the algorithm behind the SchrimpfFactory. You can find the algo-config.xml [here](https://github.com/jsprit/jsprit/blob/master/jsprit-core/src/main/resources/schrimpf.xml).
![configBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/algoBuildingBlocks.png)
![overallStrategyBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/strategyBuildingBlocks.png)
![searchStrategyBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/searchStrategy.png)

Now that you know the algorithm config, discover the effect of a parameter change for your own. Try out and change 
- the share of services to be removed,
- the probability of search strategies or
- even copy a searchStrategy and add it to the overall strategy such that you have three modules.
If you try out the latter, note that you have to change the probabilities then. If you have finnished modifying the algorithm-config, read and create the algorithm as follows:
<pre><code>
</code></pre>
