# GameControl Class
 

This class mainly creates the <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_GraphicsDevice">GraphicsDevice</a>, the <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a> and the game loop. It inherits from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>, which makes its childs available as a tool box control.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">System.Windows.Forms.Control</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">MonoGame.Forms.Controls.GraphicsDeviceControl</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MonoGame.Forms.Controls.GameControl<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MonoGame_Forms_Controls_UpdateWindow">MonoGame.Forms.Controls.UpdateWindow</a><br />
**Namespace:**&nbsp;<a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls</a><br />**Assembly:**&nbsp;MonoGame.Forms (in MonoGame.Forms.dll) Version: 1.6.5.1 (1.6.5.1)

## Syntax

**C#**<br />
``` C#
public abstract class GameControl : GraphicsDeviceControl
```

The GameControl type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GameControl__ctor">GameControl</a></td><td>
Initializes a new instance of the GameControl class</td></tr></table>&nbsp;
<a href="#gamecontrol-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_AlwaysEnableKeyboardInput">AlwaysEnableKeyboardInput</a></td><td>
If enabled the Keyboard input will work even if the current control has no focus (mouse cursor is outside of the control).
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_AutomaticInvalidation">AutomaticInvalidation</a></td><td>
"true" if you want the editor view automatically updates itself. Set this to "false" to update the editor view manually by calling "Invalidate()" on a custom control. 

## Remarks
This option is useful when you are using a MonoGame.Forms render control inside a NodeGraphEditor for example and you don't want to block the whole NodeGraph with the invalidations taking place here.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_GraphicsDevice">GraphicsDevice</a></td><td>
Get the GraphicsDevice.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_GraphicsProfile">GraphicsProfile</a></td><td>
Set the <a href="http://msdn2.microsoft.com/en-us/library/ff434167" target="_blank">GraphicsProfile</a> in the property grid during Design-Time (HiDef or Reach). You shouldn't change this during Run-Time!
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_IsMouseInsideControl">IsMouseInsideControl</a></td><td>
Returns true when the mouse cursor is inside the control.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_Services">Services</a></td><td>
Get the ServiceContainer.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a></td><td>
A swap chain used for rendering to a secondary GameWindow. Note: When working with different <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>, you need to set the current render target back to the <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a> as this is the real 'Back Buffer'. 'GraphicsDevice.SetRenderTarget(null)' will NOT work as you are doing usally in MonoGame. Instead use 'GraphicsDevice.SetRenderTarget(SwapChainRenderTarget)'. Otherwise you will see only a black control window. 

## Remarks
This is an extension and not part of stock XNA. It is currently implemented for Windows and DirectX only.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#gamecontrol-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GameControl_Draw">Draw</a></td><td>
Basic drawing logic.
 (Overrides <a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_Draw">GraphicsDeviceControl.Draw()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GameControl_Initialize">Initialize</a></td><td>
Basic initializing of the game control. It starts a <a href="http://msdn2.microsoft.com/en-us/library/ebf7z0sw" target="_blank">Stopwatch</a> and creates the mouse events.
 (Overrides <a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_Initialize">GraphicsDeviceControl.Initialize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_OnClientSizeChanged">OnClientSizeChanged</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseEnter">OnMouseEnter</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseLeave">OnMouseLeave</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseWheel">OnMouseWheel</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GameControl_Update">Update</a></td><td>
Basic update logic. You must implement this to your custom class, so you can write your own update logic for the game loop.</td></tr></table>&nbsp;
<a href="#gamecontrol-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseWheelDownwards">OnMouseWheelDownwards</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseWheelUpwards">OnMouseWheelUpwards</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_UpdateSwapChainRenderTarget">UpdateSwapChainRenderTarget</a></td><td>
Transfers the new <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a> to the editor service object after resizing a custom control. 

## Remarks
Make sure to subscribe to this event in your custom control to update your custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s according to the recent changes in the back buffer (BackBufferWidth and BackBufferHeight).
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#gamecontrol-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_MonoGame_Forms_Controls_GraphicsDeviceControl__graphicsDeviceService">_graphicsDeviceService</a></td><td>
Get the GraphicsDeviceService.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#gamecontrol-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls Namespace</a><br />