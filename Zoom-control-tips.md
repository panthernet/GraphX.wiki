<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<h1 style="border: 0px; outline: 0px; vertical-align: baseline; font-weight: normal; line-height: 26px; color: #253340; font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; font-size: 2em !important; margin-bottom: 15px !important; margin-top: 20px !important; background-color: transparent !important;">GraphX ZoomControl</h1>

<p><strong style="color: rgb(0, 0, 255);">Last checked against version: 2.1.8</strong></p>

<p>Property&nbsp;<strong>ZoomControl.UseCtrlForMouseWheel&nbsp;</strong>can be used to toggle mouse wheel zooming using <strong>Ctrl </strong>modifier or without it.<br />
<br />
Property&nbsp;<strong>ZoomControl.MouseWheelZoomingMode</strong>&nbsp;can be used to enable absolute (center-oriented) zooming by mousewheel. Relative zooming is used by default.<br />
<br />
Nice zoom-in animation after new graph generation can be achieved by using this code:</p>

<div style="margin: 0px; padding: 0px; border: 0px; outline: 0px; font-size: 13px; vertical-align: baseline; background-color: white; font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; line-height: 19.015625px; color: black;">
<pre style="margin: 0px; padding: 0.5em; border: 1px solid #d3d3d3 !important; outline: 0px; font-size: 1em !important; vertical-align: baseline; background-color: #ececec !important; height: auto; white-space: pre-wrap; overflow: hidden; font-family: Consolas, 'Courier New', Courier, monospace !important; background-position: initial initial; background-repeat: initial initial;">
tg_zoomctrl.Zoom = 0.01; <span style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent; color: green;">//disable zoom control auto fill animation by setting this value</span>
tg_Area.GenerateGraph(graph);
tg_zoomctrl.ZoomToFill();<span style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent; color: green;">//manually update zoom control to fill the area</span>
</pre>
</div>

<p>Note: You should call <strong>ZoomToFill()</strong> method in <strong>RelayoutFinished </strong>event if you use async computation and <strong>AnimationCompleted</strong> event if you use custom vertex animation.</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>&nbsp;</p>
