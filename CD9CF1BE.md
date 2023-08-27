# RunFrames Method


Run a specific amount of frames before the game loop falls to sleep again. The bool <a href="AF7892E5">MouseHoverUpdatesOnly</a> must be set to 'true' before. 

## Remarks
This could be helpful if some update mechanics are needing longer to update but doesn't need to run continuously afterwards.



## Definition
**Namespace:** <a href="151824ED">MonoGame.Forms.NET.Controls</a>  
**Assembly:** MonoGame.Forms.NET (in MonoGame.Forms.NET.dll) Version: 3.2.0

**C#**
``` C#
public void RunFrames(
	int count
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a></dt><dd>The amount of frames you want to render.</dd></dl>

## See Also


#### Reference
<a href="79483536">GameControl Class</a>  
<a href="151824ED">MonoGame.Forms.NET.Controls Namespace</a>  
