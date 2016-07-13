<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<p><strong style="color: rgb(0, 0, 255); font-family: cabinregular, Verdana, Helvetica, Arial, sans-serif;">Last checked against version: 2.1.8</strong></p>

<p><strong>GraphArea&nbsp;</strong>object has two properties that can be set to disable default algorithms and use algorithm coded in supplied object:</p>

<ul>
	<li><strong>ExternalLayoutAlgorithm&nbsp;</strong>- external layout calculation algorithm</li>
	<li><strong>ExternalOverlapRemovalAlgorithm&nbsp;</strong>- external overlap removal algorithm</li>
	<li><strong>ExternalEdgeRoutingAlgorithm&nbsp;</strong>- external edge routing algorithm</li>
</ul>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">ExternalLayoutAlgorithm</span></span></h2>

<p>To implement external layout algorithm your class must be inherited from&nbsp;<strong>IExternalLayout&lt;TVertex&gt;&nbsp;</strong>interface. The most notable members of this interface are:</p>

<ul>
	<li><strong>VertexPositions&nbsp;</strong>- vertices position data that will be calculated by this algo</li>
	<li><strong>VertexSizes&nbsp;</strong>- optional visual vertex control sizes storage</li>
	<li><strong>NeedVertexSizes&nbsp;</strong>- boolean switch. If true - visual vertex control sizes will be automaticaly calculated and inserted into the&nbsp;<strong>VertexSizes&nbsp;</strong>collection allowing it to be used during following calculation.</li>
	<li><strong>Compute()&nbsp;</strong>- this method implements actual algorithm calculation with the resulting fill of&nbsp;<strong>VertexPositions&nbsp;</strong>collection.</li>
</ul>

<pre class="brush:c#">
public class ExampleExternalLayoutAlgorithm: IExternalLayout&lt;DataVertex&gt;
    {

        public void Compute()
        {
        }

        public IDictionary&lt;DataVertex, System.Windows.Point&gt; VertexPositions
        {
            get { return null; }
        }

        public IDictionary&lt;DataVertex, System.Windows.Size&gt; VertexSizes{ get; set; }

        public bool NeedVertexSizes
        {
            get { return false; }
        }
    }</pre>

<p>&nbsp;</p>

<p><u><strong>Note that</strong></u>&nbsp;if your algorithm needs actual vertex sizes then you need to specify&nbsp;<strong>NeedVertexSizes&nbsp;</strong>propertyTRUE. In this case&nbsp;<strong>VertexSizes&nbsp;</strong>will be filled with actual vertex control sizes (if any vertices was ever preloaded into <strong>GraphArea</strong>) and sizes collection can be used in&nbsp;<strong>Compute()</strong>&nbsp;method. Here is example code for such case:</p>

<pre class="brush:c#">
//IF NeedVertexSizes set to false and/or you need sizes before calc for some reason
            var graph = new GraphExample();
            gg_Area.ExternalLayoutAlgorithm = new ExampleExternalLayoutAlgorithm();
            gg_Area.PreloadVertexes(graph); //preload vertices
            var sizes = gg_Area.GetVertexSizes(); //calculate and get vertex sizes
            //... DO SMTH ...
            gg_Area.RelayoutGraph(); // call relayout to generate graph as vertices already has been added

            //IF NeedVertexSizes set to True
            var graph = new GraphExample();
            gg_Area.ExternalLayoutAlgorithm = new ExampleExternalLayoutAlgorithm();
            gg_Area.GenerateGraph(graph); // generate graph</pre>

<p>&nbsp;</p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">ExternalOverlapRemovalAlgorithm</span></span></h2>

<p>To implement external overlap removal algorithm your class must be inherited from&nbsp;<strong>IExternalOverlapRemoval&lt;TVertex&gt;</strong>&nbsp;interface. The most notable members of this interface are:</p>

<ul>
	<li><strong>Rectangles</strong>&nbsp;- this collection is filled automaticaly before calling&nbsp;<strong>Compute()</strong>&nbsp;method and contains vertex controls size data.</li>
	<li><strong>Compute()&nbsp;</strong>- overlap removal algorithm implementaion that fills&nbsp;<strong>Rectangles&nbsp;</strong>collection with the results of computation.</li>
</ul>

<pre class="brush:c#">
public class ExampleExternalOverlapRemovalAlgorithm: IExternalOverlapRemoval&lt;DataVertex&gt;
    {
        public IDictionary&lt;DataVertex, System.Windows.Rect&gt; Rectangles { get; set; }

        public void Compute()
        {
            throw new NotImplementedException();
        }
    }</pre>

<p>&nbsp;</p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">ExternalEdgeRoutingAlgorithm</span></span></h2>

<p>To implement external edge routing algorithm your class must be inherited from&nbsp;<strong>IExternalEdgeRouting&lt;TVertex, TEdge&gt;</strong>&nbsp;interface. The most notable members of this interface are:</p>

<ul>
	<li><strong>VertexSizes&nbsp;</strong>- current vertices sizes. Auto filled before&nbsp;<strong>Compute()</strong>&nbsp;call.</li>
	<li><strong>VertexPositions&nbsp;</strong>- current vertices positions. Autofilled before&nbsp;<strong>Compute()</strong>&nbsp;call.</li>
	<li><strong>Compute()</strong>&nbsp;- edge routing algorithm implementaion that fills&nbsp;<strong>EdgeRoutes&nbsp;</strong>collection with the results of computation.</li>
	<li><strong>ComputeSingle()&nbsp;</strong>- compute edge routing for single data edge and return new route path.</li>
	<li><strong>UpdateVertexData()&nbsp;</strong>- update vertex data inside algorithm data storage. Can be essebtial when you need to recalculate edge routing for single edge or all vertex edges.</li>
</ul>

<pre class="brush:c#">
public class ExampleExternalEdgeRoutingAlgorithm&lt;TVertex, TEdge&gt; : 
        IExternalEdgeRouting&lt;TVertex, TEdge&gt;
    {
        public void Compute()
        {
        }

        public IDictionary&lt;TVertex, System.Windows.Rect&gt; VertexSizes { get; set; }

        public IDictionary&lt;TVertex, System.Windows.Point&gt; VertexPositions { get; set; }

        Dictionary&lt;TEdge, System.Windows.Point[]&gt; _edgeRoutes;
        public IDictionary&lt;TEdge, System.Windows.Point[]&gt; EdgeRoutes { get { return _edgeRoutes; }}
        
        public System.Windows.Point[] ComputeSingle(TEdge edge) { return null; }

        public void UpdateVertexData(TVertex vertex, System.Windows.Point position, System.Windows.Rect size) { }
    }
</pre>
