This example assumes that you know [SimpleExample](https://github.com/jsprit/jsprit/wiki/Simple-Example) and covers:
- defining pickups and deliveries

Note that the VRP with pickups and deliveries described here assumes that all deliveries are loaded in the depot at the beginning of a tour and all pickups are unloaded in the depot at as well the end. En route pickup and deliveries such that a shipment is loaded at location A and unloaded again at location B within the same route (where A and B are unequal to the depot location) cannot be covered yet.

Before you start, [add the latest snapshot to your pom](https://github.com/jsprit/jsprit/wiki/Add-latest-snapshot-to-your-pom). Additionally, create an output folder in your project directory. Either do it manually or add the following lines to your code (even this obfuscates the code-example a bit):
<pre><code>File dir = new File("output");
// if the directory does not exist, create it
if (!dir.exists()){
	System.out.println("creating directory ./output");
	boolean result = dir.mkdir();  
	if(result) System.out.println("./output created");  
}
</code></pre>

This example is built upon [SimpleExample](https://github.com/jsprit/jsprit/wiki/Simple-Example). The only difference compared to SimpleExample is the definition of pickups and deliveries instead of the more general service. However, you define it much like you define services:
<pre><code>/*
 * build pickups and deliveries at the required locations, each with a capacity-demand of 1.
 */
Pickup pickup1 = (Pickup) Pickup.Builder.newInstance("1", 1).setCoord(Coordinate.newInstance(5, 7)).build();
Delivery delivery1 = (Delivery) Delivery.Builder.newInstance("2", 1).setCoord(Coordinate.newInstance(5, 13)).build();
		
Pickup pickup2 = (Pickup) Pickup.Builder.newInstance("3", 1).setCoord(Coordinate.newInstance(15, 7)).build();
Delivery delivery2 = (Delivery) Delivery.Builder.newInstance("4", 1).setCoord(Coordinate.newInstance(15, 13)).build();

VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();
vrpBuilder.addVehicle(vehicle);

/*
 * add pickups and deliveries to the problem
 */
vrpBuilder.addService(pickup1).addService(pickup2).addService(delivery1).addService(delivery2);
</code></pre>

If you now want to restrict your problem to the VRP with backhauls, i.e. deliveries have to be conducted first, just add the following constraint to your problem:

<pre><code>vrpBuilder.addProblemConstraint(Constraint.DELIVERIES_FIRST);

VehicleRoutingProblem problem = vrpBuilder.build();
</code></pre>

and proceed with what you know from SimpleExample. The entire code of the example can be found <a href="https://github.com/jsprit/jsprit/blob/master/jsprit-examples/src/main/java/examples/SimplePickupAndDeliveryExample.java" target="blank_">here</a>.

The entire code of more advanced examples dealing with VRP with backhauls can be found here:
- <a href="https://github.com/jsprit/jsprit/blob/master/jsprit-examples/src/main/java/examples/VRPWithBackhaulsExample.java" target="blank_">Example 1</a> which is an adopted problem from Solomon R101 with random pickups and deliveries with time-windows
- <a href="https://github.com/jsprit/jsprit/blob/master/jsprit-examples/src/main/java/examples/VRPWithBackhaulsExample2.java" target="blank_">Example 2</a> which is an adopted problem from Christophides vrpnc1 with random pickups and deliveries and a vehicle capacity of 50
