# CubicVR.MainLoop

The MainLoop provides a simple way to wrap your main drawing loop.  It also provides a CubicVR.[[Timer]] as well as the WebGL Context as two parameters to your callback respectively.  MainLoop will use the window.*requestAnimationFrame() methods to manage framerate where available and fallback to setInterval() otherwise.  

## Constructor:
<br>
### _MainLoop( loopCallback, doClear )_
**Parameters**:  
*loopCallback* - Your main draw loop function, it will recieve the parameters _loopCallback( timer, gl )_ for a CubicVR.[[Timer]] and the WebGL Context.  
*doClear* (optional) - Whether or not to call gl.clear( DEPTH_BUFFER | COLOR_BUFFER ) before each frame, default: ` true `.  
**Returns**:  
if called with ` new MainLoop(..) ` will return a MainLoop instance, none if used as singleton.  
**Typical Usage**:  

    var myloop = new CubicVR.MainLoop(function (timer,gl) {  
      // ...  
    });  

or  

    CubicVR.MainLoop(function (timer,gl) {  
      // ...  
    });  

<br><br>
## Methods:
<br>

### _setPaused( state )_
**Purpose**:  
Set the timer to paused or unpaused state.  
**Parameters**:  
*state* - true to pause, false to unpause.  
**Returns**:  
none.  
<br><br>


### _getPaused()_
**Purpose**:  
Get the timer to paused state.  
**Returns**:  
true if paused, false if not.  
<br><br>


### _setTimerSeconds( timerSeconds )_
**Purpose**:  
Set the timer to a specific time, in Seconds.  
**Parameters**:  
*timerSeconds* - The new time in Seconds.  
**Returns**:  
none.  
<br><br>


### _getTimerSeconds()_
**Purpose**:  
Get the current time position from the timer in Seconds.  
**Returns**:  
Timer posision in Seconds.  
<br><br>


### _resetTimer()_
**Purpose**:  
Reset the timer to 0.  
**Returns**:  
none.  
<br><br>

