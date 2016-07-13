<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<p>&nbsp;</p>

<p>This tutorial uses basic/default graph configuration and visual templates. If you want to customize your graph behaviors and look please read following tutorials.</p>

<p><span style="color:#0000FF;"><strong>Last checked against version: 2.1.8</strong></span><br />
<strong>Note: You can find detailed and commented example projects in the library sources.</strong></p>

<p><br />
There are 2 methods of graph generation available.</p>

<ol>
	<li>Create and fill graph data, create <strong>GXLogicCore</strong> object and then call&nbsp;GenerateGraph(graph)&nbsp;method. This approach lets <strong>GraphArea</strong> to generate visuals automatically. Method is explained below.</li>
	<li>Create and fill graph data. manually create custom&nbsp;<strong>VertexControl</strong>s,&nbsp;<strong>EdgeControl</strong>s and inject them into&nbsp;<strong>GraphArea</strong>. Assign data graph to <strong>GXLogicCore.Graph</strong>&nbsp;property and call&nbsp;<strong>GraphArea.RelayoutGraph()</strong>. This method allows manual handling of customized objects. Method is explained in the end of the article.</li>
</ol>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Method 1. Automatic visual handling.</span></span></h2>

<p>To start using GraphX library you only need to do the following:</p>

<ol>
	<li>Define your visual control and data types based on the GraphX core types.</li>
	<li>Code to create corresponding objects (XAML or code-behind)</li>
	<li>Generate data graph, logic object and invoke generation method</li>
</ol>

<p>First of all let&#39;s define all the classes we will need for the graph operations. This will be:</p>

<ul>
	<li>Layout visual object (must derive from&nbsp;<strong>GraphArea&lt;TVertex, TEdge, TGraph&gt;</strong>&nbsp;class)</li>
	<li>Logic core object (must derive from<strong> IGXLogicCore&lt;TVertex, TEdge, TGraph&gt;</strong> interface)</li>
	<li>Graph data object (must derive from QuickGraph&#39;s&nbsp;<strong>IBidirectionalGraph</strong>)</li>
	<li>Vertex data object (must derive from&nbsp;<strong>VertexBase</strong>)</li>
	<li>Edge data object (must derive from&nbsp;<strong>EdgeBase&lt;VertexBase&gt;</strong>)</li>
</ul>

<p><strong>PLEASE NOTE: All derived classes must implement parameterless constructors for feature compatibility such as save/load graphs!</strong><br />
<br />
For example:</p>

<pre class="brush:c#">
    //Layout visual class
    public class GraphAreaExample : GraphArea&lt;DataVertex, DataEdge, BidirectionalGraph&lt;DataVertex, DataEdge&gt;&gt; { }

    //Graph data class
    public class GraphExample : BidirectionalGraph&lt;DataVertex, DataEdge&gt; { }

    //Logic core class
    public class GXLogicCoreExample : GXLogicCore&lt;DataVertex, DataEdge, BidirectionalGraph&lt;DataVertex, DataEdge&gt;&gt; { }

    //Vertex data object
    public class DataVertex: VertexBase
    {
        /// &lt;summary&gt;
        /// Some string property for example purposes
        /// &lt;/summary&gt;
        public string Text { get; set; }

        public override string ToString()
        {
            return Text;
        }
    }

    //Edge data object
    public class DataEdge: EdgeBase&lt;DataVertex&gt;
    {
        public DataEdge(DataVertex source, DataVertex target, double weight = 1)
			: base(source, target, weight)
        {
        }

        public DataEdge()
            : base(null, null, 1)
        {
        }

        public string Text { get; set; }

        public override string ToString()
        {
            return Text;
        }
    }</pre>

<p>Now you need to create&nbsp;<strong>GraphArea</strong>&nbsp;visual object. The best practice is to use&nbsp;<strong>ZoomControl</strong>&nbsp;included into the GraphX library as the wrapper for our custom&nbsp;<strong>GraphAreaExample</strong>&nbsp;control. This approach will help us to handle zooming, scaling and other display actions without any problems. For example, in XAML it will look like:</p>

<pre class="brush:c#">
        xmlns:graphxctrl=&quot;clr-namespace:GraphX.Controls;assembly=GraphX.WPF.Controls&quot;
        xmlns:local=&quot;clr-namespace:ShowcaseApp.WPF&quot;  

                        &lt;graphxctrl:ZoomControl x:Name=&quot;gg_zoomctrl&quot;&gt;
                            &lt;local:GraphAreaExample x:Name=&quot;gg_Area&quot;/&gt;
                        &lt;/graphxctrl:ZoomControl&gt;</pre>

<p>Now we need to create the data graph and fill it with the data.</p>

<p><strong>PLEASE NOTE:</strong> All edge and vertex data properties MUST have unique positive number assigned to ID property. Nowadays this is done automatically whenever you add new <strong>VertexControl</strong> or <strong>EdgeControl</strong> or run <strong>GraphArea::GenerateGraph()</strong> method. Several GraphX features such as serialization depends on it!</p>

<pre class="brush:c#">
            Random Rand = new Random();

            //Create data graph object
            var graph = new GraphExample();

            //Create and add vertices using some DataSource for ID&#39;s
            foreach (var item in DataSource.Take(100))
                graph.AddVertex(new DataVertex() { ID = item.ID, Text = item.Text });

            var vlist = graph.Vertices.ToList();
            //Generate random edges for the vertices
            foreach (var item in vlist)
            {
                if (Rand.Next(0, 50) &gt; 25) continue;
                var vertex2 = vlist[Rand.Next(0, graph.VertexCount - 1)];
                graph.AddEdge(new DataEdge(item, vertex2, Rand.Next(1, 50)) 
                      { Text = string.Format(&quot;{0} -&gt; {1}&quot;,item, vertex2) });
            }</pre>

<p>With this approach we now have data graph object with 100 vertices and aprox. 50 edges.&nbsp;</p>

<p>At this point we have class definitions and raw graph data. Now we need to create object responsible for logic operations&nbsp;and specify calculation settings.</p>

<pre class="brush:c#">
            var LogicCore = new GXLogicCoreExample();
            //This property sets layout algorithm that will be used to calculate vertices positions
            //Different algorithms uses different values and some of them uses edge Weight property.
            LogicCore.DefaultLayoutAlgorithm = GraphX.LayoutAlgorithmTypeEnum.KK;
            //Now we can set optional parameters using AlgorithmFactory
            //NOTE: default parameters can be automatically created each time you change Default algorithms
            LogicCore.DefaultLayoutAlgorithmParams = 
                               LogicCore.AlgorithmFactory.CreateLayoutParameters(GraphX.LayoutAlgorithmTypeEnum.KK);
            //Unfortunately to change algo parameters you need to specify params type which is different for every algorithm.
            ((KKLayoutParameters)LogicCore.DefaultLayoutAlgorithmParams).MaxIterations = 100;

            //This property sets vertex overlap removal algorithm.
            //Such algorithms help to arrange vertices in the layout so no one overlaps each other.
            LogicCore.DefaultOverlapRemovalAlgorithm = GraphX.OverlapRemovalAlgorithmTypeEnum.FSA;
            //Setup optional params
            LogicCore.DefaultOverlapRemovalAlgorithmParams =
                              LogicCore.AlgorithmFactory.CreateOverlapRemovalParameters(GraphX.OverlapRemovalAlgorithmTypeEnum.FSA);
            ((OverlapRemovalParameters)LogicCore.DefaultOverlapRemovalAlgorithmParams).HorizontalGap = 50;
            ((OverlapRemovalParameters)LogicCore.DefaultOverlapRemovalAlgorithmParams).VerticalGap = 50;

            //This property sets edge routing algorithm that is used to build route paths according to algorithm logic.
            //For ex., SimpleER algorithm will try to set edge paths around vertices so no edge will intersect any vertex.
            LogicCore.DefaultEdgeRoutingAlgorithm = GraphX.EdgeRoutingAlgorithmTypeEnum.SimpleER;

            //This property sets async algorithms computation so methods like: Area.RelayoutGraph() and Area.GenerateGraph()
            //will run async with the UI thread. Completion of the specified methods can be catched by corresponding events:
            //Area.RelayoutFinished and Area.GenerateGraphFinished.
            LogicCore.AsyncAlgorithmCompute = false;

            //Finally assign logic core to GraphArea object
            gg_Area.LogicCore = LogicCore;
</pre>

<p>As you see in the example code above, we can setup default graph algorithms and behaviors optionally. Default algorithms are used if no external algorithm of the same type is assigned by the user. For more info you can read&nbsp;<a href="https://graphx.codeplex.com/wikipage?title=Using%20external%20calculation%20algorithms&amp;referringTitle=Basic%20GraphX%20usage%20tutorial">Using external calculation algorithms</a>.</p>

<p>To generate and display visual graph all what we need is to call&nbsp;<strong>gg_Area::GenerateGraph()</strong>&nbsp;method for <strong>GraphArea</strong> control created in the example above. Optionally you can use param to specify if you want the edges to be generated after this method call.</p>

<pre class="brush:c#">
//Also we specified optional param to generate edges
gg_Area.GenerateGraph(true);</pre>

<p>To relayout already built graph you can use this method:</p>

<pre class="brush:c#">
//Optional param specifies if edges should be automatically generated
gg_Area.RelayoutGraph(true);</pre>

<p>In the terms of performance edge controls are not created automatically though you can do it by specifying&nbsp;<strong>generateAllEdges</strong>&nbsp;parameter in the graph generation/relayout methods or manually using <strong>GraphArea::GenerateAllEdges()</strong>&nbsp;and&nbsp;<strong>GraphArea::GenerateEdgesForVertex()</strong>&nbsp;to generate all possible edges or edges for specified vertex only.&nbsp;</p>

<p>Remember that edge routing points are calculated in&nbsp;<strong>RelayoutGraph()&nbsp;</strong>stage but new route points are applied in&nbsp;<strong>GenerateAllEdges()</strong>&nbsp;or&nbsp;<strong>GenerateEdgesForVertex()</strong>&nbsp;methods when visual edges are being generated. Individual edge recalculations are performed on each <strong>EdgeControl::Render</strong>&nbsp;pass if current ER algorithm allows such operation.</p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Method 2. Manual handling of custom visuals.</span></span></h2>

<p>We will skip needed classes definitions as they are the same as in Method 1.<br />
First of all lets create sample data objects:</p>

<pre class="brush:c#">
            //Create data graph object
            var graph = new GraphExample();

            //Create and add vertices
            graph.AddVertex(new DataVertex() { ID = 1, Text = &quot;Item 1&quot; });
            graph.AddVertex(new DataVertex() { ID = 2, Text = &quot;Item 2&quot; });
            var v1 = graph.Vertices.First();
            var v2 = graph.Vertices.Last();
            var e1 = new DataEdge(v1, v2, 1) { Text = &quot;1 -&gt; 2&quot; }
            graph.AddEdge(e1);
            gg_Area.LogicCore.Graph = graph;</pre>

<p>Next we create and add visual objects manually:</p>

<pre class="brush:c#">
             //VC DataContext will be bound to v1 by default. You can control this by specifying additional property in the constructor
             var vc1 = new VertexControl(v1);
             gg_Area.AddVertex(v1, vc1);
             var vc2 = new VertexControl(v2);
             gg_Area.AddVertex(v2, vc2);

             var ec = new EdgeControl(e1, vc1, vc2);
             gg_Area.InsertEdge(e1, ec); //inserts edge into the start of the children list to draw it below vertices</pre>

<p>Now the final part where we create logic core and call relayout method to create visualization:</p>

<pre class="brush:c#">
//Create logic core
var LogicCore = new GXLogicCoreExample() { Graph = graph };
//Assign data graph
gg_Area.LogicCore = LogicCore;
//Call relayout. Additional parameters shows that edges must be created or updated if any exists.
gg_Area.RelayoutGraph(true);</pre>

<p>&nbsp;</p>

<p>&nbsp;</p>
