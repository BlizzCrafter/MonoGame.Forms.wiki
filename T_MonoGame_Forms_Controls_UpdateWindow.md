# UpdateWindow Class
 

Inherit from this class in your custom class to create a draw control with a game loop, which is selectable from the ToolBox during design time. It provides a game loop and a place to draw. 

## Remarks
This game loop control is useful as a window, which needs a classical game loop for complex <a href="http://msdn2.microsoft.com/en-us/library/bb197031" target="_blank">GameTime</a> based mechanics.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/36cd312w" target="_blank">System.Windows.Forms.Control</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">MonoGame.Forms.Controls.GraphicsDeviceControl</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MonoGame_Forms_Controls_GameControl">MonoGame.Forms.Controls.GameControl</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MonoGame.Forms.Controls.UpdateWindow<br />
**Namespace:**&nbsp;<a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls</a><br />**Assembly:**&nbsp;MonoGame.Forms (in MonoGame.Forms.dll) Version: 1.6.5.1 (1.6.5.1)

## Syntax

**C#**<br />
``` C#
public abstract class UpdateWindow : GameControl
```

The UpdateWindow type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_UpdateWindow__ctor">UpdateWindow</a></td><td>
Initializes a new instance of the UpdateWindow class</td></tr></table>&nbsp;
<a href="#updatewindow-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_AlwaysEnableKeyboardInput">AlwaysEnableKeyboardInput</a></td><td>
If enabled the Keyboard input will work even if the current control has no focus (mouse cursor is outside of the control).
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_AutomaticInvalidation">AutomaticInvalidation</a></td><td>
"true" if you want the editor view automatically updates itself. Set this to "false" to update the editor view manually by calling "Invalidate()" on a custom control. 

## Remarks
This option is useful when you are using a MonoGame.Forms render control inside a NodeGraphEditor for example and you don't want to block the whole NodeGraph with the invalidations taking place here.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_UpdateWindow_Editor">Editor</a></td><td>
The <a href="T_MonoGame_Forms_Services_UpdateService">UpdateService</a> of the UpdateWindow draws and updates the actual content of the update control.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_GraphicsDevice">GraphicsDevice</a></td><td>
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
<a href="#updatewindow-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_UpdateWindow_Dispose">Dispose</a></td><td>
Disposes the contents of the attached Editor.
 (Overrides GraphicsDeviceControl.Dispose(Boolean).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_UpdateWindow_Draw">Draw</a></td><td>
Basic drawing.
 (Overrides <a href="M_MonoGame_Forms_Controls_GameControl_Draw">GameControl.Draw()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_UpdateWindow_Initialize">Initialize</a></td><td>
Basic initializing.
 (Overrides <a href="M_MonoGame_Forms_Controls_GameControl_Initialize">GameControl.Initialize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_UpdateWindow_OnClientSizeChanged">OnClientSizeChanged</a></td><td>
Updates the camera position according to the changed <a href="http://msdn2.microsoft.com/en-us/library/k413bhbc" target="_blank">ClientSize</a>.
 (Overrides <a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_OnClientSizeChanged">GraphicsDeviceControl.OnClientSizeChanged(EventArgs)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseEnter">OnMouseEnter</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseLeave">OnMouseLeave</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseWheel">OnMouseWheel</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_UpdateWindow_OnVisibleChanged">OnVisibleChanged</a></td><td>
In case the ClientSize was changed before activating the window, the cam position gets updated according to this changes.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/fc9696e4" target="_blank">Control.OnVisibleChanged(EventArgs)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MonoGame_Forms_Controls_UpdateWindow_Update">Update</a></td><td>
Basic updating. It uses a real game loop, represented by <a href="http://msdn2.microsoft.com/en-us/library/bb197031" target="_blank">GameTime</a>.
 (Overrides <a href="M_MonoGame_Forms_Controls_GameControl_Update">GameControl.Update(GameTime)</a>.)</td></tr></table>&nbsp;
<a href="#updatewindow-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseWheelDownwards">OnMouseWheelDownwards</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_OnMouseWheelUpwards">OnMouseWheelUpwards</a></td><td> (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td><a href="E_MonoGame_Forms_Controls_GraphicsDeviceControl_UpdateSwapChainRenderTarget">UpdateSwapChainRenderTarget</a></td><td>
Transfers the new <a href="P_MonoGame_Forms_Controls_GraphicsDeviceControl_SwapChainRenderTarget">SwapChainRenderTarget</a> to the editor service object after resizing a custom control. 

## Remarks
Make sure to subscribe to this event in your custom control to update your custom <a href="http://msdn2.microsoft.com/en-us/library/bb198676" target="_blank">RenderTarget2D</a>'s according to the recent changes in the back buffer (BackBufferWidth and BackBufferHeight).
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#updatewindow-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_MonoGame_Forms_Controls_GraphicsDeviceControl__graphicsDeviceService">_graphicsDeviceService</a></td><td>
Get the GraphicsDeviceService.
 (Inherited from <a href="T_MonoGame_Forms_Controls_GraphicsDeviceControl">GraphicsDeviceControl</a>.)</td></tr></table>&nbsp;
<a href="#updatewindow-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MonoGame_Forms_Controls">MonoGame.Forms.Controls Namespace</a><br />