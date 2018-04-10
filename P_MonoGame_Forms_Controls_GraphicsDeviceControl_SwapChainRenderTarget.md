# GraphicsDeviceControl.SwapChainRenderTarget Property 
 

A swap chain used for rendering to a secondary GameWindow. Note: When working with different <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>, you need to set the current render target back to the SwapChainRenderTarget as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window. 

## Remarks
This is an extension and not part of stock XNA. It is currently implemented for Windows and DirectX only.

**Namespace:**&nbsp;<a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls</a><br />**Assembly:**&nbsp;MonoGame.Forms (in MonoGame.Forms.dll) Version: 1.6.5.1 (1.6.5.1)

## Syntax

**C#**<br />
``` C#
public SwapChainRenderTarget SwapChainRenderTarget { get; }
```


#### Property Value
Type: SwapChainRenderTarget

## See Also


#### Reference
<a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl Class</a><br /><a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls Namespace</a><br />