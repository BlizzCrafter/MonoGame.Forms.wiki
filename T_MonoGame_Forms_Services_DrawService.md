# DrawService Class
 

This class inherits from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>, which provides basic functionality of MonoGame. The <a href="T_MonoGame_Forms_Controls_DrawWindow">DrawWindow</a> inherits from this class. 

## Remarks
Note: this class provides no game loop. Only the <a href="T_MonoGame_Forms_Services_UpdateService">UpdateService</a> deliveres one.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MonoGame_Forms_Services_GFXService">MonoGame.Forms.Services.GFXService</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MonoGame.Forms.Services.DrawService<br />
**Namespace:**&nbsp;<a href="N_MonoGame_Forms_Services">MonoGame.Forms.Services</a><br />**Assembly:**&nbsp;MonoGame.Forms (in MonoGame.Forms.dll) Version: 1.6.5.1 (1.6.5.1)

## Syntax

**C#**<br />
``` C#
public sealed class DrawService : GFXService, 
	IDisposable
```

The DrawService type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_BackgroundColor">BackgroundColor</a></td><td>
The color used to clear the screen / control with <a href="http://msdn2.microsoft.com/en-us/library/ff433733" target="_blank">Clear(Color)</a>
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_Cam">Cam</a></td><td>
The Camera2D component.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_Content">Content</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb195436" target="_blank">ContentManager</a> is for loading custom content from the content root.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_DisplayBackColor">DisplayBackColor</a></td><td>
Set the back color of the integrated display.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_DisplayForeColor">DisplayForeColor</a></td><td>
Set the font color of the integrated display.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_Font">Font</a></td><td>
A built-in font, which is used by the integrated display. You can also use it as debugging font for example.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_FontHeight">FontHeight</a></td><td>
Height of the display Font - Cached in InitializeGFX().
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_GetAbsoluteMousePosition">GetAbsoluteMousePosition</a></td><td>
Get the current mouse position.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_GetRelativeMousePosition">GetRelativeMousePosition</a></td><td>
Get the current mouse position in the control.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_graphics">graphics</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb197329" target="_blank">GraphicsDevice</a>.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_Pixel">Pixel</a></td><td>
A plain white pixel mainly to draw the background of the integrated display, but you can also use it in your custom control.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_services">services</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb197028" target="_blank">GameServiceContainer</a>.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_SetDisplayStyle">SetDisplayStyle</a></td><td>
Directly sets the <a href="T_MonoGame_Forms_Services_GFXService_DisplayStyle">GFXService.DisplayStyle</a> of the integrated display.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_ShowCamPosition">ShowCamPosition</a></td><td>
Show or hide the 'cam position' of the corresponding control / window.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_ShowCursorPosition">ShowCursorPosition</a></td><td>
Show or hide the 'cursor position' of the corresponding control / window.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_ShowFPS">ShowFPS</a></td><td>
Show or hide the 'FPS' (frames per second) of the corresponding control / window.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_spriteBatch">spriteBatch</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/bb199034" target="_blank">SpriteBatch</a>.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Services_GFXService_SwapChainRenderTarget">SwapChainRenderTarget</a></td><td>
A swap chain used for rendering to a secondary GameWindow. Note: When working with different <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>, you need to set the current render target back to the <a href="P_MonoGame_Forms_Services_GFXService_SwapChainRenderTarget">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window. 

## Remarks
This is an extension and not part of stock XNA. It is currently implemented for Windows and DirectX only.
 (Inherited from <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a>.)</td></tr></table>&nbsp;
<a href="#drawservice-class">Back to Top</a>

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
Throws a <a href="http://msdn2.microsoft.com/en-us/library/6byb74h9" target="_blank">NotImplementedException</a>, because a DrawService class doesn't contain a game loop. This is a basic implementation of the corresponding abstract method from the <a href="T_MonoGame_Forms_Services_GFXService">GFXService</a> class.
 (Overrides <a href="M_MonoGame_Forms_Services_GFXService_Update">GFXService.Update(GameTime)</a>.)</td></tr></table>&nbsp;
<a href="#drawservice-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MonoGame_Forms_Services">MonoGame.Forms.Services Namespace</a><br />