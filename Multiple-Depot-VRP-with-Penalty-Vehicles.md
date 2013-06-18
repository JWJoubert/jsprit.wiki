Make sure your pom is prepared (see [Add dependencies to your pom](https://github.com/jsprit/jsprit/wiki/Define-mvn-dependency-in-your-pom)).

The following examples are based on the problem instances defined by 

Cordeau, J.-F., Gendreau, M. and Laporte, G. (1997), A tabu search heuristic for periodic and multi-depot vehicle routing problems. Networks, 30: 105–119. 

Please visit for example <a href="http://neo.lcc.uma.es/vrp/vrp-flavors/multiple-depot-vrp/" target="_blank">this site</a> to get more information on Multiple Depot VRP.

This example shows you how define depots, vehicles and a problem with finite fleet-size, and how to add penalty-vehicles to deal with a tight fleet size. It is based on
Cordeau's P08. All services of P01 are stored in an xml-file called vrp_cordeau_08.xml (see here).

Read the services first:
<pre><code>VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();
/*
 * Read cordeau-instance p08, BUT only its services without any vehicles 
 */
new VrpXMLReader(vrpBuilder).read("input/vrp_cordeau_08.xml");
</code></pre>

Define depots and vehicles:

<pre><code>/*
 * add vehicles with its depots
 * 2 depots with the following coordinates:
 * (-33,33), (33,-33)
 * 
 * each with 14 vehicles each with a capacity of 500 and a maximum duration of 310
 */
int nuOfVehicles = 14;
int capacity = 500;
Coordinate firstDepotCoord = Coordinate.newInstance(-33, 33);
Coordinate second = Coordinate.newInstance(33, -33);
		
int depotCounter = 1;
for(Coordinate depotCoord : Arrays.asList(firstDepotCoord,second)){
&nbsp;&nbsp;&nbsp;&nbsp;for(int i=0;i&lt;nuOfVehicles;i++){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VehicleType vehicleType = VehicleType.Builder.newInstance(depotCounter + "_" + (i+1) + "_type",capacity).setCostPerDistance(1.0).build();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;String vehicleId = depotCounter + "_" + (i+1) + "_vehicle";
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VehicleImpl.VehicleBuilder vehicleBuilder = VehicleImpl.VehicleBuilder.newInstance(vehicleId);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vehicleBuilder.setLocationCoord(depotCoord);  //defines the location of the vehicle and thus the depot
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vehicleBuilder.setType(vehicleType)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vehicleBuilder.setLatestArrival(maxDuration);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vehicle vehicle = vehicleBuilder.build();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vrpBuilder.addVehicle(vehicle);
	}
	depotCounter++;
}
</code></pre>

if you then build the problem, and define and run an algorith like this:
<pre><code>
/*
 * define problem with finite fleet
 */
vrpBuilder.setFleetSize(FleetSize.FINITE);
		
/*
 * build the problem
 */
VehicleRoutingProblem vrp = vrpBuilder.build();
/*
 * solve the problem
 */
VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(vrp,"input/algorithmConfig.xml");
Collection<VehicleRoutingProblemSolution> solutions = vra.searchSolutions();
</code></pre>

You will end up with the IllegalStateException below basically indicating that your fleet is to tight and no valid solution can be found.
<pre><samp>2013-06-18 12:26:36,664  INFO VehicleRoutingAlgorithm:123 algorithm starts
2013-06-18 12:26:36,665  INFO CreateInitialSolution:69 create initial solution.
Exception in thread "main" java.lang.IllegalStateException: given the vehicles, could not insert job
	[id=231][locationId=231][coord=[x=-72.0][y=-87.0]][size=14][serviceTime=0.0][timeWindow=[start=0.0][end=1.7976931348623157E308]]
	this might have the following reasons:
	- no vehicle has the capacity to transport the job [check whether there is at least one vehicle that is capable to transport the job]
	- the time-window cannot be met, even in a commuter tour the time-window is missed [check whether it is possible to reach the time-window on the shortest path or make hard time-windows soft]
	- if you deal with finite vehicles, and the available vehicles are already fully employed, no vehicle can be found anymore to transport the job [add penalty-vehicles]
	at algorithms.BestInsertion.run(BestInsertion.java:139)
	at algorithms.CreateInitialSolution.createInitialSolution(CreateInitialSolution.java:76)
	at algorithms.VehicleRoutingAlgorithms$1.informAlgorithmStarts(VehicleRoutingAlgorithms.java:518)
	at basics.algo.VehicleRoutingAlgorithmListeners.algorithmStarts(VehicleRoutingAlgorithmListeners.java:168)
	at basics.VehicleRoutingAlgorithm.algorithmStarts(VehicleRoutingAlgorithm.java:197)
	at basics.VehicleRoutingAlgorithm.searchSolutions(VehicleRoutingAlgorithm.java:129)
	at examples.MultipleDepotExampleWithPenaltyVehicles.main(MultipleDepotExampleWithPenaltyVehicles.java:82)



