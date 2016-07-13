<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<p><strong style="font-family: cabinregular, Verdana, Helvetica, Arial, sans-serif; color: rgb(0, 0, 255);">Last checked against version: 2.1.8</strong></p>

<p><u>Please note that default template doesn&#39;t contain highlighting</u>.&nbsp;Please refer to ShowcaseApp.WPF app (<a href="https://github.com/panthernet/GraphX/blob/PCL/Examples/ShowcaseApp.WPF/Templates/ThemedGraphXTemplates.xaml" title="">Themed Graph</a>) to see an example.<br style="color: #253340; font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 19.015625px;" />
<br />
Highlight function works through attached properties mechanics and supports 2 types of visual controls:&nbsp;<strong>VertexControl&nbsp;</strong>and&nbsp;<strong>EdgeControl</strong>.&nbsp;<strong>MouseEnter&nbsp;</strong>/&nbsp;<strong>MouseLeave&nbsp;</strong>events are used to track down highlighting time.<br />
<strong>HighlightBehaviour</strong>&nbsp;static class supports several settings to define how the highlighting exactly works:</p>

<ul>
	<li><strong>IsHighlightEnabled&nbsp;</strong>= true/false - specifies that behavior is enabled and corresponding events are listened.</li>
	<li><strong>HighlightControl&nbsp;</strong>= Vertex/Edge/VertexAndEdge &ndash; specifies what control types will be affected by highlighting.</li>
	<li><strong>HighlightEdges&nbsp;</strong>= In/Out/All &ndash; specifies exact edge types affected by highlighting (if any)</li>
	<li><strong>HighlightStrategy&nbsp;</strong>&ndash; not yet implemented.</li>
	<li><strong>Highlighted&nbsp;</strong>&ndash; specifies that control has been highlighted. By default it is set automatically but you can change this property directly to manualy control highlighting feature.</li>
</ul>

<p><br />
Basicaly all you need is to define the settings (if you are not satisfied with default values) and use XAML Style triggers for the property Highlighted, for ex.:</p>

<pre class="brush:c#">
&lt;Setter Property=&quot;local:HighlightBehaviour.IsHighlightEnabled&quot;
                Value=&quot;True&quot; /&gt;
        &lt;Setter Property=&quot;local:HighlightBehaviour.HighlightControl&quot;
                Value=&quot;VertexAndEdge&quot; /&gt;
        &lt;Setter Property=&quot;local:HighlightBehaviour.HighlightEdges&quot; 
                Value=&quot;Out&quot;/&gt;
        &lt;Style.Triggers&gt;
            &lt;Trigger Property=&quot;local:HighlightBehaviour.Highlighted&quot; Value=&quot;True&quot;&gt;
                &lt;Setter Property=&quot;Background&quot; Value=&quot;Gold&quot;/&gt;
            &lt;/Trigger&gt;
            &lt;Trigger Property=&quot;local:HighlightBehaviour.Highlighted&quot; Value=&quot;False &quot;&gt;
                &lt;Setter Property=&quot;Background&quot; Value=&quot;#FFE3E3E3&quot;/&gt;
            &lt;/Trigger&gt;
        &lt;/Style.Triggers&gt;
</pre>

<p>This one will color <strong>Background </strong>property of the control into <strong>Gold</strong> color.<br />
<u>TIP</u>: It is possible to change <strong>Visibility </strong>property of the control on trigger so related controls will be shown/hidden on mouse over (Note that controls must exist for that to happen).<br style="color: #253340; font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 19.015625px;" />
<br />
In the terms of performance edge controls are not created automatically though you can do it manually using&nbsp;<strong>GraphArea</strong>. <strong>GenerateAllEdges()&nbsp;</strong>and&nbsp;<strong>GraphArea</strong>. <strong>GenerateEdgesForVertex()&nbsp;</strong>to generate all possible edges or edges for specified vertex only. Or you can use additional parameters in a call to&nbsp;<strong>GenerateGraph&nbsp;</strong>and&nbsp;<strong>RelayoutGraph&nbsp;</strong>to generate visual edges.</p>
