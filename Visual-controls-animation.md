<p style="text-align: center;"><strong>&lt;</strong>&nbsp;<a href="index.php?option=com_content&amp;view=article&amp;id=33&amp;catid=14">Back to contents</a><strong>&nbsp;&gt;</strong></p>

<h2>Vertex and edge controls animation</h2>

<p><strong style="color: rgb(0, 0, 255); font-family: cabinregular, Verdana, Helvetica, Arial, sans-serif;">Last checked against version: 2.1.8</strong></p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Move animation</span></span></h2>

<p>Visual control move animation is played when visual graph is being rebuild and XY coordinates already has been set before (like&nbsp;<strong>GraphArea.RelayoutGraph()&nbsp;</strong>operation). To enable vertex control animation you need to specify <strong>GraphArea.MoveAnimation</strong> property using built-in animations or any external animation created by using&nbsp;<strong>MoveAnimationBase&nbsp;</strong>base class. You can get built-in animations with the help of&nbsp;<strong>AnimationFactory&nbsp;</strong>static class and then assign it to&nbsp;MoveAnimation&nbsp;property.<br />
<br />
For example:</p>

<pre class="brush:c#">
gg_Area.MoveAnimation = 
    AnimationFactory.CreateMoveAnimation(MoveAnimation.Move, TimeSpan.FromSeconds(1));
</pre>

<p>Move animation uses batch-execute logic to process all visuals at once that saves some performance.<br />
&nbsp;</p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Delete control animation</span></span></h2>

<p>Visual control delete animation is played when visual is being removed from <strong>GraphArea </strong>visual tree (currently by calling&nbsp;<strong>GraphArea.RemoveVertex()&nbsp;</strong>or&nbsp;<strong>GraphArea.RemoveEdge()</strong>). To enable this type of animation you need to specify&nbsp;<strong>GraphArea.DeleteAnimation</strong>&nbsp;property using pre-built animations from&nbsp;<strong>AnimationFactory&nbsp;</strong>or any external animation derived from&nbsp;<strong>IOneWayControlAnimation</strong>.<br />
<br />
For example:</p>

<pre class="brush:c#">
gg_Area.DeleteAnimation = 
    AnimationFactory.CreateDeleteAnimation(DeleteAnimation.Fade, .3);</pre>

<p>&nbsp;</p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">MouseOver control animation</span></span></h2>

<p>Visual control <strong>MouseOver </strong>animation is played when&nbsp;<strong>MouseEnter&nbsp;</strong>or&nbsp;<strong>MouseLeave&nbsp;</strong>visual events are fired. To enable this type of animation you need to specify&nbsp;<strong>GraphArea.MouseOverAnimation</strong>&nbsp;property using pre-built animations from&nbsp;<strong>AnimationFactory&nbsp;</strong>or any external animation derived from&nbsp;<strong>IBidirectionalControlAnimation</strong>.<br />
<br />
Please note that you can use&nbsp;<strong>GraphArea.SideExpansionSize</strong>&nbsp;property to set free space for each&nbsp;<strong>GraphArea&nbsp;</strong>edge. This helps scale animation to not being cut by area borders.<br />
<br />
For example:</p>

<pre class="brush:c#">
gg_Area.MouseOverAnimation = 
    AnimationFactory.CreateMouseOverAnimation(MouseOverAnimation.Scale, .3);
</pre>

<h2>&nbsp;</h2>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Using custom animations</span></span></h2>

<p>Take a look on the&nbsp;<strong>GraphArea.X/Y/FinalX/FinalY</strong>&nbsp;properties when using custom animation algorithms. In that case&nbsp;<strong>X</strong>&nbsp;and&nbsp;<strong>Y&nbsp;</strong>attached properties represents current visual object position and can be used in animation procedures.&nbsp;<strong>FinalX&nbsp;</strong>and&nbsp;<strong>FinalY&nbsp;</strong>attached props represents final coordinates, in that case the resullting position when animation ends (true object position). By default when you use&nbsp;<strong>SetX</strong>&nbsp;or&nbsp;<strong>SetY</strong>&nbsp;methods&nbsp;<strong>FinalX&nbsp;</strong>and&nbsp;<strong>FinalY</strong>&nbsp;coordinates are set along with the&nbsp;<strong>X</strong>&nbsp;and&nbsp;<strong>Y</strong>. To set only&nbsp;<strong>X&nbsp;</strong>and&nbsp;<strong>Y</strong>&nbsp;props use optional param&nbsp;<strong>alsoSetFinal</strong>:</p>

<div>
<pre class="brush:c#">
public static void SetX(DependencyObject obj, double value, bool alsoSetFinal = true); 
GraphArea.SetX(vertexControl, 0.0, false); 
GraphArea.SetY(vertexControl, 0.0, false);
</pre>
</div>

<p><br />
All edge routing procedures except realtime path update uses <u>Final </u>coordinates. Realtime path update is performed using&nbsp;<strong>PrepareEdgePath&nbsp;</strong>method where usage of current (<strong>X</strong> and <strong>Y</strong>) attached props are specified through additional param.</p>

<p>&nbsp;</p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Custom delete animation</span></span></h2>

<p>When making custom delete animation please notice that you&nbsp;ALWAYS&nbsp;need to implement correct&nbsp;<strong>Completed&nbsp;</strong>event fire. All delete procedures will start only when animation is finished and&nbsp;<strong>Completed&nbsp;</strong>event is fired. If you want to skip vertex or edge delete animation don&#39;t forget to write&nbsp;<strong>Completed&nbsp;</strong>event trigger into the empty method.<br />
<br />
Edge and vertex animations are handled separatly using different methods. That makes any of them optional in the means of animation and allows different animations for different kind of visuals to be played.</p>

<pre class="brush:c#">
public class ExampleDeleteAnimation : IOneWayControlAnimation
    {
        public double Duration { get; set; }

        public ExampleDeleteAnimation (double duration = .3)
        {
            Duration = duration;
        }

        public void AnimateVertex(VertexControl target)
        {
            //Create and run vertex animation here. Can be optional.
            var story = new Storyboard();
            var animation = new DoubleAnimation(1, 0, new Duration(TimeSpan.FromSeconds(Duration)), FillBehavior.Stop);
            animation.Completed += (sender, e) =&gt; { OnCompleted(target); };
            story.Children.Add(animation);
            Storyboard.SetTarget(animation, target as FrameworkElement);
            Storyboard.SetTargetProperty(animation, new PropertyPath(UIElement.OpacityProperty));
            story.Begin(target as FrameworkElement);
        }

        public void AnimateEdge(EdgeControl target)
        {
            //Create and run edge animation here. Can be optional.
            OnCompleted(target);
        }

        public event RemoveControlEventHandler Completed;
        public void OnCompleted(IGraphControl target)
        {
            if (Completed != null)
                Completed(this, new ControlEventArgs(target));
        }
    }</pre>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h2><span style="color:#FFFFFF;"><span style="background-color:#3366ff;">Custom move animation</span></span></h2>

<p>To correctly implement custom move animation you need to override&nbsp;<strong>RunVertexAnimation()&nbsp;</strong>and&nbsp;<strong>RunEdgeAnimation()&nbsp;</strong>methods from the base class. This methods are used to create and run animations for vertex and edge visuals correspondently.&nbsp;<br />
<br />
When coding overridden methods note that you are already have&nbsp;<strong>VertexStorage&nbsp;</strong>and&nbsp;<strong>EdgeStorage&nbsp;</strong>lists automatically filled by <strong>GraphArea</strong> that contains all available visuals.&nbsp;<br />
<br />
If your logic needs some cleaning to avoid memory leaks please override&nbsp;<strong>Cleanup()&nbsp;</strong>method from the base class. This method will be called after all animations are complete.<br />
<br />
Also note that you need to handle&nbsp;<strong>Completed&nbsp;</strong>event manually if you want it to be accessible by&nbsp;<strong>GraphArea&nbsp;</strong>event.&nbsp;<br />
<br />
Example animation case:</p>

<pre class="brush:c#">
public class ExampleMoveAnimation: MoveAnimationBase
    {
        public ExampleMoveAnimation()
        {
            //set animation duration
            Duration = TimeSpan.FromSeconds(1);
        }

        public override void Cleanup()
        {
            //cleanup something
        }

        public override void RunVertexAnimation()
        {
            //do some vertex animation. Can be optional.

            //you need to call this manually at the animation end (vertex and edge! track it manually!)
            //if you want corresponding event fired on complete
            OnCompleted();
        }

        public override void RunEdgeAnimation()
        {
            //do some edge animation. Can be optional.
        }
    }
</pre>
