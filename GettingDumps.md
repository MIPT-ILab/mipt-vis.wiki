# ICC #

To dump IR in ICC use the following command line:
```
icc <your src-file> -mP2OPT_il0_print=<num>
```
where _num_ is a phase number.<br>
<b>Stderr</b> is used as the output stream.<br>
<br>
If <i>num</i> = -1 then the dump will be printed after each phase.<br>
Phase numbering isn't successive, the numbers of phases seem to be chosen at random.<br>
<br>
Numbers of the most useful phases:<br>
<ul><li>6    - after building CFG<br>
</li><li>2510 - after some optimizations.<br>
<br>
<h1>GCC</h1>
To dump IR in GCC use the following command line:<br>
<pre><code>gcc &lt;your src-file&gt; -df<br>
</code></pre>
The output will be in src-file.cfg