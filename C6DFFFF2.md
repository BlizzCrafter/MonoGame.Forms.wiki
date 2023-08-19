# MonoGameControl Methods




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

## See Also


#### Reference
<a href="FDEF831D">MonoGameControl Class</a>  
<a href="151824ED">MonoGame.Forms.NET.Controls Namespace</a>  
