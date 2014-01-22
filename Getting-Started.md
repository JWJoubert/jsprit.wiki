jsprit is a multi-module project and consists of:
- jsprit-core
- jsprit-analysis
- jsprit-instances
- jsprit-examples

It is hosted in this repository:

[https://github.com/jsprit/mvn-rep](https://github.com/jsprit/mvn-rep.git)

####Maven way
To use one of these modules, add the following lines to your pom. At first, tell Maven where to find the module-artifacts, i.e. add the jsprit-repository. If you want to use snapshots, add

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

Now tell Maven how to identify the module-artifact in this repository by adding the artifact-dependency itself:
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

[Add the latest snapshot to your pom](https://github.com/jsprit/jsprit/wiki/Add-latest-snapshot-to-your-pom).

[Add the latest release to your pom](https://github.com/jsprit/jsprit/wiki/Add-latest-release-to-your-pom).

####Jar classpath way
If you do not want Maven to manage your dependencies, go to [snapshot-jars](https://github.com/jsprit/mvn-rep/tree/master/snapshots/jsprit) or [realease-jars](https://github.com/jsprit/mvn-rep/tree/master/releases/jsprit) to download jsprit-binaries directly. Just click on the jar-file you want to download and use the 'Raw'-button to actually download it. Put the jars into your classpath. Note that you then need to put all [dependencies](https://github.com/jsprit/jsprit/wiki/Modules-and-Dependencies) jsprit relies on manually to your classpath as well.

Go ahead and show me a [simple example](https://github.com/jsprit/jsprit/wiki/Simple-Example) of how to setup and solve a vehicle routing problem.




