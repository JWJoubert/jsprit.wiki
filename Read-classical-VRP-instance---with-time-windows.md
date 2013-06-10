This example shows the following:
- how to read a classical VRP instance (here the Solomon instance C101), 
- how to plot the problem,
- how to read and run a predefined algorithm,
- how to plot the solution.

Make sure, you added the following lines to your pom.

<pre><code>&lt;dependencies&gt; &lt;!-- add this, if you don't have any dependency definitions yet --&gt;
  &lt;dependency&gt;
    &lt;groupId&gt;jsprit&lt;/groupId&gt;
    &lt;artifactId&gt;jsprit-core&lt;/artifactId&gt;
    &lt;version&gt;0.0.3&lt;/version&gt;
  &lt;/dependency&gt;
  &lt;dependency&gt;
    &lt;groupId&gt;jsprit&lt;/groupId&gt;
    &lt;artifactId&gt;jsprit-analysis&lt;/artifactId&gt;
    &lt;version&gt;0.0.3&lt;/version&gt;
  &lt;/dependency&gt;
  &lt;dependency&gt;
    &lt;groupId&gt;jsprit&lt;/groupId&gt;
    &lt;artifactId&gt;jsprit-instances&lt;/artifactId&gt;
    &lt;version&gt;0.0.3&lt;/version&gt;
  &lt;/dependency&gt;
&lt;/dependencies&gt; &lt;!-- add this, if you don't have any dependency definitions yet --&gt;

&lt;repositories&gt; &lt;!-- add this, if you don't have any repository definitions yet --&gt;
  &lt;repository&gt;
    &lt;id&gt;jsprit-releases&lt;/id&gt;
    &lt;url&gt;https://github.com/jsprit/mvn-rep/raw/master/releases&lt;/url&gt;
  &lt;/repository&gt;
&lt;/repositories&gt; &lt;!-- add this, if you don't have any repository definitions yet --&gt;
</code></pre>

Download the solomon problem instance (for instance [here](http://neo.lcc.uma.es/vrp/vrp-instances/capacitated-vrp-with-time-windows-instances/)). It assumed you put the instance file into a folder called 'input'.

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

Plot the problem to analyse how it looks like:
<pre><code>SolutionPlotter.plotVrpAsPNG(vrp, "output/solomon_C101.png", "C101");</code></pre>

It looks like [this](https://github.com/jsprit/misc-rep/raw/master/wiki-images/solomon_C101.png).

To solve it, define an algorithm. Here, it comes out-of-the-box. The SchrimpfFactory creates an algo which is an implemenation of [Schrimpf et al.](http://www.sciencedirect.com/science/article/pii/S0021999199964136). In this configuration, it is best suited to solve the VRP with time windows.

<pre><code>/*
* get the algorithm out-of-the-box. 
*/
VehicleRoutingAlgorithm algorithm = new SchrimpfFactory().createAlgorithm(problem);		

/*
* and search a solution which returns a collection of solution (here only one solution is in the collection)
*/
Collection<VehicleRoutingProblemSolution> solutions = algorithm.searchSolutions();
	
/*
 * use helper to get the best 
 */
VehicleRoutingProblemSolution bestSolution = Solutions.getBest(solutions);
</code></pre>

Plot the solution now to analyse how it looks like:
<pre><code>SolutionPlotter.plotSolutionAsPNG(vrp, "output/solomon_C101_solution.png", "C101");</code></pre>

It looks like [this](https://github.com/jsprit/misc-rep/raw/master/wiki-images/solomon_C101_solution.png).

Get the entire code of this example [here](https://github.com/jsprit/jsprit/blob/master/jsprit-examples/src/main/java/examples/SolomonExample.java).
