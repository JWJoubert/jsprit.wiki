Make sure your pom is prepared (see [Add dependencies to your pom](https://github.com/jsprit/jsprit/wiki/Define-mvn-dependency-in-your-pom)).

The following examples are based on the problem instances defined by 

Cordeau, J.-F., Gendreau, M. and Laporte, G. (1997), A tabu search heuristic for periodic and multi-depot vehicle routing problems. Networks, 30: 105–119. 

Please visit for example <a href="http://neo.lcc.uma.es/vrp/vrp-flavors/multiple-depot-vrp/" target="_blank">this site</a> to get more information on Multiple Depot VRP.

This example shows you how define depots, vehicles and a problem with finite fleet-size, and how to add penalty-vehicles to deal with a tight fleet size. It is based on
Cordeau's P08. All services of P01 are stored in an xml-file called vrp_cordeau_08.xml (see here).

Read the services first:
<pre><code>VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();
/*
 * Read cordeau-instance p01, BUT only its services without any vehicles 
 */
new VrpXMLReader(vrpBuilder).read("input/vrp_cordeau_01.xml");
</code></pre>
