# DrawService Methods
 

The <a href="T_MonoGame_Forms_Services_DrawService">DrawService</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_GFXService_BeginCamera2D">BeginCamera2D</a></td><td>
Use 'BeginCamera2D' as a replacement of <a href="http://msdn2.microsoft.com/en-us/library/bb199034" target="_blank">SpriteBatch</a>.Begin(<a href="http://msdn2.microsoft.com/en-us/library/bb199041" target="_blank">SpriteSortMode</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff433713" target="_blank">BlendState</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb198797" target="_blank">SamplerState</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff433921" target="_blank">DepthStencilState</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff434386" target="_blank">RasterizerState</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb196527" target="_blank">Effect</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb197911" target="_blank">Matrix</a>?). 

## Remarks
Automatically uses the <a href="http://msdn2.microsoft.com/en-us/library/bb197911" target="_blank">Matrix</a> of the Camera2D component!
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_DrawService_Dispose">Dispose</a></td><td>
Disposes the contents of this draw service.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_DrawService_Draw">Draw</a></td><td>
Override this basic drawing method in your custom class to create your own drawing logic. This basic implementation just clears the background color of the draw control in the predefined color: <a href="P_MonoGame_Forms_Services_GFXService_BackgroundColor">BackgroundColor</a>
 (Overrides <a href="M_MonoGame_Forms_Services_GFXService_Draw">GFXService.Draw()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_GFXService_DrawDisplay">DrawDisplay</a></td><td>
Draws the integrated display.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_GFXService_EndCamera2D">EndCamera2D</a></td><td>
Use this to end the <a href="http://msdn2.microsoft.com/en-us/library/bb199034" target="_blank">SpriteBatch</a>, previously opened by <a href="M_MonoGame_Forms_Services_GFXService_BeginCamera2D">BeginCamera2D(SpriteSortMode, BlendState, SamplerState, DepthStencilState, RasterizerState, Effect)</a>.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_DrawService_Initialize">Initialize</a></td><td>
Override this basic intitializing method in your custom class to create your own initializing logic.
 (Overrides <a href="M_MonoGame_Forms_Services_GFXService_Initialize">GFXService.Initialize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_GFXService_InitializeGFX">InitializeGFX</a></td><td>
Initializes the GFX system, which contains basic MonoGame functionality.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_GFXService_MoveCam">MoveCam</a></td><td>
Move the camera by the value defined in the parameter amount.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_GFXService_ResetCam">ResetCam</a></td><td>
Resets all the values from the camera component to their defaults.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MonoGame_Forms_Services_DrawService_Update">Update</a></td><td>
Throws a <a href="http://msdn2.microsoft.com/en-us/library/6byb74h9" target="_blank">NotImplementedException</a>, because a <a href="T_MonoGame_Forms_Services_DrawService">DrawService</a> class doesn't contain a game loop. This is a basic implementation of the corresponding abstract method from the <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a> class.
 (Overrides <a href="M_MonoGame_Forms_Services_GFXService_Update">GFXService.Update(GameTime)</a>.)</td></tr></table>&nbsp;
<a href="#drawservice-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_MonoGame_Forms_Services_DrawService">DrawService Class</a><br /><a href="N_MonoGame_Forms_Services">MonoGame.Forms.Services Namespace</a><br />