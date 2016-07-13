<div class="WikiContent" id="WikiContent" style="margin: 15px 0px 0px; padding: 0px; border: 0px; outline: 0px; font-size: 13px; vertical-align: baseline; background-color: transparent; width: 650px; word-wrap: break-word; color: #253340; font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; line-height: 19.015625px;">
<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<div class="wikidoc" style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;"><strong>&nbsp;</strong><span style="color: rgb(37, 51, 64); font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 19.015625px;"><strong style="text-align: center;">&nbsp;</strong></span><strong style="font-family: cabinregular, Verdana, Helvetica, Arial, sans-serif; color: rgb(0, 0, 255);">Last checked against version: 2.1.8</strong></div>

<div class="wikidoc" style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">&nbsp;</div>

<div>
<p>Some times performance matters. GraphX have some common logical enchancements that works toward the performance improvement but sometimes that is not enough. In this article i&#39;ll show you some custom ways to improve performance a little bit more.</p>

<p>&nbsp;</p>

<h3><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Introduction into rendering performance</span></span></h3>
You can find a lot of articles over the internet about WPF overall performance and tips. So i&#39;ll say the basics.: the simplier object you want to draw - the more performant your App overall. I&#39;ve tried to find the golden middle between the performance and features so i&#39;ve used Panel (same as Canvas in terms of performance) as layout area and Control as drawed object.&nbsp;<br />
When you work with hundreds of objects it realy matters how you design templates or handle events (especialy WPF bubble events). That is why so important to performance-affected features optional.
<h3 style="font-size: 1.1em; border: 0px; outline: 0px; vertical-align: baseline; color: #253340; line-height: 1.4em; font-family: 'Segoe UI Semibold', Segoe-Semibold, Tahoma, Arial, Helvetica, sans-serif; font-weight: normal; letter-spacing: 1px; margin-top: 20px !important; margin-bottom: 15px !important; background-color: transparent !important;">Rendering performance tips</h3>

<ol>
	<li>You can significantly optimize rendering speed by using&nbsp;<strong>GraphArea::CacheMode</strong>&nbsp;property correctly. Generaly it can be setup to render all GraphArea objects in one pass into bitmap image that will be rendered on screen. This approach is effective for dense graphs with many edges as Bitmap is limited by 2048x2048 texture size. Also in this case the rendering quality suffers when using large zoom as bitmap isn&#39;t vector and will became pixelated. You must play with the settings and see if this approach satisfies your needs.&nbsp;

	<pre class="brush:c#">
CacheMode = new BitmapCache(2) 
{ EnableClearType = false, SnapsToDevicePixels = true };</pre>
	&nbsp;where 2 is objects scale ratio, bigger the value better the zoom quality but image size is also bigger so overal graph size possibly be smaller.</li>
</ol>

<h3 style="font-size: 1.1em; border: 0px; outline: 0px; vertical-align: baseline; color: #253340; line-height: 1.4em; font-family: 'Segoe UI Semibold', Segoe-Semibold, Tahoma, Arial, Helvetica, sans-serif; font-weight: normal; letter-spacing: 1px; margin-top: 20px !important; margin-bottom: 15px !important; background-color: transparent !important;">Custom events control</h3>
<strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">EdgeControl</strong>&nbsp;and&nbsp;<strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">VertexControl</strong>&nbsp;have property called&nbsp;<strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">EventOptions</strong>. Using this property you can configure which most usable events are listened or not. If you don&#39;t use any of them you can disable them to save a bit performance.

<h3 style="font-size: 1.1em; border: 0px; outline: 0px; vertical-align: baseline; color: #253340; line-height: 1.4em; font-family: 'Segoe UI Semibold', Segoe-Semibold, Tahoma, Arial, Helvetica, sans-serif; font-weight: normal; letter-spacing: 1px; margin-top: 20px !important; margin-bottom: 15px !important; background-color: transparent !important;">Custom visual templates</h3>
When using custom visual templates you should always hold in your mind how many vertices you want to draw. More complex the visual templates - more laggy graph will be. If you are oriented on the large vertices quantity (500+ i suppose) it is recommended to choose your templates wisely:

<ol style="margin-top: 0px; margin-bottom: 20px; margin-left: 0px; padding-left: 35px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent; list-style-position: initial; list-style-image: initial;">
	<li style="margin-top: 0.3em; margin-bottom: 0.3em; margin-left: 40px; border: 0px; outline: 0px; font-size: 13px; vertical-align: middle; background-color: transparent;">Always Freeze() any freezable objects such as pens, brushes or paths. This can save a lot of performance.</li>
	<li style="margin-top: 0.3em; margin-bottom: 0.3em; margin-left: 40px; border: 0px; outline: 0px; font-size: 13px; vertical-align: middle; background-color: transparent;">Try to minimize images usage or try to find optimum image size to display.</li>
	<li style="margin-top: 0.3em; margin-bottom: 0.3em; margin-left: 40px; border: 0px; outline: 0px; font-size: 13px; vertical-align: middle; background-color: transparent;">Try to minimize bindings and especialy converters usage. Converters can seriously blow the performance if they are used to create objects such as pens or brushes.</li>
</ol>

<h3 style="font-size: 1.1em; border: 0px; outline: 0px; vertical-align: baseline; color: #253340; line-height: 1.4em; font-family: 'Segoe UI Semibold', Segoe-Semibold, Tahoma, Arial, Helvetica, sans-serif; font-weight: normal; letter-spacing: 1px; margin-top: 20px !important; margin-bottom: 15px !important; background-color: transparent !important;">Other custom features</h3>

<ol style="margin-top: 0px; margin-bottom: 20px; margin-left: 0px; padding-left: 35px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent; list-style-position: initial; list-style-image: initial;">
	<li style="margin-top: 0.3em; margin-bottom: 0.3em; margin-left: 40px; border: 0px; outline: 0px; font-size: 13px; vertical-align: middle; background-color: transparent;"><strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">GraphArea.GenerateGraph(_dataGraph, true, true)</strong>&nbsp;method introduces automatic unique ID assignment for vertex and edge data objects that misses it. If you assign IDs manually you can switch this feature off using method param. This can save graph generation performance depending on graph size.</li>
</ol>
</div>
</div>
