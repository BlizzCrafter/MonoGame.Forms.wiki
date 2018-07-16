# GraphicsDeviceControl Properties
 

The <a href="89D0F342">GraphicsDeviceControl</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="F1FF7F99">AlwaysEnableKeyboardInput</a></td><td>
If enabled the Keyboard input will work even if the current control has no focus (mouse cursor is outside of the control).</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="5EE93A47">AutomaticInvalidation</a></td><td>
"true" if you want the editor view automatically updates itself. Set this to "false" to update the editor view manually by calling "Invalidate()" on a custom control. 

## Remarks
This option is useful when you are using a MonoGame.Forms render control inside a NodeGraphEditor for example and you don't want to block the whole NodeGraph with the invalidations taking place here.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="12077A6">BackColor</a></td><td>
Set the background color of this Control in the designer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="4A363728">DrawInterval</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="2574C84D">ForeColor</a></td><td>
Set the foreground color of this Control in the designer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="81ADF87E">GraphicsDevice</a></td><td>
Get the GraphicsDevice.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7D1C983F">GraphicsProfile</a></td><td>
Set the <a href="http://msdn2.microsoft.com/en-us/library/ff434167" target="_blank">GraphicsProfile</a> in the property grid during Design-Time (HiDef or Reach). You shouldn't change this during runtime!</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="A24F1626">IsMouseInsideControl</a></td><td>
Returns true when the mouse cursor is inside the control.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="9B73E700">Services</a></td><td>
Get the ServiceContainer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="671B92F5">SwapChainRenderTarget</a></td><td>
A swap chain used for rendering to a secondary GameWindow. Note: When working with different <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>, you need to set the current render target back to the <a href="671B92F5">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window.</td></tr></table>&nbsp;
<a href="#graphicsdevicecontrol-properties">Back to Top</a>

## See Also


#### Reference
<a href="89D0F342">GraphicsDeviceControl Class</a><br /><a href="11BD4625">MonoGame.Forms.Controls Namespace</a><br />