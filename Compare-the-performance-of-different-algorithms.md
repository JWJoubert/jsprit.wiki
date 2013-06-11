Make sure, your pom is prepared (see [Add dependencies to your pom](https://github.com/jsprit/jsprit/wiki/Define-mvn-dependency-in-your-pom)).

Download the solomon problem instance (for instance [here](http://neo.lcc.uma.es/vrp/vrp-instances/capacitated-vrp-with-time-windows-instances/)) or download [C101_solomon.txt](https://github.com/jsprit/jsprit/tree/master/jsprit-examples/input). It is assumed you put the instance file into a folder called 'input'.

Read and build the problem:
<pre><code>/*
 * define problem-builder first
 */
VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();

/*
 * Read solomon instance with SolomonReader
 */
new SolomonReader(vrpBuilder).read("input/C101_solomon.txt");

/*
 * Build the problem. By default, transport costs are calculated as Euclidean distances.
 */
VehicleRoutingProblem vrp = vrpBuilder.build();
</code></pre>

Once the problem is built, it is immutable (the problem with its services, vehicles, vehicle-types etc. cannot be changed anymore). It can now be handed over to an arbitrary number of algorithms. Let us define two different versions of the schrimpf-algorithm, one with threshold acceptance and a greedy one. To analyse them, let us observe the solution-search-progress as well as their computation time.
<pre><code>/*
 * Get schrimpf with threshold accepting
 * Note that Priority.LOW is a way to priorize AlgorithmListeners
 */
VehicleRoutingAlgorithm vra_withThreshold = new SchrimpfFactory().createAlgorithm(vrp);
vra_withThreshold.getAlgorithmListeners().addListener(new AlgorithmSearchProgressChartListener("output/schrimpfThreshold_progress.png"), Priority.LOW);
vra_withThreshold.getAlgorithmListeners().addListener(new StopWatch(), Priority.HIGH);
/*
 * Get greedy schrimpf
 */
VehicleRoutingAlgorithm vra_greedy = new GreedySchrimpfFactory().createAlgorithm(vrp);
vra_greedy.getAlgorithmListeners().addListener(new AlgorithmSearchProgressChartListener("output/schrimpfGreedy_progress.png"), Priority.LOW);
vra_greedy.getAlgorithmListeners().addListener(new StopWatch(), Priority.HIGH);
</code></pre>

Now, search solution and analyse results. Note that both algorithms can be easily run concurrently, since
both run independently on an immutable problem.
<pre><code>Collection<VehicleRoutingProblemSolution> solutions_threshold = vra_withThreshold.searchSolutions();
</code></pre>
This should print the following lines.



Collection<VehicleRoutingProblemSolution> solutions_greedy = vra_greedy.searchSolutions();
</code></pre>

To be finished ...
