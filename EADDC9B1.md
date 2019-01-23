# GFXService.SwapChainRenderTarget Property 
 

A swap chain used for rendering to a secondary GameWindow. Note: When working with different <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>, you need to set the current render target back to the SwapChainRenderTarget as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window.

**Namespace:**&nbsp;<a href="3843E6B1">MonoGame.Forms.Services</a><br />**Assemblies:**&nbsp;&nbsp;MonoGame.Forms.DX (in MonoGame.Forms.DX.dll) Version: 2.3.0.1 (2.3.0.1)<br />&nbsp;&nbsp;MonoGame.Forms.GL (in MonoGame.Forms.GL.dll) Version: 2.3.0.1 (2.3.0.1)<br />

## Syntax

**C#**<br />
``` C#
public SwapChainRenderTarget SwapChainRenderTarget { get; set; }
```


#### Property Value
Type: SwapChainRenderTarget

## See Also


#### Reference
<a href="3A4C800C">GFXService Class</a><br /><a href="3843E6B1">MonoGame.Forms.Services Namespace</a><br />