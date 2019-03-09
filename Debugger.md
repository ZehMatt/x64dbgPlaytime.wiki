# Functions
### stepIn
Signals the debugger to step in.
```lua
-- @param [waitForDebugger=true] if false then it will not wait for the debugger to pause.
-- @return boolean success
debugger.stepIn(waitForDebugger)
```
### stepOver
Signals the debugger to step over.
```lua
-- @param [waitForDebugger=true] if false then it will not wait for the debugger to pause.
-- @return boolean success
debugger.stepOver(waitForDebugger)
```
### run
Signals the debugger to resume the process.
```lua
-- @param [waitForDebugger=true] if false then it will not wait for the debugger to pause.
-- @return boolean success
debugger.run(waitForDebugger)
```
### wait
Waits for the debugger, will not return until the debugger paused.
```lua
-- @return boolean success
debugger.wait()
```
### isRunning
Returns if the debugger is currently running.
```lua
-- @return boolean
debugger.isRunning()
```
### switchThread
Switches the active thread to the specified thread.
```lua
-- @param threadId to switch to.
-- @return boolean
debugger.switchThread(threadId)
```