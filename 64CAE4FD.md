# UpdateService Methods
 

The <a href="B757C660">UpdateService</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="DF7E66DC">BeginAntialising</a></td><td>
Everything between `BeginAntialising()` and `EndAntialising()` will be affected by MSAA.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4517A3E3">BeginCamera2D</a></td><td>
Use 'BeginCamera2D' as a replacement of <a href="http://msdn2.microsoft.com/en-us/library/bb199034" target="_blank">SpriteBatch</a>.Begin(<a href="http://msdn2.microsoft.com/en-us/library/bb199041" target="_blank">SpriteSortMode</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff433713" target="_blank">BlendState</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb198797" target="_blank">SamplerState</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff433921" target="_blank">DepthStencilState</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff434386" target="_blank">RasterizerState</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb196527" target="_blank">Effect</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb197911" target="_blank">Matrix</a>?). 

## Remarks
Automatically uses the <a href="http://msdn2.microsoft.com/en-us/library/bb197911" target="_blank">Matrix</a> of the Camera2D component!
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="E2A82597">BeginRenderTarget</a></td><td>
Everything between `BeginRenderTarget()` and `EndRenderTarget()` will be drawn to the <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="43ACF8A8">DisableRenderTargets</a></td><td>
Disable all custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s hold by the <a href="ADAA9059">GFXService.RenderTargetManager</a>, before they becoming reactivated after 500 milliseconds.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="77FD7A45">Dispose</a></td><td>
Disposes the contents of this service.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="77CE6749">Draw</a></td><td>
Override this basic drawing method in your custom class to create your own drawing logic. This basic implementation just clears the background color of the draw control in the predefined color: <a href="FA363627">BackgroundColor</a> and updates the FrameCounter, which shows the current FPS of the window / control.
 (Overrides <a href="3428D55">GFXService.Draw()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="FD1DBF38">DrawDisplay</a></td><td>
Draws the integrated display.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2C8A5149">EndAntialising</a></td><td>
Everything between `BeginAntialising()` and `EndAntialising()` will be affected by MSAA.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="171AED97">EndCamera2D</a></td><td>
Use this to end the <a href="http://msdn2.microsoft.com/en-us/library/bb199034" target="_blank">SpriteBatch</a>, previously opened by <a href="4517A3E3">BeginCamera2D(SpriteSortMode, BlendState, SamplerState, DepthStencilState, RasterizerState, Effect)</a>.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3CE21410">EndRenderTarget</a></td><td>
Everything between `BeginRenderTarget()` and `EndRenderTarget()` will be drawn to the <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4194D730">Initialize</a></td><td>
Override this basic intitializing method in your custom class to create your own initializing logic.
 (Overrides <a href="A7D42334">GFXService.Initialize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="15F0D177">InitializeGFX_DX</a></td><td>
Initializes the GFX system, which contains basic MonoGame functionality.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="8A8BD183">InitializeGFX_GL</a></td><td> (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="F8CB8FA0">MoveCam</a></td><td>
Move the camera by the value defined in the parameter amount.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="61CD2635">ResetCam</a></td><td>
Resets all the values from the camera component to their defaults.
 (Inherited from <a href="3A4C800C">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="BA95B96C">Update</a></td><td>
Override this basic updating method in your custom class to create your own initializing logic.
 (Overrides <a href="5419DC95">GFXService.Update(GameTime)</a>.)</td></tr></table>&nbsp;
<a href="#updateservice-methods">Back to Top</a>

## See Also


#### Reference
<a href="B757C660">UpdateService Class</a><br /><a href="3843E6B1">MonoGame.Forms.Services Namespace</a><br />