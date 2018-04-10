# UpdateWindow Events
 

The <a href="23819F59">UpdateWindow</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="5FB382E3">OnMouseWheelDownwards</a></td><td> (Inherited from <a href="658A04A6">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="AA76A23E">OnMouseWheelUpwards</a></td><td> (Inherited from <a href="658A04A6">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td><a href="788BDC23">UpdateSwapChainRenderTarget</a></td><td>
Transfers the new <a href="F200F7F7">SwapChainRenderTarget</a> to the editor service object after resizing a custom control. 

## Remarks
Make sure to subscribe to this event in your custom control to update your custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s according to the recent changes in the back buffer (BackBufferWidth and BackBufferHeight).
 (Inherited from <a href="658A04A6">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#updatewindow-events">Back to Top</a>

## See Also


#### Reference
<a href="23819F59">UpdateWindow Class</a><br /><a href="E5402D92">MonoGame.Forms.Controls Namespace</a><br />