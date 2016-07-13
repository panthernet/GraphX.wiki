<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<p><strong style="font-family: cabinregular, Verdana, Helvetica, Arial, sans-serif; color: rgb(0, 0, 255);">Last checked against version: 2.1.8</strong></p>

<p>To be able to drag vertexes along the field you can use&nbsp;<strong>DragBehaviour&nbsp;</strong>in&nbsp;<strong>VertexControl</strong>&nbsp;template. For ex.:&nbsp;</p>

<pre class="brush:c#">
&lt;!-- VERTEX DRAGGING CONTROL --&gt;
        &lt;Setter Property=&quot;local:DragBehaviour.IsDragEnabled&quot;
                Value=&quot;True&quot; /&gt;
        &lt;Setter Property=&quot;gxl:DragBehaviour.UpdateEdgesOnMove&quot;
                Value=&quot;True&quot; /&gt;
        &lt;Setter Property=&quot;local:DragBehaviour.X&quot;
                Value=&quot;{Binding RelativeSource={RelativeSource Self},Path=(local:GraphAreaExample.X),Mode=TwoWay}&quot; /&gt;
        &lt;Setter Property=&quot;local:DragBehaviour.Y&quot;
                Value=&quot;{Binding RelativeSource={RelativeSource Self},Path=(local:GraphAreaExample.Y),Mode=TwoWay}&quot; /&gt;
</pre>

<p><br />
Additional attached properties of&nbsp;<strong>DragBehaviour</strong>:</p>

<ul>
	<li><span style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent; text-decoration: underline;"><strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">UpdateEdgesOnMove</strong></span><span style="background-color: transparent; line-height: 19.015625px;">&nbsp;- specifies that edge routing points should be updated while dragging vertex if any ER algorithm has been used on the layout calculation stage.</span></li>
	<li><span style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent; text-decoration: underline;"><strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">IsDragging</strong></span><span style="background-color: transparent; line-height: 19.015625px;">&nbsp;- specifies that control is being dragged.</span></li>
	<li><span style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent; text-decoration: underline;"><strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">IsTagged</strong></span><span style="background-color: transparent; line-height: 19.015625px;">&nbsp;- implemented to &quot;tag&quot; controls in a group that for ex. allows to mark or drag such group members with a single action. Example for that feature can be found in the Showcase app.</span></li>
</ul>

<p>Also you can set drag mode for all verices at once from code using&nbsp;<strong>GraphArea.SetVerticesDrag()</strong>&nbsp;method.</p>
