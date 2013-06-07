To setup the scene, assume the following problem. We can employ one vehicle(-type) located at (10,10) with a capacity of 2 to delivery four customer at [(5,7),(5,13),(15,7),(15,13)], each with a demand of 1. Coding this problem is simple. First build a vehicle-type:

<pre><code>//get a vehicle type-builder
VehicleType.Builder vehicleTypeBuilder = VehicleImpl.VehicleType.Builder.newInstance("vehicleType",2);
VehicleType vehicleType = vehicleTypeBuilder.build();
</code></pre>





