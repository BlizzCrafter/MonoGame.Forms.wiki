# GraphicsDeviceControl.AutomaticInvalidation Property 
 

"true" if you want the editor view automatically updates itself. Set this to "false" to update the editor view manually by calling "Invalidate()" on a custom control. 

## Remarks
This option is useful when you are using a MonoGame.Forms render control inside a NodeGraphEditor for example and you don't want to block the whole NodeGraph with the invalidations taking place here.

**Namespace:**&nbsp;<a href="E5402D92">MonoGame.Forms.Controls</a><br />**Assembly:**&nbsp;MonoGame.Forms (in MonoGame.Forms.dll) Version: 1.6.5.1 (1.6.5.1)

## Syntax

**C#**<br />
``` C#
protected bool AutomaticInvalidation { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="658A04A6">GraphicsDeviceControl Class</a><br /><a href="E5402D92">MonoGame.Forms.Controls Namespace</a><br />