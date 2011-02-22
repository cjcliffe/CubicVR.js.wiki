# CubicVR.Timer

The Timer class provides basic timing and seeking functions. A Timer is provided by the CubicVR.[[MainLoop]] loop function callback.  

## Constructor:
<br>
### _Timer()_
<br>
## Methods:
<br>
### _start()_
**Purpose**:  
Start the timer and initialize time to 0.  
**Returns**:  
none  
<br><br>
### _update()_
**Purpose**:  
Update the timer for the current frame and step the timer.  This will be called automaticaly by [[MainLoop]].  
**Returns**:  
none  
<br><br>
### _stop()_
**Purpose**:  
Stop the timer and mark the *end_time* property.  
**Returns**:  
none  
<br><br>
### _reset()_
**Purpose**:  
Start the timer and reset time to 0.  
**Returns**:  
none  
<br><br>
### _lockFramerate( f_rate )_
**Purpose**:  
Force time intervals to *f_rate* frames per second regardless of actual time.  
**Returns**:  
none  
<br><br>
### _unlock()_
**Purpose**:  
Disable any calls to lockFramerate(..).  
**Returns**:  
none  
<br><br>
### _locked()_
**Purpose**:  
Checks if the timer is locked or not.  
**Returns**:  
TRUE if framerate is locked, FALSE if not.  
<br><br>
### _getMilliseconds()_
**Purpose**:  
Get the current time in Milliseconds.  
**Returns**:  
Time in Milliseconds  
<br><br>
### _getSeconds()_
**Purpose**:  
Get the current time in Seconds.  
**Returns**:  
Time in Seconds  
<br><br>
### _setMilliseconds( milliseconds )_
**Purpose**:  
Set the current time in Milliseconds.  
**Parameters**:  
*milliseconds* - Millseconds to set the time to.
**Returns**:  
none  
<br><br>
### _setSeconds( seconds )_
**Purpose**:  
Set the current time in Seconds.  
**Parameters**:  
*seconds* - Seconds to set the time to.
**Returns**:  
none  
<br><br>
### _getLastUpdateSeconds()_
**Purpose**:  
Return the time interval between this update and last in Seconds.  
**Returns**:  
Time interval betwen update() in Seconds  
<br><br>
### _getLastUpdateMilliseconds()_
**Purpose**:  
Return the time interval between this update and last in Milliseconds.  
**Returns**:  
Time interval betwen update() in Milliseconds  
<br><br>
### _getTotalMilliseconds()_
**Purpose**:  
Get the total time (excluding pauses and time shifts).  
**Returns**:  
Total time in Milliseconds  
<br><br>
### _getTotalSeconds()_
**Purpose**:  
Get the total time (excluding pauses and time shifts).  
**Returns**:  
Total time in Seconds  
<br><br>
### _getNumUpdates()_
**Purpose**:  
Get the total number of calls to update().  
**Returns**:  
Total number of calls to update()  
<br><br>
### _setPaused( paused )_
**Purpose**:  
Set the paused state of the timer. While paused the timer will continue to run but maintain the current time.  
**Parameters**:  
*paused* - true or false to paus or unpause respectively.
**Returns**:  
none  
<br><br>
### _getPaused()_
**Purpose**:  
Return the paused state of the timer.  
**Returns**:  
true if paused, false if not.  
<br><br>




