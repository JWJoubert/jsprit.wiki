jsprit is a multi-module project and consist of:
- jsprit-core
- jsprit-analysis
- jsprit-instances
- jsprit-examples

It is hosted in this repository:

[git://github.com/jsprit/mvn-rep.git](git://github.com/jsprit/mvn-rep.git)

To use one of these modules, add the following lines to your pom. At first, the repository to tell maven where to find the module-artifact:

<pre><code>&lt;repository&gt;
   <id>jsprit-snapshots</id>
   <url>https://github.com/jsprit/mvn-repo/raw/master/snapshots</url>
&lt;/repository&gt;
</code></pre>

and the artifact-dependency itself:




