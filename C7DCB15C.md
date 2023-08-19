# InvalidationService Class


This class inherits from <a href="29FDD2C0">EditorService</a>, which provides basic functionality of the MonoGame.Framework. The [!:MonoGame.Forms.Controls.InvalidationControl] inherits from this class. 

## Remarks
Note: this class provides no game loop. Only the <a href="73D38A77">MonoGameService</a> deliveres one.



## Definition
**Namespace:** <a href="404B86E1">MonoGame.Forms.NET.Services</a>  
**Assembly:** MonoGame.Forms.NET (in MonoGame.Forms.NET.dll) Version: 3.1.0

**C#**
``` C#
public sealed class InvalidationService : EditorService
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  <a href="29FDD2C0">EditorService</a>  →  InvalidationService</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="D4A3B36A">BackgroundColor</a></td>
<td>The color used to clear the screen / control with Clear(Color)<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="55AE567A">Camera</a></td>
<td>The Camera2D component.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="52758E40">Content</a></td>
<td>The ContentManager is for loading custom content from the content root.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="44260011">Font</a></td>
<td>A built-in font, which is used by the integrated display. You can also use it as debugging font for example.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="F920791C">FontHeight</a></td>
<td>Height of the display Font - Cached in InitializeService().<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="1CD79D06">FPSCounter</a></td>
<td>The FPSCounter component.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="5A688FF8">GetAbsoluteMousePosition</a></td>
<td>Get the current mouse position.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="B6EB42F7">GetCurrentMultiSampleCount</a></td>
<td>Get the current active MultiSampleCount.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="E0A268EA">GetRelativeMousePosition</a></td>
<td>Get the current mouse position in the control.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="606F4F38">GetRenderTargetManager</a></td>
<td>Get the internal <a href="50487670">EditorService.RenderTargetManager</a>. 

## Remarks
When working with custom RenderTarget2D's, it's strongly recomended to create these render targets with this RenderTargetManager, because they will updated automatically when the client size or the multi sample count changes.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="C0F5B6BE">GraphicsDevice</a></td>
<td>The GraphicsDevice.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="AED3E99E">Pixel</a></td>
<td>A plain white pixel mainly to draw the background of the integrated display, but you can also use it in your custom control.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="4363466">ResourceContent</a></td>
<td>The ResourceContentManager is for loading custom content from a resource file.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="F74D2A43">spriteBatch</a></td>
<td>The SpriteBatch.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="2E9474B2">SwapChainRenderTarget</a></td>
<td>A swap chain used for rendering to a secondary GameWindow. Note: When working with different RenderTarget2D, you need to set the current render target back to the <a href="2E9474B2">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="45766BB3">AddDefaultComponents</a></td>
<td>Add all default (integrated) GameComponent's to the GameComponentCollection. These are basically a <a href="49E0CD48">ICamera2D</a> and a <a href="1CD79D06">FPSCounter</a> components. 

## Remarks
If you want to add your own ones, call <code>Components.Add();</code> from your custom MonoGame.Forms.Control.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="4D8F45FE">BeginAntialising</a></td>
<td>Everything between <code>BeginAntialising()</code> and <code>EndAntialising()</code> will be affected by MSAA.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="A414AB4E">BeginCamera2D</a></td>
<td>Use 'BeginCamera2D' as a replacement of SpriteBatch.Begin(SpriteSortMode, BlendState, SamplerState, DepthStencilState, RasterizerState, Effect, Matrix?). 

## Remarks
Automatically uses the Matrix of the Camera2D component!<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="708C59E8">BeginRenderTarget</a></td>
<td>Everything between <code>BeginRenderTarget()</code> and <code>EndRenderTarget()</code> will be drawn to the RenderTarget2D.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="5CC8E8AA">CamMove</a></td>
<td>Move the camera by the value defined in the parameter amount.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="3140A98F">CamRotate</a></td>
<td>Rotate the camera component.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="CA848D82">CamZoom</a></td>
<td>Zoom the camera component.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="4D6E3C70">DisableRenderTargets</a></td>
<td>Disable all custom RenderTarget2D's hold by the <a href="50487670">EditorService.RenderTargetManager</a>, before they becoming reactivated after 500 milliseconds.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="1F315A1D">Dispose</a></td>
<td>Disposes the contents of this service.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="FF6F4CC4">EndAntialising</a></td>
<td>Everything between <code>BeginAntialising()</code> and <code>EndAntialising()</code> will be affected by MSAA.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="141AA046">EndCamera2D</a></td>
<td>Use this to end the SpriteBatch, previously opened by <a href="A414AB4E">BeginCamera2D(SpriteSortMode, BlendState, SamplerState, DepthStencilState, RasterizerState, Effect)</a>.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="4320CBFF">EndRenderTarget</a></td>
<td>Everything between <code>BeginRenderTarget()</code> and <code>EndRenderTarget()</code> will be drawn to the RenderTarget2D.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="4351847">GetCamRotation</a></td>
<td>Get the current camera rotation.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="6EA0BEA5">GetCamZoom</a></td>
<td>Get the current camera zoom.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="FDCDBE06">RemoveAllComponents</a></td>
<td>Remove all GameComponent from the GameComponentCollection. This also counts for your own ones! 

## Remarks
If you only want to remove your own ones, call <code>Components.Remove();</code> from your custom MonoGame.Forms.Control.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="56AB58D9">RemoveDefaultComponents</a></td>
<td>Remove all default (integrated) GameComponent's from the GameComponentCollection. These are basically a <a href="49E0CD48">ICamera2D</a> and a <a href="1CD79D06">FPSCounter</a> components. 

## Remarks
If you want to add your own ones, call <code>Components.Add();</code> from your custom MonoGame.Forms.Control.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="D61D2F2C">ResetCam</a></td>
<td>Resets all or specific values from the camera component to their defaults.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
<tr>
<td><a href="60C90AC7">ResourceContentManagerInitialize</a></td>
<td>Initializes a custom ResourceContentManager.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
</table>

## Events
<table>
<tr>
<td><a href="A919BE1E">RenderTargetsRefreshed</a></td>
<td>Subscribe to this event in your custom control to get notified when RenderTarget2D's, hold by the <a href="50487670">EditorService.RenderTargetManager</a>, got refreshed.<br />(Inherited from <a href="29FDD2C0">EditorService</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="404B86E1">MonoGame.Forms.NET.Services Namespace</a>  
