# Force directed position algo #
This method is a continuous repeat simple amending iterations. On each step there is a force, acting on each vertex calculates. Algorithm advance all nodes, but current, and if there is an edge, it sets attract force for theese two nodes, and for all it sets repulse force, like an electrostatic interaction between nuclei. Look at this implementation, and read the comments below:

```
 mass = any standart mass;
 iterateGravity()
 {
1    mass = any standart mass;
2    for each node
     {
3        for each associate node
4            other->addA (attractForce (current, mass, other));

5        for all nodes
6            other->addA (repulseForce (current, mass, other));
     }

7    for all nodes
     {
8        current_node->applayAcceleration (timestep, resistance);
9        current_node->applayVelocity (timestep);
10       current_node->shedAcceleration();
     }
 }
```
Lines:<br>
<b>1</b> Sets mass, it's indifferent, which mass has a vertex, unless <b>mass</b> != 0.<br>
<b>2</b> Circle to list all nodes as being current.<br>
<b>3</b>,<b>4</b> Attract all attached nodes <br>
<b>5</b>,<b>6</b> repulse all bodies.<br>
<b>7</b>-<b>10</b> Move nodes, and prepare to next iteration.<br>
This function calls about 10 times per second.<br>
<h2>Forces calculus implementation</h2>
<pre><code> Vector attractForce (Node* from, int frmass, Node* to)<br>
 {<br>
1    Vector displacement = from-&gt;displ (to-&gt;coor());<br>
2    len = lenght (displacement);<br>
3    if (len &lt; minDist) lensq = minDist;<br>
<br>
4    Vector force = frmass * attrK * displacement/(len^4);<br>
<br>
5    return force;<br>
 }<br>
 Vector repulseForce (Node* from, int frmass, Node* to)<br>
 {<br>
     Vector displacement = from-&gt;displ (to-&gt;coor());<br>
     len = lenght (displacement);<br>
     if (len &lt; minDist) lensq = minDist;<br>
<br>
6    Vector force = - frmass * attrK * displacement/(len^8);<br>
<br>
     return force;<br>
 }<br>
</code></pre>

Lines:<br>
<b>1</b> Calculate the vector of displacement from <b>from</b> node to <b>to</b> node,<br>
<b>2</b> and a distance between them.<br>
<b>3</b> Constrain a <b>len</b> to beeng longer then <b>minDist</b>. I need it to prevent a huge forces, which inversely depends on the <b>len</b>.<br>
<b>4</b> And finally calculate force by a law, like the Newton's gravitational.(therefore this method calls "gravity based"),<br>
<b>5</b> and return it.<br>
<b>6</b> Repulce force calculation differs from attractive only by a minus, and a power of distance. Difference in power is needed to create potential wells in a "gravitational field", and the system reaches equilibrium.<br>
<br>
This is all, this simple code has a fine effect.