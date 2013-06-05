jsprit is a multi-module project and consist of:
- jsprit-core
- jsprit-analysis
- jsprit-instances
- jsprit-examples

It is hosted in this repository:

[git://github.com/jsprit/mvn-rep.git](git://github.com/jsprit/mvn-rep.git)

To use one of these modules, add the following lines to your pom. At first, the repository to tell maven where to find the module-artifact:

Snapshots:
<pre><code>&lt;repository&gt;
   &lt;id&gt;jsprit-snapshots&lt;/id&gt;
   &lt;url&gt;https://github.com/jsprit/mvn-rep/raw/master/snapshots&lt;/url&gt;
&lt;/repository&gt;
</code></pre>

Releases:
<pre><code>&lt;repository&gt;
   &lt;id&gt;jsprit-releases&lt;/id&gt;
   &lt;url&gt;https://github.com/jsprit/mvn-rep/raw/master/releases&lt;/url&gt;
&lt;/repository&gt;
</code></pre>

and the artifact-dependency itself:
<pre><code>&lt;dependency&gt;
   &lt;groupId&gt;jsprit&lt;/groupId&gt;
   &lt;artifactId&gt;${module-name}&lt;/artifactId&gt;
   &lt;version&gt;${module-name}&lt;/version&gt;
&lt;/dependency&gt;
</code></pre>

For example, if you want to use the release v0.0.1 of jsprit-core, add:
<pre><code>&lt;dependency&gt;
   &lt;groupId&gt;jsprit&lt;/groupId&gt;
   &lt;artifactId&gt;jsprit-core&lt;/artifactId&gt;
   &lt;version&gt;0.0.1&lt;/version&gt;
&lt;/dependency&gt;
</code></pre>





