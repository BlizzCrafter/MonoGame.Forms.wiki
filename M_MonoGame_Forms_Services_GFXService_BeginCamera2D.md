# GFXService.BeginCamera2D Method 
 

Use 'BeginCamera2D' as a replacement of <a href="http://msdn2.microsoft.com/en-us/library/bb199034" target="_blank">SpriteBatch</a>.Begin(<a href="http://msdn2.microsoft.com/en-us/library/bb199041" target="_blank">SpriteSortMode</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff433713" target="_blank">BlendState</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb198797" target="_blank">SamplerState</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff433921" target="_blank">DepthStencilState</a>, <a href="http://msdn2.microsoft.com/en-us/library/ff434386" target="_blank">RasterizerState</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb196527" target="_blank">Effect</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb197911" target="_blank">Matrix</a>?). 

## Remarks
Automatically uses the <a href="http://msdn2.microsoft.com/en-us/library/bb197911" target="_blank">Matrix</a> of the Camera2D component!

**Namespace:**&nbsp;<a href="N_MonoGame_Forms_Services">MonoGame.Forms.Services</a><br />**Assembly:**&nbsp;MonoGame.Forms (in MonoGame.Forms.dll) Version: 1.6.5.1 (1.6.5.1)

## Syntax

**C#**<br />
``` C#
public void BeginCamera2D(
	SpriteSortMode sortMode = SpriteSortMode.Deferred,
	BlendState blendState = null,
	SamplerState samplerState = null,
	DepthStencilState depthStencilState = null,
	RasterizerState rasterizerState = null,
	Effect effect = null
)
```


#### Parameters
&nbsp;<dl><dt>sortMode (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb199041" target="_blank">SpriteSortMode</a><br />Defines sprite sort rendering options.</dd><dt>blendState (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ff433713" target="_blank">BlendState</a><br />The blend state.</dd><dt>samplerState (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb198797" target="_blank">SamplerState</a><br />The sampler state.</dd><dt>depthStencilState (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ff433921" target="_blank">DepthStencilState</a><br />The depth stencil state.</dd><dt>rasterizerState (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ff434386" target="_blank">RasterizerState</a><br />The rasterizer state.</dd><dt>effect (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb196527" target="_blank">Effect</a><br />The effect.</dd></dl>

## See Also


#### Reference
<a href="T_MonoGame_Forms_Services_GFXService">GFXService Class</a><br /><a href="N_MonoGame_Forms_Services">MonoGame.Forms.Services Namespace</a><br />