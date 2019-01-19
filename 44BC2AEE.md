# GameControl.MouseHoverUpdatesOnly Property 
 

Set this to 'true' to only update this control when the mouse cursor is inside (OnMouseHover). 

## Remarks
This technique is useful when you only need to update this control temporarily or always on demand. Settings this property to 'true' will cause that this control will only consume CPU power to update its contents, when the mouse cursor is inside it or when you call 'RunOneFrame();' manually.

**Namespace:**&nbsp;<a href="11BD4625">MonoGame.Forms.Controls</a><br />**Assemblies:**&nbsp;&nbsp;MonoGame.Forms.DX (in MonoGame.Forms.DX.dll) Version: 2.3.0.0 (2.3.0.0)<br />&nbsp;&nbsp;MonoGame.Forms.GL (in MonoGame.Forms.GL.dll) Version: 2.3.0.0 (2.3.0.0)<br />

## Syntax

**C#**<br />
``` C#
public bool MouseHoverUpdatesOnly { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="AF10D68A">GameControl Class</a><br /><a href="11BD4625">MonoGame.Forms.Controls Namespace</a><br />