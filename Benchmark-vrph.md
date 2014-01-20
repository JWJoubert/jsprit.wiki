These benchmarks are based on the instances defined by:

<em>Golden BL, Assad AA, Levy L, Gheysens FG (1984) The feet size and mix vehicle routing problem. Comput & Oper Res 11:49–66</em> and

<em>Taillard ED (1999) A heuristic column generation method for heterogeneous fleet. RAIRO Rech
Ope ́rationnelle 33:1–14</em>

Instances are collected from http://mistic.heig-vd.ch/taillard/problemes.dir/vrp.dir/vrp.html.

Best known solutions are from [Penna et al. (2013)](http://link.springer.com/article/10.1007%2Fs10732-011-9186-y).

<b>Note</b> that for this benchmark no parameters had been tuned (i.e. weight of fixed costs). By tuning it, you might find better results).

Benchmarks are conducted according to the following problem types:

<b>FSMD</b> - Fleet Size and Mix with Dependent costs
<p><b>FSMF</b> - Fleet Size and Mix with Fixed costs
<p><b>FSMFD</b> - Fleet Size and Mix with Fixed and Dependent costs
<p><b>HVRPD</b> - Heterogeneous Vehicle Routing Problem with Dependent costs and finite (limited) fleet
<p><b>HVRPFD</b> - Heterogeneous Vehicle Routing Problem with Fixed and Dependent costs and finite (limited) fleet

<table>
<tr>
<th>config file</th>
<th>remark</th>
<th>inst</th>
<th>computer</th>
<th>&Oslash; time [sec]</th>
<th>&Oslash; result</th>
<th>&Oslash; veh</th>
<th>&Oslash; &Delta; best* [in %]
<th>&Oslash; &Delta; veh* [abs.]
<th>details</th>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/FSM_algorithmConfig_extSearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>extensive search</td>
<td>FSMF 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">29.64</td>
<td align="right">4371.89</td>
<td align="right">12.33</td>
<td align="right">3.98</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=FSMF,13-20%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/FSM_algorithmConfig_greedySearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>greedy search</td>
<td>FSMF 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">4.81</td>
<td align="right">4444.85</td>
<td align="right">11.88</td>
<td align="right">5.71</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=FSMF,13-20%5D%5Balgo=greedy%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/FSM_algorithmConfig_extSearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>extensive search</td>
<td>FSMD 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">44.97</td>
<td align="right">1264.15</td>
<td align="right">6.33</td>
<td align="right">4.25</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=FSMD,13-20%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/FSM_algorithmConfig_greedySearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>greedy search</td>
<td>FSMD 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">5.24</td>
<td align="right">1281.69</td>
<td align="right">6.18</td>
<td align="right">5.69</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=FSMD,13-20%5D%5Balgo=greedy%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/FSM_algorithmConfig_extSearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>extensive search</td>
<td>FSMFD 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">41.39</td>
<td align="right">4686.66</td>
<td align="right">15.83</td>
<td align="right">4.55</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=FSMFD,13-20%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/FSM_algorithmConfig_greedySearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>greedy search</td>
<td>FSMFD 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">5.7</td>
<td align="right">4729.59</td>
<td align="right">15.8</td>
<td align="right">5.5</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=FSMFD,13-20%5D%5Balgo=greedy%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/VRPH_algorithmConfig_extSearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>extensive search</td>
<td>HVRPD 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">117.67</td>
<td align="right">1297.5</td>
<td align="right">10.63</td>
<td align="right">5.67</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=VRPHD,13-20%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/VRPH_algorithmConfig_greedySearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>greedy search</td>
<td>HVRPD 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">11.23</td>
<td align="right">1346.78</td>
<td align="right">10.63</td>
<td align="right">9.69</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=VRPHD,13-20%5D%5Balgo=greedy%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/VRPH_algorithmConfig_extSearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>extensive search</td>
<td>HVRPFD 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">134.66</td>
<td align="right">5193.04</td>
<td align="right">10.6</td>
<td align="right">2.14</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=HVRPFD,13-20%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/VRPH_algorithmConfig_greedySearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>greedy search</td>
<td>HVRPFD 13-20</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">11.9</td>
<td align="right">5302.57</td>
<td align="right">10.6</td>
<td align="right">4.29</td>
<td align="right">n.a.</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrph%5D%5Binst=HVRPFD,13-20%5D%5Balgo=greedy%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
</table>


Loading and using one of the above algorithms is as simple as taking the following two steps: 

1. Download config-file (open config-file in Browser (just click on config-icon), right click 'Raw' and save target as) and
2. Code <code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(yourProblem,"yourPath/downloadedConfigFile.xml")</code>

If you do not know yet how to set up a problem and run an algorithm, please visit <a href="https://github.com/jsprit/jsprit/wiki/Simple-Example">Simple Example</a>.




