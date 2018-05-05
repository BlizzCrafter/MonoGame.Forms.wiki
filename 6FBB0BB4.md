# DrawWindow Events
 

The <a href="3D4B182C">DrawWindow</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="57F2BB88">OnMouseWheelDownwards</a></td><td> (Inherited from <a href="89D0F342">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="2F69DB8D">OnMouseWheelUpwards</a></td><td> (Inherited from <a href="89D0F342">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="F769414D">UpdateMultiSampleCount</a></td><td>
Subscribe to this event in your custom control to update your custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s with MultiSampling.
 (Inherited from <a href="89D0F342">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td><a href="A9EA3789">UpdateSwapChainRenderTarget</a></td><td>
Transfers the new <a href="671B92F5">SwapChainRenderTarget</a> to the editor service object after resizing a custom control. 

## Remarks
Make sure to subscribe to this event in your custom control to update your custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s according to the recent changes in the back buffer (BackBufferWidth and BackBufferHeight).
 (Inherited from <a href="89D0F342">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#drawwindow-events">Back to Top</a>

## See Also


#### Reference
<a href="3D4B182C">DrawWindow Class</a><br /><a href="11BD4625">MonoGame.Forms.Controls Namespace</a><br />