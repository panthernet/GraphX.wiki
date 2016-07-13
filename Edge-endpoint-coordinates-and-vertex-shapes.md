<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<p><span style="color: rgb(37, 51, 64); font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 19.015625px;"><strong style="text-align: center;">&nbsp;</strong></span><strong style="font-family: cabinregular, Verdana, Helvetica, Arial, sans-serif; color: rgb(0, 0, 255);">Last checked against version: 2.1.8</strong></p>

<p>&nbsp; &nbsp;All of the vertices uses rectangle shape as the default. Vertex shape affects how edge endpoints are calculated when edge is connected to the vertex. So it&#39;s looks like invisible math shape behind the vertex control which affects where the edge endpoint will be set for a vertex.&nbsp;<br />
To provide better visual quality it is wise to have similar vertex math shape and visual shape (template). For different vertex representations there are several commonly used shapes available such as:</p>

<ul style="margin-left: 40px;">
	<li>Rectangle</li>
	<li>Diamond</li>
	<li>Triangle</li>
	<li>Circle</li>
</ul>

<p><br />
This approach is cost-effective as real visual shape-into-math conversion is cost-ineffective and can be done only in custom cases.<br />
You can change vertex math shape for each vertex individualy using this property:</p>

<pre class="brush:c#">
VertexControl.MathShape { get; set; }
</pre>

<p>Or you can set it for all vertices at once using this method:</p>

<pre class="brush:c#">
GraphArea.SetVerticesMathShape(VertexShape shape)
</pre>
