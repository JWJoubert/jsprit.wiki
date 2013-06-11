This example covers
- building a problem,
- building vehicleTypes and vehicles,
- building services (or customer locations),  
- plotting the problem,
- reading and running a predefined algorithm,
- writing out problem and solution using a VrpXMLWriter,
- plotting the solution,
- printing solution stats.

Make sure you added the following lines to your pom.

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
&lt;/dependencies&gt; &lt;!-- add this, if you don't have any dependency definitions yet --&gt;

&lt;repositories&gt; &lt;!-- add this, if you don't have any repository definitions yet --&gt;
  &lt;repository&gt;
    &lt;id&gt;jsprit-releases&lt;/id&gt;
    &lt;url&gt;https://github.com/jsprit/mvn-rep/raw/master/releases&lt;/url&gt;
  &lt;/repository&gt;
&lt;/repositories&gt; &lt;!-- add this, if you don't have any repository definitions yet --&gt;
</code></pre>

Assume the following problem. We can employ one vehicle(-type) located at (10,10) with a capacity of 2 to delivery four customers at [(5,7),(5,13),(15,7),(15,13)], each with a demand of 1. Coding this problem is simple. 

First, build a vehicle with its vehicle-type:

<pre><code>/*
 * get a vehicle type-builder and build a type with the typeId "vehicleType" and a capacity of 2
 */
VehicleType.Builder vehicleTypeBuilder = VehicleImpl.VehicleType.Builder.newInstance("vehicleType",2);
VehicleType vehicleType = vehicleTypeBuilder.build();

/*
 * get a vehicle-builder and build a vehicle located at (10,10) with type "vehicleType"
 */
VehicleBuilder vehicleBuilder = VehicleImpl.VehicleBuilder.newInstance("vehicle");
vehicleBuilder.setLocationCoord(Coordinate.newInstance(10, 10));
vehicleBuilder.setType(vehicleType); 
Vehicle vehicle = vehicleBuilder.build();
</code></pre>

Define the deliveries now by coding:
<pre><code>/*
 * build services with id 1...4 at the required locations, each with a capacity-demand of 1.
 * Note, that the builder allows chaining which makes building quite handy
 */
Service service1 = Service.Builder.newInstance("1", 1).setCoord(Coordinate.newInstance(5, 7)).build();
Service service2 = Service.Builder.newInstance("2", 1).setCoord(Coordinate.newInstance(5, 13)).build();
Service service3 = Service.Builder.newInstance("3", 1).setCoord(Coordinate.newInstance(15, 7)).build();
Service service4 = Service.Builder.newInstance("4", 1).setCoord(Coordinate.newInstance(15, 13)).build();
</code></pre>

Put vehicles and services together to setup the problem.
<pre><code>/*
 * again define a builder to build the VehicleRoutingProblem
 */
VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();
vrpBuilder.addVehicle(vehicle);
vrpBuilder.addService(service1).addService(service2).addService(service3).addService(service4);
/*
 * build the problem
 * by default, the problem is specified such that FleetSize is INFINITE, i.e. an infinite number of 
 * the defined vehicles can be used to solve the problem
 * by default, transport costs are computed as Euclidean distances
 */
VehicleRoutingProblem problem = vrpBuilder.build();
</code></pre>


To solve it, define an algorithm. Here, it comes out-of-the-box. The SchrimpfFactory creates an algo which is an implemenation of [Schrimpf et al.](http://www.sciencedirect.com/science/article/pii/S0021999199964136).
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
Write out problem and solution (for analysis or later use in another algorithm)
<pre><code>new VrpXMLWriter(problem, solutions).write("output/problem-with-solution.xml");
</code></pre>
which looks like this: [problem-with-solution.xml](https://github.com/jsprit/misc-rep/raw/master/wiki-images/problem-with-solution.xml).

Or print the results to the console concisely with

<code>SolutionPrinter.print(bestSolution);</code>

which results in
<pre><samp>[costs=35.3238075793812]
[#vehicles=2]
</samp></pre>
or use the verbose-level instead by using

<code>SolutionPrinter.print(bestSolution,Print.VERBOSE);</code>

resulting in:
<pre><samp>[costs=35.3238075793812]
[#vehicles=2]
routes
[route=1][departureTime=0.0[total=17.6619037896906]
[transport=17.6619037896906][activity=0.0][vehicle=0.0][driver=0.0][other=0.0]
[route=2][departureTime=0.0[total=17.6619037896906]
[transport=17.6619037896906][activity=0.0][vehicle=0.0][driver=0.0][other=0.0]
</samp></pre>

or even plot the results with

<code>SolutionPlotter.plotSolutionAsPNG(problem, bestSolution, "output/solution.png", "solution");</code>

and you get [solution.png](https://github.com/jsprit/misc-rep/blob/master/wiki-images/solution.png).

You can find the code [here](https://github.com/jsprit/jsprit/blob/master/jsprit-examples/src/main/java/examples/SimpleExample.java).