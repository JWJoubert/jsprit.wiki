This example shows you how to read and solve a Solomon problem instance.

Make sure, you added the following lines to your pom.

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
  &lt;dependency&gt;
    &lt;groupId&gt;jsprit&lt;/groupId&gt;
    &lt;artifactId&gt;jsprit-instances&lt;/artifactId&gt;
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

Download the problem instance (for instance [here](http://neo.lcc.uma.es/vrp/vrp-instances/capacitated-vrp-with-time-windows-instances/)). Here, it assumed that you put the instance file into a folder called 'input'.
Read the problem