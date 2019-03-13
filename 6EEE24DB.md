# InvalidationService Properties
 

The <a href="52C576A8">InvalidationService</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="FA363627">BackgroundColor</a></td><td>
The color used to clear the screen / control with <a href="http://msdn2.microsoft.com/en-us/library/ff433733" target="_blank">Clear(Color)</a>
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="444B4F07">Cam</a></td><td>
The Camera2D component.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="A72EF9E7">Content</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb195436" target="_blank">ContentManager</a> is for loading custom content from the content root.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="E700AA88">DisplayBackColor</a></td><td>
Set the back color of the integrated display.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="34B588BF">DisplayForeColor</a></td><td>
Set the font color of the integrated display.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="9D0E2FE6">Font</a></td><td>
A built-in font, which is used by the integrated display. You can also use it as debugging font for example.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="20E50679">FontHeight</a></td><td>
Height of the display Font - Cached in InitializeGFX().
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="972E1763">GetAbsoluteMousePosition</a></td><td>
Get the current mouse position.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="C7426206">GetCurrentMultiSampleCount</a></td><td>
Get the current active MultiSampleCount.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="EF99DE96">GetFrameRate</a></td><td>
Get the current frames per second (FPS).
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="577C2360">GetRelativeMousePosition</a></td><td>
Get the current mouse position in the control.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="235CC8AD">GetRenderTargetManager</a></td><td>
Get the internal <a href="ADAA9059">GFXService.RenderTargetManager</a>. 

## Remarks
When working with custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s, it's strongly recomended to create these render targets with this RenderTargetManager, because they will updated automatically when the client size or the multi sample count changes.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="D73F610D">graphics</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb197329" target="_blank">GraphicsDevice</a>.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="98B012A9">IsMouseInsideControl</a></td><td>
Returns true when the mouse cursor is inside the control.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="6A257455">Pixel</a></td><td>
A plain white pixel mainly to draw the background of the integrated display, but you can also use it in your custom control.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="BDBDE1C5">ResourceContent</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb198710" target="_blank">ResourceContentManager</a> is for loading custom content from a resource file.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="B3779D4C">services</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb197028" target="_blank">GameServiceContainer</a>.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="73D0A946">SetDisplayStyle</a></td><td>
Directly sets the <a href="2F24232F">DisplayStyle</a> of the integrated display.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="3654AF18">ShowCamPosition</a></td><td>
Show or hide the 'cam position' of the corresponding control / window.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="CF29279B">ShowCursorPosition</a></td><td>
Show or hide the 'cursor position' of the corresponding control / window.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="B923E747">ShowFPS</a></td><td>
Show or hide the 'FPS' (frames per second) of the corresponding control / window.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="2C5440CD">spriteBatch</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb199034" target="_blank">SpriteBatch</a>.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="EADDC9B1">SwapChainRenderTarget</a></td><td>
A swap chain used for rendering to a secondary GameWindow. Note: When working with different <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>, you need to set the current render target back to the <a href="EADDC9B1">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr></table>&nbsp;
<a href="#invalidationservice-properties">Back to Top</a>

## See Also


#### Reference
<a href="52C576A8">InvalidationService Class</a><br /><a href="3843E6B1">MonoGame.Forms.Services Namespace</a><br />