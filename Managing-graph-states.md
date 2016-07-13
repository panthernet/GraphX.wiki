<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<p><span style="color: #253340; font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 19.015625px;"><strong style="text-align: center;">&nbsp;</strong></span><strong style="font-family: cabinregular, Verdana, Helvetica, Arial, sans-serif; color: rgb(0, 0, 255);">Last checked against version: 2.1.8</strong></p>

<p>All graph states operations are performed through&nbsp;<strong>GraphArea::StateStorage</strong>&nbsp;property. Following methods are exposed for the end user:</p>

<ul style="margin-left: 40px;">
	<li><strong>public bool ContainsState(string id)</strong>&nbsp;- returns true if state with specified ID exists within states collection.</li>
	<li><strong>public GraphState&lt;TVertex, TEdge, TGraph&gt; GetState(string id)</strong>&nbsp;- get graph state by specified id. Null value will be returned if no state with such id exists.</li>
	<li><strong>public Dictionary&lt;string, GraphState&lt;TVertex, TEdge, TGraph&gt;&gt; GetStates()</strong>&nbsp;- get the list of all available states.</li>
	<li><strong>public void LoadState(string id)</strong>&nbsp;- load and display graph state by specified id. Note that&nbsp;<strong>GraphArea::Graph</strong>, <strong>GraphArea::VertexList</strong>, <strong>GraphArea::EdgesList</strong>&nbsp;properties will be overwritten.</li>
	<li><strong>public void RemoveState(string id)</strong>&nbsp;- remove state by specified id.</li>
	<li><strong>public void SaveState(string id, string description = &quot;&quot;)&nbsp;</strong>- save current graph state using specified id and optional state description.</li>
</ul>

<p><br />
When graph state is saved then following actions are performed:</p>

<ol style="margin-left: 40px;">
	<li><strong>GraphArea::Graph&nbsp;</strong>property are copied.</li>
	<li>Vertex positions are copied.</li>
	<li>All visible edges data with route points are copied.</li>
</ol>

<p><br />
Note&nbsp;that algorithms and animations are&nbsp;NOT&nbsp;currently being saved into the states.<br />
<br />
When graph state is loaded then following actions are performed:</p>

<ol style="margin-left: 40px;">
	<li>All vertex and edge visual controls are deleted.</li>
	<li><strong>GraphArea::Graph</strong> property loaded from state.</li>
	<li>All visual vertices are loaded and saved positions are applied.</li>
	<li>All visual edges are loaded.</li>
</ol>
