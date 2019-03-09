# Globals
### 64 Bit Register
Each register can be directly accessed. Assignment and reading behave the same as on the host.
```lua
rflags, eflags,
rax, eax, ax, ah, al,
rbx, ebx, bx, bh, bl,
rcx, ecx, cx, ch, cl,
rdx, edx, dx, dh, dl,
rdi, edi, di, dil,
rsi, esi, si, sil,
rbp, ebp, bp, bpl,
rsp, esp, sp, spl,
rip, eip,
r8, r8d, r8w, r8b,
r9, r9d, r9w, r9b,
r10, r10d, r10w, r10b,
r11, r11d, r11w, r11b,
r12, r12d, r12w, r12b,
r13, r13d, r13w, r13b,
r14, r14d, r14w, r14b,
r15, r15d, r15w, r15b
```
### 32 Bit Register
Each register can be directly accessed. Assignment and reading behave the same as on the host.
```lua
eflags,
eax, ax, ah, al, 
ebx, bx, bh, bl, 
ecx, cx, ch, cl, 
edx, dx, dh, dl, 
edi, di, dil, 
esi, si, sil, 
ebp, bp, bpl, 
esp, sp, spl, 
eip 
```
# Functions
### read
Reads the register by register name.
```lua
-- @param registerName name of the register in lower case
-- @return integer value
registers.read(registerName)
```
### write
Writes the register by register name.
```lua
-- @param registerName name of the register in lower case
-- @param value new value
-- @return nothing
registers.write(registerName, value)
```
# NOTE
The contents of the registers will be read from the current active thread. You can use [debugger.switchThread](https://github.com/ZehMatt/x64dbgPlaytime/wiki/Debugger#switchthread) to read registers from different threads.