This example covers
- illustrating different problem types,
- building heterogeneous fleet with its vehicles and vehicle-types,
- defining the algorithm

<a href="http://link.springer.com/article/10.1007%2Fs10732-011-9186-y" target="_blank">Penna et al. (2013)</a> distinguish 5 types of VRP dealing with heterogeneous fleet.

<b>FSMD</b> - Fleet Size and Mix with Dependent costs
<p><b>FSMF</b> - Fleet Size and Mix with Fixed costs
<p><b>FSMFD</b> - Fleet Size and Mix with Fixed and Dependent costs
<p><b>HVRPD</b> - Heterogeneous Vehicle Routing Problem with Dependent costs and finite (limited) fleet
<p><b>HVRPFD</b> - Heterogeneous Vehicle Routing Problem with Fixed and Dependent costs and finite (limited) fleet

Assuming you know the basics of jsprit, implementing these types is fairly straighforward. Basically, you specify these types with the VehicleRoutingProblem.Builder and the specification of different VehicleType(s).

Lets assume the following 3 vehicle types at a single location
vehicles (id,cap,fixed costs, perDistance, #vehicles) at location (40,40)

<table border="1">
<tr>
<th>vehicleId</th>
<th>capacity</th>
<th>fixed costs</th>
<th>#vehicles</th>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table> 

vehicles (id,cap,fixed costs, perDistance, #vehicles) at location (40,40)
* 1 120 1000 1.0 2
* 2 160 1500 1.1 1
* 3 300 3500 1.4 1





 


