Make sure, your pom is prepared (see [Add latest snapshot to your pom](https://github.com/jsprit/jsprit/wiki/Add-latest-snapshot-to-your-pom)). Additionally, create an output folder in your project directory. Either do it manually or add the following lines to your code (even this obfuscates the code-example a bit):
<pre><code>File dir = new File("output");
// if the directory does not exist, create it
if (!dir.exists()){
	System.out.println("creating directory ./output");
	boolean result = dir.mkdir();  
	if(result) System.out.println("./output created");  
}
</code></pre>

Download the solomon problem instance (for instance [here](http://neo.lcc.uma.es/vrp/vrp-instances/capacitated-vrp-with-time-windows-instances/)) or download [C101_solomon.txt](https://github.com/jsprit/jsprit/tree/master/jsprit-examples/input). It is assumed you put the instance file into a folder called 'input'.

Read and build the problem:
<pre><code>/*
 * define problem-builder first
 */
VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();

/*
 * Read solomon instance with SolomonReader
 * Note that the reader assigns fixed costs of 100 to each vehicle used (even the original problem does not
 * exhibit any fixed cost components). Total costs should indicate then
 * nuOfVehicles * 100 + variable costs
 */
new SolomonReader(vrpBuilder).read("input/C101_solomon.txt");

/*
 * Build the problem. By default, transport costs are calculated as Euclidean distances.
 */
VehicleRoutingProblem vrp = vrpBuilder.build();
</code></pre>

Once the problem is built, it is immutable, i.e. the problem with its services, vehicles, vehicle-types etc. cannot be changed anymore. Thus, it can be safely handed over to an arbitrary number of algorithms. Let us define two different versions of the schrimpf-algorithm, one with threshold acceptance and a greedy one. To analyse them, let us observe the solution-search-progress as well as their computation time.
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
<pre><samp>2013-06-11 09:11:38,574  INFO VehicleRoutingAlgorithm:122 ------------------------------------------------
2013-06-11 09:11:38,574  INFO VehicleRoutingAlgorithm:123 algorithm starts
2013-06-11 09:11:38,574  INFO CreateInitialSolution:69 create initial solution.
2013-06-11 09:11:38,599  INFO CreateInitialSolution:78 creation done
2013-06-11 09:11:38,599  INFO VehicleRoutingAlgorithm:130 iterations start
2013-06-11 09:11:38,600  INFO Counter:54 iterations 1
2013-06-11 09:11:38,632  INFO Counter:54 iterations 2
2013-06-11 09:11:38,669  INFO Counter:54 iterations 4
2013-06-11 09:11:38,722  INFO Counter:54 iterations 8
2013-06-11 09:11:38,811  INFO Counter:54 iterations 16
2013-06-11 09:11:38,962  INFO Counter:54 iterations 32
2013-06-11 09:11:39,038  INFO Counter:54 iterations 64
2013-06-11 09:11:39,095  INFO VehicleRoutingAlgorithm:145 iterations end at 100 iterations
2013-06-11 09:11:39,095  INFO VehicleRoutingAlgorithm:147 total time: 0.521s
2013-06-11 09:11:39,095  INFO VehicleRoutingAlgorithm:148 done
2013-06-11 09:11:39,096  INFO VehicleRoutingAlgorithm:149 ------------------------------------------------
2013-06-11 09:11:39,202  INFO SchrimpfAcceptance:140 warmup done
2013-06-11 09:11:39,203  INFO SchrimpfAcceptance:141 total time: 0.667s
2013-06-11 09:11:39,203  INFO SchrimpfAcceptance:142 initial threshold: 111.64635290194333
2013-06-11 09:11:39,203  INFO SchrimpfAcceptance:143 ---------------------------------------------------------------------
2013-06-11 09:11:39,203  INFO VehicleRoutingAlgorithm:130 iterations start
2013-06-11 09:11:39,203  INFO Counter:54 iterations 1
2013-06-11 09:11:39,204  INFO Counter:54 iterations 2
2013-06-11 09:11:39,206  INFO Counter:54 iterations 4
2013-06-11 09:11:39,211  INFO Counter:54 iterations 8
2013-06-11 09:11:39,219  INFO Counter:54 iterations 16
2013-06-11 09:11:39,237  INFO Counter:54 iterations 32
2013-06-11 09:11:39,268  INFO Counter:54 iterations 64
2013-06-11 09:11:39,333  INFO Counter:54 iterations 128
2013-06-11 09:11:39,451  INFO Counter:54 iterations 256
2013-06-11 09:11:39,638  INFO Counter:54 iterations 512
2013-06-11 09:11:39,995  INFO Counter:54 iterations 1024
2013-06-11 09:11:40,676  INFO VehicleRoutingAlgorithm:145 iterations end at 2000 iterations
2013-06-11 09:11:40,677  INFO StopWatch:55 computation time [in sec]: 2.231
2013-06-11 09:11:40,677  INFO AlgorithmSearchProgressChartListener:79 create chart output/schrimpfThreshold_progress.png
2013-06-11 09:11:42,730  INFO VehicleRoutingAlgorithm:147 total time: 4.284s
2013-06-11 09:11:42,730  INFO VehicleRoutingAlgorithm:148 done
2013-06-11 09:11:42,730  INFO VehicleRoutingAlgorithm:149 ------------------------------------------------
</samp></pre>

Running the greedy version with
<pre><code>Collection<VehicleRoutingProblemSolution> solutions_greedy = vra_greedy.searchSolutions();
</code></pre>
should print out
<pre><samp>2013-06-11 09:11:42,730  INFO VehicleRoutingAlgorithm:122 ------------------------------------------------
2013-06-11 09:11:42,730  INFO VehicleRoutingAlgorithm:123 algorithm starts
2013-06-11 09:11:42,730  INFO CreateInitialSolution:69 create initial solution.
2013-06-11 09:11:42,736  INFO CreateInitialSolution:78 creation done
2013-06-11 09:11:42,736  INFO VehicleRoutingAlgorithm:130 iterations start
2013-06-11 09:11:42,737  INFO Counter:54 iterations 1
2013-06-11 09:11:42,739  INFO Counter:54 iterations 2
2013-06-11 09:11:42,741  INFO Counter:54 iterations 4
2013-06-11 09:11:42,746  INFO Counter:54 iterations 8
2013-06-11 09:11:42,778  INFO Counter:54 iterations 16
2013-06-11 09:11:42,806  INFO Counter:54 iterations 32
2013-06-11 09:11:42,841  INFO Counter:54 iterations 64
2013-06-11 09:11:42,889  INFO Counter:54 iterations 128
2013-06-11 09:11:42,980  INFO Counter:54 iterations 256
2013-06-11 09:11:43,165  INFO Counter:54 iterations 512
2013-06-11 09:11:43,513  INFO Counter:54 iterations 1024
2013-06-11 09:11:44,205  INFO VehicleRoutingAlgorithm:145 iterations end at 2000 iterations
2013-06-11 09:11:44,206  INFO StopWatch:55 computation time [in sec]: 1.476
2013-06-11 09:11:44,206  INFO AlgorithmSearchProgressChartListener:79 create chart output/schrimpfGreedy_progress.png
2013-06-11 09:11:44,399  INFO VehicleRoutingAlgorithm:147 total time: 1.669s
2013-06-11 09:11:44,399  INFO VehicleRoutingAlgorithm:148 done
2013-06-11 09:11:44,399  INFO VehicleRoutingAlgorithm:149 ------------------------------------------------
</samp></pre>
The stopwatch indicates how long the algortihm took to search the solution. As you can see, it creates two charts with the solution progress.

Opening schrimpfThreshold_progress.png shows you

![schrimpfThreshold](https://github.com/jsprit/misc-rep/raw/master/wiki-images/schrimpfThreshold_progress.png).

As you can see, threshold accepting also accepts worse solution at the beginning. However, it converges to a greedy algorithm in the end.

Opening schrimpfGreedy_progress shows you

![schrimpfGreedy](https://github.com/jsprit/misc-rep/raw/master/wiki-images/schrimpfGreedy_progress.png).

It illustrates that only better solutions are accepted.

Latter figure shows also that a reasonable solution can be found after a few iterations followed by many redundant iterations. Set this
<pre><code>vra_greedy.setPrematureBreak(40);</code></pre>
to finnish the algorithm after 40 iterations with no new accpetance (here: no improvement) and to it speed up.
Running it again
<pre><code>vra_greedy.searchSolutions()</pre></code>
should print out:
<pre><samp>2013-06-11 09:50:02,414  INFO VehicleRoutingAlgorithm:122 ------------------------------------------------
2013-06-11 09:50:02,414  INFO VehicleRoutingAlgorithm:123 algorithm starts
2013-06-11 09:50:02,415  INFO CreateInitialSolution:69 create initial solution.
2013-06-11 09:50:02,417  INFO CreateInitialSolution:78 creation done
2013-06-11 09:50:02,417  INFO VehicleRoutingAlgorithm:131 iterations start
2013-06-11 09:50:02,417  INFO Counter:54 iterations 1
2013-06-11 09:50:02,418  INFO Counter:54 iterations 2
2013-06-11 09:50:02,449  INFO Counter:54 iterations 4
2013-06-11 09:50:02,453  INFO Counter:54 iterations 8
2013-06-11 09:50:02,461  INFO Counter:54 iterations 16
2013-06-11 09:50:02,475  INFO Counter:54 iterations 32
2013-06-11 09:50:02,497  INFO Counter:54 iterations 64
2013-06-11 09:50:02,541  INFO Counter:54 iterations 128
2013-06-11 09:50:02,571  INFO VehicleRoutingAlgorithm:141 premature break at iteration 174
2013-06-11 09:50:02,571  INFO VehicleRoutingAlgorithm:147 iterations end at 174 iterations
2013-06-11 09:50:02,572  INFO StopWatch:55 computation time [in sec]: 0.157
2013-06-11 09:50:02,572  INFO AlgorithmSearchProgressChartListener:81 create chart output/schrimpfGreedy_progress.png
2013-06-11 09:50:02,645  INFO VehicleRoutingAlgorithm:149 total time: 0.229s
2013-06-11 09:50:02,645  INFO VehicleRoutingAlgorithm:150 done
2013-06-11 09:50:02,645  INFO VehicleRoutingAlgorithm:151 ------------------------------------------------
</samp></pre>

Finally, the algorithm finnished after 174 iterations in 0.157 seconds. The progress-chart now looks like this:

![withBreak](https://github.com/jsprit/misc-rep/raw/master/wiki-images/schrimpfGreedy_progress_withBreak.png)

The entire code of this example can be found [here](https://github.com/jsprit/jsprit/blob/master/jsprit-examples/src/main/java/jsprit/examples/CompareAlgorithmExample.java).
