# UpdateWindow Properties
 

The <a href="T_MonoGame_Forms_Controls_UpdateWindow">UpdateWindow</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_AlwaysEnableKeyboardInput">AlwaysEnableKeyboardInput</a></td><td>
If enabled the Keyboard input will work even if the current control has no focus (mouse cursor is outside of the control).
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_AutomaticInvalidation">AutomaticInvalidation</a></td><td>
"true" if you want the editor view automatically updates itself. Set this to "false" to update the editor view manually by calling "Invalidate()" on a custom control. 

## Remarks
This option is useful when you are using a MonoGame.Forms render control inside a NodeGraphEditor for example and you don't want to block the whole NodeGraph with the invalidations taking place here.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_UpdateWindow_Editor">Editor</a></td><td>
The <a href="T_MonoGame_Forms_Services_UpdateService">UpdateService</a> of the <a href="T_MonoGame_Forms_Controls_UpdateWindow">UpdateWindow</a> draws and updates the actual content of the update control.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_GraphicsDevice">GraphicsDevice</a></td><td>
Get the GraphicsDevice.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_GraphicsProfile">GraphicsProfile</a></td><td>
Set the <a href="http://msdn2.microsoft.com/en-us/library/ff434167" target="_blank">GraphicsProfile</a> in the property grid during Design-Time (HiDef or Reach). You shouldn't change this during Run-Time!
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_IsMouseInsideControl">IsMouseInsideControl</a></td><td>
Returns true when the mouse cursor is inside the control.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_Services">Services</a></td><td>
Get the ServiceContainer.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a></td><td>
A swap chain used for rendering to a secondary GameWindow. Note: When working with different <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>, you need to set the current render target back to the <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window. 

## Remarks
This is an extension and not part of stock XNA. It is currently implemented for Windows and DirectX only.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#updatewindow-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_MonoGame_Forms_Controls_UpdateWindow">UpdateWindow Class</a><br /><a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls Namespace</a><br />