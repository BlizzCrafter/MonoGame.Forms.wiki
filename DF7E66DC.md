# GFXService.BeginAntialising Method 
 

Everything between `BeginAntialising()` and `EndAntialising()` will be affected by MSAA.

**Namespace:**&nbsp;<a href="3843E6B1">MonoGame.Forms.Services</a><br />**Assembly:**&nbsp;MonoGame.Forms.DX (in MonoGame.Forms.DX.dll) Version: 2.3.8.0 (2.3.8.0)

## Syntax

**C#**<br />
``` C#
public void BeginAntialising(
	bool clearGraphics = true,
	Nullable<Color> clearColor = null
)
```


#### Parameters
&nbsp;<dl><dt>clearGraphics (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`false` if you don't want to to call <a href="D73F610D">graphics</a>.Clear() after setting the <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>.</dd><dt>clearColor (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ff433751" target="_blank">Color</a>)<br />The <a href="http://msdn2.microsoft.com/en-us/library/ff433751" target="_blank">Color</a> to be used to clear the <a href="D73F610D">graphics</a> after setting the <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>.</dd></dl>

## Examples

```
protected override void Draw()
{
   base.Draw();

   Editor.BeginAntialising();

   Editor.spriteBatch.Begin();

   //Your drawings

   Editor.spriteBatch.End();

   Editor.EndAntialising();
}
```


## See Also


#### Reference
<a href="3A4C800C">GFXService Class</a><br /><a href="3843E6B1">MonoGame.Forms.Services Namespace</a><br />