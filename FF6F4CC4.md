# EndAntialising Method


Everything between `BeginAntialising()` and `EndAntialising()` will be affected by MSAA.



## Definition
**Namespace:** <a href="404B86E1">MonoGame.Forms.NET.Services</a>  
**Assembly:** MonoGame.Forms.NET (in MonoGame.Forms.NET.dll) Version: 3.1.0

**C#**
``` C#
public RenderTarget2D EndAntialising(
	bool drawToSpriteBatch = true,
	bool clearGraphics = true,
	Color? clearColor = null,
	ClearOptions clearOptions = ClearOptions.Target|ClearOptions.DepthBuffer|ClearOptions.Stencil,
	float depth = 1f,
	int stencil = 0
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  (Optional)</dt><dd><code>true</code> to automatically draw the result to the SpriteBatch.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  (Optional)</dt><dd><code>false</code> if you don't want to to call <a href="C0F5B6BE">GraphicsDevice</a>.Clear() after setting the RenderTarget2D.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">Nullable</a>(Color)  (Optional)</dt><dd>The Color to be used to clear the <a href="C0F5B6BE">GraphicsDevice</a> after setting the RenderTarget2D.</dd><dt>  ClearOptions  (Optional)</dt><dd>Define your custom ClearOptions.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a>  (Optional)</dt><dd>The depth.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>  (Optional)</dt><dd>The stencil</dd></dl>

#### Return Value
RenderTarget2D  
The Antialising RenderTarget2D.

## See Also


#### Reference
<a href="29FDD2C0">EditorService Class</a>  
<a href="404B86E1">MonoGame.Forms.NET.Services Namespace</a>  
