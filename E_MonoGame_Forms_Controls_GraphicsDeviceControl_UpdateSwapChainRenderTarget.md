# GraphicsDeviceControl.UpdateSwapChainRenderTarget Event
 

Transfers the new <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a> to the editor service object after resizing a custom control. 

## Remarks
Make sure to subscribe to this event in your custom control to update your custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s according to the recent changes in the back buffer (BackBufferWidth and BackBufferHeight).

**Namespace:**&nbsp;<a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls</a><br />**Assembly:**&nbsp;MonoGame.Forms (in MonoGame.Forms.dll) Version: 1.6.5.1 (1.6.5.1)

## Syntax

**C#**<br />
``` C#
protected event Action<SwapChainRenderTarget> UpdateSwapChainRenderTarget
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(SwapChainRenderTarget)

## See Also


#### Reference
<a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl Class</a><br /><a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls Namespace</a><br />