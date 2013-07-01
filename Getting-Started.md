jsprit is a multi-module project and consists of:
- jsprit-core
- jsprit-analysis
- jsprit-instances
- jsprit-examples

It is hosted in this repository:

[https://github.com/jsprit/mvn-rep](https://github.com/jsprit/mvn-rep.git)

To use one of these modules, add the following lines to your pom. At first, the repository to tell maven where to find the module-artifact. If you want to use snapshots, add

<pre><code>&lt;repository&gt;
   &lt;id&gt;jsprit-snapshots&lt;/id&gt;
   &lt;url&gt;https://github.com/jsprit/mvn-rep/raw/master/snapshots&lt;/url&gt;
&lt;/repository&gt;
</code></pre>

and for releases, add
<pre><code>&lt;repository&gt;
   &lt;id&gt;jsprit-releases&lt;/id&gt;
   &lt;url&gt;https://github.com/jsprit/mvn-rep/raw/master/releases&lt;/url&gt;
&lt;/repository&gt;
</code></pre>

Now tell maven how to identify the module-artifact in this repository by adding the artifact-dependency itself:
<pre><code>&lt;dependency&gt;
   &lt;groupId&gt;jsprit&lt;/groupId&gt;
   &lt;artifactId&gt;${module-name}&lt;/artifactId&gt;
   &lt;version&gt;${version}&lt;/version&gt;
&lt;/dependency&gt;
</code></pre>

For example, if you want to use the release v0.0.3 of jsprit-core, add:
<pre><code>&lt;dependency&gt;
   &lt;groupId&gt;jsprit&lt;/groupId&gt;
   &lt;artifactId&gt;jsprit-core&lt;/artifactId&gt;
   &lt;version&gt;0.0.3&lt;/version&gt;
&lt;/dependency&gt;
</code></pre>

<strong>Note that as long as versions 0.0.x for releases and snapshots are used, the api can change frequently. Thus, it is recommended to use the latest 0.0.x snapshot at this stage, since all further examples are adapted to the latest snapshot. Changes in the api are logged [here](https://github.com/jsprit/jsprit/wiki/Changelog), such that you can fix your code easily.</strong>

[Add the latest snapshot to your pom](https://github.com/jsprit/jsprit/wiki/Add-latest-snapshot-to-your-pom).

Go ahead and show me a [simple example](https://github.com/jsprit/jsprit/wiki/Simple-Example) of how to setup and solve a vehicle routing problem.




