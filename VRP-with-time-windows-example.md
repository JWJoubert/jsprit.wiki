This example covers:
- defining and creating vehicles and their types
- defining services with time-windows and service times
- defining a problem with infinite fleet-size
- reading and creating an algorithm
- plotting the solution

Before you start, [add the latest snapshot to your pom](https://github.com/jsprit/jsprit/wiki/Add-latest-snapshot-to-your-pom). 

Let us assume the following problem setup (being an excerpt of Solomon's C101 problem instance).

<img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/vrptw_setup.png">

First, build a vehicle with a capacity of 200. Its maximum operating time is 1236 and it is located at (40,50):

<pre><code>/*
 * get a vehicle type-builder and build a type with the typeId "vehicleType" and a capacity of 200
 */
VehicleTypeImpl.Builder vehicleTypeBuilder = VehicleTypeImpl.Builder.newInstance("vehicleType",200);
VehicleType vehicleType = vehicleTypeBuilder.build();

/*
 * get a vehicle-builder and build a vehicle located at (40,50) with type "vehicleType" and a latest arrival
 * time of 1236 (which corresponds to a operation time of 1236 since the earliestStart of the vehicle is set
 * to 0 by default).
 */
VehicleBuilder vehicleBuilder = VehicleImpl.Builder.newInstance("vehicle");
vehicleBuilder.setLocationCoord(Coordinate.newInstance(40, 50));
vehicleBuilder.setLatestArrival(1236);
vehicleBuilder.setType(vehicleType); 
Vehicle vehicle = vehicleBuilder.build();
</code></pre>

Build services 1-6 now, by coding:
