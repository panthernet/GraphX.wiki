<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<p><strong style="font-family: cabinregular, Verdana, Helvetica, Arial, sans-serif; color: rgb(0, 0, 255);">Last checked against version: 2.1.8</strong></p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Graph data and visuals save/load</span></span></h2>

<p>There are&nbsp;no default serialization engine in GraphX, instead there is <strong>LogicCore::FileServiceProvider</strong> property present that allows to assign custom file services provider based on&nbsp;<strong>IFileServiceProvider </strong>interface.</p>

<p>Example save&nbsp;and load procedures in ShowcaseApp.WPF project are impemented using YAXLib (<a href="https://yaxlib.codeplex.com/">https://yaxlib.codeplex.com/</a>) with all of its features and limitations.<br style="color: #253340; font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 19.015625px;" />
<br />
To be able to save and load your Graph using&nbsp;<strong>GraphArea::SerializeToFile()</strong>&nbsp;and&nbsp;<strong>GraphArea::DeserializeFromFile()</strong>&nbsp;methods (which uses&nbsp;<strong>IFileServiceProvider </strong>methods internally), your code must meet specific conditions:</p>

<ul>
	<li><em style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">Vertex and Edge data classes must have filled unique positive ID property</em><span style="background-color: transparent; line-height: 19.015625px;">. Basicaly it can be any unique number assigned by some counter. Automatic ID resolving is enabled by default, making absent IDs to be filled with unique values automatically (this can be controlled by&nbsp;</span><strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">Area.GenerateGraph()</strong><span style="background-color: transparent; line-height: 19.015625px;">&nbsp;method parameter).</span></li>
	<li><em style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;"><strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">Edge</strong>&nbsp;and&nbsp;<strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">Vertex</strong>&nbsp;data classes along with any other used class must implement default parameterless constructor</em><span style="background-color: transparent; line-height: 19.015625px;">. As the reflection is actively being&nbsp;used in serialization process this is a must.</span></li>
	<li><em style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">Your data graph class must implement interface&nbsp;<strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">IMutableVertexAndEdgeSet&lt;TVertex, TEdge&gt;.&nbsp;</strong></em><strong style="margin: 0px; padding: 0px; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">BidirectionalGraph</strong><span style="background-color: transparent; line-height: 19.015625px;">&nbsp;already implements this by default.</span></li>
</ul>

<p><br />
<u>Limitations</u>:</p>

<ul>
	<li><span style="background-color: transparent; line-height: 19.015625px;">There are some possible problems serializing complex type such as <strong>BitmapImage</strong>. In that cases custom serializers must be coded for each individual type. Look in <strong>YAXLib </strong>docs for more info.</span></li>
	<li><span style="background-color: transparent; line-height: 19.015625px;">Only properties can be serialized and no fields.</span></li>
	<li><span style="background-color: transparent; line-height: 19.015625px;">All serialized classes must implement parameterless constructors. Workaround in case of generic classes usage can be custom converter or </span></li>
</ul>

<p>&nbsp;</p>

<h3><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Special usage FAQ</span></span></h3>

<p>For complete usage info look in:</p>

<ul>
	<li><a href="https://yaxlib.codeplex.com/" style="color: #2e8bcc; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">https://yaxlib.codeplex.com/</a></li>
	<li><a href="http://www.codeproject.com/Articles/34045/Yet-Another-XML-Serialization-Library-for-the-NET" style="color: #2e8bcc; border: 0px; outline: 0px; vertical-align: baseline; background-color: transparent;">http://www.codeproject.com/Articles/34045/Yet-Another-XML-Serialization-Library-for-the-NET</a></li>
	<li><a href="https://github.com/panthernet/GraphX/tree/PCL/Examples/ShowcaseApp.WPF" title=""><span style="background-color: transparent; line-height: 19.015625px;">ShowcaseApp.WPF project</span></a></li>
</ul>

<h3><br style="color: #253340; font-family: 'Segoe UI', Tahoma, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 19.015625px;" />
<span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Useful attributes</span></span></h3>

<p>It is vital to manually exclude some properties from serialization (for ex. get-only props). This can be done by specifying&nbsp;<strong>YAXDontSerialize</strong>&nbsp;attribute for property.</p>

<h3><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Custom serializers example</span></span></h3>

<p>Custom serializers can be specified for any property. This approach made possible end-user customization of default serialization process which is vital in many special cases.<br />
<br />
Currently, an example provides optional custom serializers for:</p>

<ul>
	<li>Point (surpasses some weird default deserialization issues)</li>
	<li>Point[]</li>
</ul>

<p>Point serializer example which stores point values in a string:</p>

<pre class="brush:c#">
public class YAXPointSerializer: ICustomSerializer&lt;Point&gt;
    {

        private Point Deserialize(string str)
        {
            var res = str.Split(new char[] { &#39;|&#39; });
            if (res.Length == 2) return new Point(Convert.ToDouble(res[0]), Convert.ToDouble(res[1]));
            else return new Point();
        }

        public Point DeserializeFromAttribute(System.Xml.Linq.XAttribute attrib)
        {
            return Deserialize(attrib.Value);
        }

        public Point DeserializeFromElement(System.Xml.Linq.XElement element)
        {
            return Deserialize(element.Value);
        }

        public Point DeserializeFromValue(string value)
        {
            return Deserialize(value);
        }

        public void SerializeToAttribute(Point objectToSerialize, System.Xml.Linq.XAttribute attrToFill)
        {
            attrToFill.Value = String.Format(&quot;{0}|{1}&quot;, objectToSerialize.X, objectToSerialize.Y);
        }

        public void SerializeToElement(Point objectToSerialize, System.Xml.Linq.XElement elemToFill)
        {
            elemToFill.Value = String.Format(&quot;{0}|{1}&quot;, objectToSerialize.X, objectToSerialize.Y);
        }

        public string SerializeToValue(Point objectToSerialize)
        {
            return String.Format(&quot;{0}|{1}&quot;, objectToSerialize.X, objectToSerialize.Y);
        }
    }
</pre>
