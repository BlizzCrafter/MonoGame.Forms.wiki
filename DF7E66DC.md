# GFXService.BeginAntialising Method 
 

Everything between `BeginAntialising()` and `EndAntialising()` will be affected by MSAA.

**Namespace:**&nbsp;<a href="3843E6B1">MonoGame.Forms.Services</a><br />**Assembly:**&nbsp;MonoGame.Forms (in MonoGame.Forms.dll) Version: 1.6.6.0 (1.6.6.0)

## Syntax

**C#**<br />
``` C#
public void BeginAntialising()
```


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