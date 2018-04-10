# MonoGame.Forms.Controls Namespace
 

One of the core elements of MonoGame.Forms. These elements are making it possible to create tool box items and use them in the designer to create the actual render views.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MonoGame_Forms_Controls_DrawWindow">DrawWindow</a></td><td>
Inherit from this class in your custom class to create a draw control, which is selectable from the ToolBox during design time. It provides 'NO' game loop, but it's updated through invalidation (<a href="http://msdn2.microsoft.com/en-us/library/598t492a" target="_blank">Invalidate()</a>). 

## Remarks
This draw control is useful as a simple window, which doesn't need a classical game loop like a preview window for textures.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MonoGame_Forms_Controls_GameControl">GameControl</a></td><td>
This class mainly creates the <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_GraphicsDevice">GraphicsDevice</a>, the <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a> and the game loop. It inherits from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>, which makes its childs available as a tool box control.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a></td><td>
This class mainly creates the <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_GraphicsDevice">GraphicsDevice</a> and the <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a>. It inherits from <a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">Control</a>, which makes its childs available as a tool box control.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_MonoGame_Forms_Controls_UpdateWindow">UpdateWindow</a></td><td>
Inherit from this class in your custom class to create a draw control with a game loop, which is selectable from the ToolBox during design time. It provides a game loop and a place to draw. 

## Remarks
This game loop control is useful as a window, which needs a classical game loop for complex <a href="http://msdn2.microsoft.com/en-us/library/bb197031" target="_blank">GameTime</a> based mechanics.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl_MouseWheelDownwardsEvent">GraphicsDeviceControl.MouseWheelDownwardsEvent</a></td><td /></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl_MouseWheelUpwardsEvent">GraphicsDeviceControl.MouseWheelUpwardsEvent</a></td><td /></tr></table>&nbsp;
