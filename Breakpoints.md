# Functions
### add
Creates a software breakpoint at the specified address.
```lua
-- @param address virtual address as integer
-- @return boolean success
bps.add(address)
```
### remove
Removes a software breakpoint at the specified address.
```lua
-- @param address virtual address as integer
-- @return boolean success
bps.remove(address)
```
### disable
Disables a software breakpoint at the specified address.
```lua
-- @param address virtual address as integer
-- @return boolean success
bps.disable(address)
```