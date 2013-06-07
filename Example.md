To setup the scene, assume the following problem. We can employ one vehicle(-type) located at (10,10) with a capacity of 2 to delivery four customer at [(5,7),(5,13),(15,7),(15,13)], each with a demand of 1. Coding this problem is simple. First build a vehicle with its vehicle-type:

<pre><code>/*
 * get a vehicle type-builder and build a type with the typeId "vehicleType" and a capacity of 2
 */
VehicleType.Builder vehicleTypeBuilder = VehicleImpl.VehicleType.Builder.newInstance("vehicleType",2);
VehicleType vehicleType = vehicleTypeBuilder.build();

/*
 *get a vehicle-builder and build a vehicle located at (10,10) with type "vehicleType"
 */
VehicleBuilder vehicleBuilder = VehicleImpl.VehicleBuilder.newInstance("vehicle");
vehicleBuilder.setLocationCoord(Coordinate.newInstance(10, 10));
vehicleBuilder.setType(vehicleType); 
Vehicle vehicle = vehicleBuilder.build();


</code></pre>





