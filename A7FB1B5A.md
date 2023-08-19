# EditorService Properties




## Properties
<table>
<tr>
<td><a href="D4A3B36A">BackgroundColor</a></td>
<td>The color used to clear the screen / control with Clear(Color)</td></tr>
<tr>
<td><a href="55AE567A">Camera</a></td>
<td>The Camera2D component.</td></tr>
<tr>
<td><a href="52758E40">Content</a></td>
<td>The ContentManager is for loading custom content from the content root.</td></tr>
<tr>
<td><a href="44260011">Font</a></td>
<td>A built-in font, which is used by the integrated display. You can also use it as debugging font for example.</td></tr>
<tr>
<td><a href="F920791C">FontHeight</a></td>
<td>Height of the display Font - Cached in InitializeService().</td></tr>
<tr>
<td><a href="1CD79D06">FPSCounter</a></td>
<td>The FPSCounter component.</td></tr>
<tr>
<td><a href="5A688FF8">GetAbsoluteMousePosition</a></td>
<td>Get the current mouse position.</td></tr>
<tr>
<td><a href="B6EB42F7">GetCurrentMultiSampleCount</a></td>
<td>Get the current active MultiSampleCount.</td></tr>
<tr>
<td><a href="E0A268EA">GetRelativeMousePosition</a></td>
<td>Get the current mouse position in the control.</td></tr>
<tr>
<td><a href="606F4F38">GetRenderTargetManager</a></td>
<td>Get the internal <a href="50487670">EditorService.RenderTargetManager</a>. 

## Remarks
When working with custom RenderTarget2D's, it's strongly recomended to create these render targets with this RenderTargetManager, because they will updated automatically when the client size or the multi sample count changes.</td></tr>
<tr>
<td><a href="C0F5B6BE">GraphicsDevice</a></td>
<td>The GraphicsDevice.</td></tr>
<tr>
<td><a href="AED3E99E">Pixel</a></td>
<td>A plain white pixel mainly to draw the background of the integrated display, but you can also use it in your custom control.</td></tr>
<tr>
<td><a href="4363466">ResourceContent</a></td>
<td>The ResourceContentManager is for loading custom content from a resource file.</td></tr>
<tr>
<td><a href="F74D2A43">spriteBatch</a></td>
<td>The SpriteBatch.</td></tr>
<tr>
<td><a href="2E9474B2">SwapChainRenderTarget</a></td>
<td>A swap chain used for rendering to a secondary GameWindow. Note: When working with different RenderTarget2D, you need to set the current render target back to the <a href="2E9474B2">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window.</td></tr>
</table>

## See Also


#### Reference
<a href="29FDD2C0">EditorService Class</a>  
<a href="404B86E1">MonoGame.Forms.NET.Services Namespace</a>  
