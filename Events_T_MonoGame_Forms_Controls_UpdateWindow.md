# UpdateWindow Events
 

The <a href="T_MonoGame_Forms_Controls_UpdateWindow">UpdateWindow</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseWheelDownwards">OnMouseWheelDownwards</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseWheelUpwards">OnMouseWheelUpwards</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_UpdateSwapChainRenderTarget">UpdateSwapChainRenderTarget</a></td><td>
Transfers the new <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a> to the editor service object after resizing a custom control. 

## Remarks
Make sure to subscribe to this event in your custom control to update your custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s according to the recent changes in the back buffer (BackBufferWidth and BackBufferHeight).
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#updatewindow-events">Back to Top</a>

## See Also


#### Reference
<a href="T_MonoGame_Forms_Controls_UpdateWindow">UpdateWindow Class</a><br /><a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls Namespace</a><br />