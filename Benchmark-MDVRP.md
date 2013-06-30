This benchmark is based on the instances defined by:

<em>Cordeau, J.-F., Gendreau, M. and Laporte, G. (1997), A tabu search heuristic for periodic and multi-depot vehicle routing problems. Networks, 30: 105–119.</em>

P01-P20:
<table>
<tr>
<th>rank</th>
<th>config-file</th>
<th>config-finder</th>
<th>computer</th>
<th>&Oslash; compTime [sec]</th>
<th>&Oslash; result</th>
<th>&Oslash; &Delta; best-known [in %]
<th>detailed results</th>
</tr>
<tr>
<td>1</td>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/mdvrp_algorithmConfig_1.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>schroeder</td>
<td>2.26 GHz Intel Core 2 Duo</td>	 	
<td align="right">79.66</td>
<td align="right">2251.99</td>
<td align="right">1.54</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,p%5D%5Balgo=1%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td>2</td>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/mdvrp_algorithmConfig_2.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>schroeder</td>
<td>2.26 GHz Intel Core 2 Duo</td>
<td align="right">19.32</td>
<td align="right">2329.56</td>
<td align="right">5.1</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,p%5D%5Balgo=2%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
</table> 

PR01-PR10:
<table>
<tr>
<th>rank</th>
<th>config-file</th>
<th>config-finder</th>
<th>computer</th>
<th>&Oslash; compTime [sec]</th>
<th>&Oslash; result</th>
<th>&Oslash; &Delta; best-known [in %]
<th>detailed results</th>
</tr>
<tr>
<td>1</td>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/mdvrp_algorithmConfig_1.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>schroeder</td>
<td>2.26 GHz Intel Core 2 Duo</td> 	
<td align="right">99.97</td>
<td align="right">1935.59</td>
<td align="right">1.53</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,pr%5D%5Balgo=1%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td>2</td>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/mdvrp_algorithmConfig_2.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>schroeder</td>
<td>2.26 GHz Intel Core 2 Duo</td>
<td align="right">32.92</td>
<td align="right">2050.09</td>
<td align="right">7.91</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,pr%5D%5Balgo=2%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
</table> 

Loading and using one of the above algorithms is as simple as taking the following two steps: 

1. Download config-file (e.g. right click mouse, save target) and
2. Code <code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(yourProblem,"yourPath/downloadedConfigFile.xml")</code>

If you do not know yet how to set up a problem and run an algorithm, please visit <a href="https://github.com/jsprit/jsprit/wiki/Simple-Example">Simple Example</a>.

Did you find a better configuration? Report it and you will find yourself in the tables above.