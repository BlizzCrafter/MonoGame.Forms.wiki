# DrawWindow Properties
 

The <a href="22dd89f4-5c58-230d-049f-923af79f1411">DrawWindow</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="1efcb78e-8f77-d2b4-fe5a-5fb1effe01e6">AlwaysEnableKeyboardInput</a></td><td>
If enabled the Keyboard input will work even if the current control has no focus (mouse cursor is outside of the control).
 (Inherited from <a href="770e635d-4558-8f1d-4b1f-0020f03cd5ee">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="7a0e9167-d172-0ecf-b6b5-2da617a1c90d">AutomaticInvalidation</a></td><td>
"true" if you want the editor view automatically updates itself. Set this to "false" to update the editor view manually by calling "Invalidate()" on a custom control. 

## Remarks
This option is useful when you are using a MonoGame.Forms render control inside a NodeGraphEditor for example and you don't want to block the whole NodeGraph with the invalidations taking place here.
 (Inherited from <a href="770e635d-4558-8f1d-4b1f-0020f03cd5ee">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="c140e19c-3ca7-f84b-3e00-16479c90dca0">Editor</a></td><td>
The <a href="5d951285-f30c-49cd-61f0-403145659820">DrawService</a> of the <a href="22dd89f4-5c58-230d-049f-923af79f1411">DrawWindow</a> draws the actual content of the draw control.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="626be498-0e97-5a36-0417-889298b3797b">GraphicsDevice</a></td><td>
Get the GraphicsDevice.
 (Inherited from <a href="770e635d-4558-8f1d-4b1f-0020f03cd5ee">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="a4e5264b-8a93-f334-2f2a-61f232ea33dd">GraphicsProfile</a></td><td>
Set the <a href="http://msdn2.microsoft.com/en-us/library/ff434167" target="_blank">GraphicsProfile</a> in the property grid during Design-Time (HiDef or Reach). You shouldn't change this during Run-Time!
 (Inherited from <a href="770e635d-4558-8f1d-4b1f-0020f03cd5ee">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="9a155b0c-bbee-66c3-8aa7-f8729e0439d7">IsMouseInsideControl</a></td><td>
Returns true when the mouse cursor is inside the control.
 (Inherited from <a href="770e635d-4558-8f1d-4b1f-0020f03cd5ee">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="82c81906-5328-762d-bcc1-bc53f9ad8953">Services</a></td><td>
Get the ServiceContainer.
 (Inherited from <a href="770e635d-4558-8f1d-4b1f-0020f03cd5ee">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="3af18f31-0355-18ac-19bc-bd54f5296cb4">SwapChainRenderTarget</a></td><td>
A swap chain used for rendering to a secondary GameWindow. Note: When working with different <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>, you need to set the current render target back to the <a href="3af18f31-0355-18ac-19bc-bd54f5296cb4">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window. 

## Remarks
This is an extension and not part of stock XNA. It is currently implemented for Windows and DirectX only.
 (Inherited from <a href="770e635d-4558-8f1d-4b1f-0020f03cd5ee">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#drawwindow-properties">Back to Top</a>

## See Also


#### Reference
<a href="22dd89f4-5c58-230d-049f-923af79f1411">DrawWindow Class</a><br /><a href="8f23f06b-3612-edfa-0d1a-0a586d1c5911">MonoGame.Forms.Controls Namespace</a><br />