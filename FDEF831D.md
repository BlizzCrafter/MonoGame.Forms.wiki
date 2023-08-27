# MonoGameControl Class


Inherit from this class in your custom class to create a draw control with a game loop, which is selectable from the ToolBox during design time. It provides a game loop and a place to draw. 

## Remarks
This game loop control is useful as a window, which needs a classical game loop for complex GameTime based mechanics.



## Definition
**Namespace:** <a href="151824ED">MonoGame.Forms.NET.Controls</a>  
**Assembly:** MonoGame.Forms.NET (in MonoGame.Forms.NET.dll) Version: 3.2.0

**C#**
``` C#
public abstract class MonoGameControl : GameControl
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  <a href="https://learn.microsoft.com/dotnet/api/system.marshalbyrefobject" target="_blank" rel="noopener noreferrer">MarshalByRefObject</a>  →  <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.component" target="_blank" rel="noopener noreferrer">Component</a>  →  <a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.control" target="_blank" rel="noopener noreferrer">Control</a>  →  <a href="1B67C1D3">GraphicsDeviceControl</a>  →  <a href="79483536">GameControl</a>  →  MonoGameControl</td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="D724C2CA">MonoGameControl</a></td>
<td>Initializes a new instance of the MonoGameControl class</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="C4197C3">AlwaysEnableKeyboardInput</a></td>
<td>If enabled the Keyboard input will work even if the current control has no focus (mouse cursor is outside of the control).<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="EB66FB8D">BackColor</a></td>
<td>Set the background color of this Control in the designer.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="5B26E293">Components</a></td>
<td>Get the GameComponentCollection.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="4B5309DE">Editor</a></td>
<td>The <a href="73D38A77">MonoGameService</a> of the MonoGameControl draws and updates the actual content of the update control.</td></tr>
<tr>
<td><a href="9A66D246">ForeColor</a></td>
<td>Set the foreground color of this Control in the designer.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="E67F7D51">GraphicsProfile</a></td>
<td>Set the GraphicsProfile in the property grid during Design-Time (HiDef or Reach). You shouldn't change this during runtime!<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="7FC2BA98">IsMouseInsideControl</a></td>
<td>Returns true when the mouse cursor is inside the control.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="AF7892E5">MouseHoverUpdatesOnly</a></td>
<td>Set this to 'true' to only update this control when the mouse cursor is inside (OnMouseHover). 

## Remarks
This technique is useful when you only need to update this control temporarily or always on demand. Setting this property to 'true' will cause that this control will only consume CPU power to update its contents, when the mouse cursor is inside it or when you call 'RunOneFrame();' manually.<br />(Inherited from <a href="79483536">GameControl</a>)</td></tr>
<tr>
<td><a href="58B27287">Services</a></td>
<td>Get the GameServiceContainer.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="F3FBD413">SwapChainRenderTarget</a></td>
<td>A swap chain used for rendering to a secondary GameWindow. Note: When working with different RenderTarget2D, you need to set the current render target back to the <a href="F3FBD413">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="E9477F44">Dispose</a></td>
<td>Disposes the contents of the attached Editor.<br />(Overrides <a href="F79439B9">GraphicsDeviceControl.Dispose(Boolean)</a>)</td></tr>
<tr>
<td><a href="E7B160EF">Draw</a></td>
<td>Override to implement Drawing logic in your custom MonoGame.Forms.Control.</td></tr>
<tr>
<td><a href="EC4DAC35">Initialize</a></td>
<td>Override to implement Initialization logic in your custom MonoGame.Forms.Control.</td></tr>
<tr>
<td><a href="5F1C5E46">IsMouseInsideControlArea</a></td>
<td>Returns true when the mouse cursor is inside the specific area.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="44520EC1">OnClientSizeChanged</a></td>
<td>Updates related Editor services when the <a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.control.clientsize#system-windows-forms-control-clientsize" target="_blank" rel="noopener noreferrer">ClientSize</a> changes.<br />(Overrides <a href="6D715C84">GraphicsDeviceControl.OnClientSizeChanged(EventArgs)</a>)</td></tr>
<tr>
<td><a href="91697E61">OnCreateControl</a></td>
<td><br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="224064AB">OnMouseEnter</a></td>
<td><br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="D64822EF">OnMouseLeave</a></td>
<td><br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="5C9F64B1">OnMouseWheel</a></td>
<td><br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="1D804E6A">OnPaint</a></td>
<td><br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="F15FE2F6">OnPaintBackground</a></td>
<td><br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="1D536384">OnVisibleChanged</a></td>
<td>In case the ClientSize was changed before activating the window, the cam position gets updated according to this changes.<br />(Overrides <a href="https://learn.microsoft.com/dotnet/api/system.windows.forms.control.onvisiblechanged#system-windows-forms-control-onvisiblechanged(system-eventargs)" target="_blank" rel="noopener noreferrer">Control.OnVisibleChanged(EventArgs)</a>)</td></tr>
<tr>
<td><a href="9E174081">PaintUsingSystemDrawing</a></td>
<td><br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="CD9CF1BE">RunFrames</a></td>
<td>Run a specific amount of frames before the game loop falls to sleep again. The bool <a href="AF7892E5">MouseHoverUpdatesOnly</a> must be set to 'true' before. 

## Remarks
This could be helpful if some update mechanics are needing longer to update but doesn't need to run continuously afterwards.<br />(Inherited from <a href="79483536">GameControl</a>)</td></tr>
<tr>
<td><a href="53A0ECF2">RunOneFrame</a></td>
<td>Runs exactly one frame by internally calling 'Invalidate();' one single time. This will run the game loop only once and immediately shows the result.<br />(Inherited from <a href="79483536">GameControl</a>)</td></tr>
<tr>
<td><a href="44D418E6">SetMultiSampleCount</a></td>
<td>Set the "MultiSampleCount" for Multi Sampled AntiAlising (MSAA). The input value will be automatically clamped to the nearest power of two in relation of what the users GraphicsDevice can handle.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="1C6F086E">Update</a></td>
<td>Override to implement Update (Game Loop) logic in your custom MonoGame.Forms.Control.</td></tr>
</table>

## Events
<table>
<tr>
<td><a href="7FBFF338">ComponentState</a></td>
<td>Subscribe to get Update and Draw event info for all GameComponents (IUpdatable, IDrawable).<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="1486FF9B">ControlState</a></td>
<td>Subscribe to get Update and Draw event info for this MonoGameControl.</td></tr>
<tr>
<td><a href="6EA02E24">MultiSampleCountRefreshed</a></td>
<td>Subscribe to this event to react to MultiSampleCount changes in your custom controls.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="91344B64">OnMouseWheelDownwards</a></td>
<td>Scroll the mouse wheel downwards to trigger this event.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
<tr>
<td><a href="6A69A421">OnMouseWheelUpwards</a></td>
<td>Scroll the mouse wheel upwards to trigger this event.<br />(Inherited from <a href="1B67C1D3">GraphicsDeviceControl</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="151824ED">MonoGame.Forms.NET.Controls Namespace</a>  
