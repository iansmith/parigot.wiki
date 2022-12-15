
## System Calls 

It is worth a look at the file [`sys/atlanta.base/func.go`](https://github.com/iansmith/parigot/blob/master/sys/atlanta.base/func.go) because that file contains a good deal of the magic that makes **parigot** work.  This file is part of the execution for any collection of **parigot**
modules--services that have been compiled to WASM--and `func.go` is compiled into a _native binary_ called `runner` in the top-level `build` directory.

This program, `build/runner`, has three primary responsibilities:

* Initialize and configure the WASM virtual machine.  We use [wasmtime 3.0.1](https://github.com/bytecodealliance/wasmtime) right now.  There are a million configuration options for wasmtime, including support for some proposals that are not
yet accepted as part of the WASM standard.
* Validate that all the files (**parigot** modules) passed to the `build/runner` are valid WASM programs by loading and
"compiling" them.  This process uses some utility functions that are part of the wasmtime package. 
* Add some "special" functions, like this one called [`go.parigot.locate_`](https://github.com/iansmith/parigot/blob/master/sys/atlanta.base/func.go#L41).  By looking at that line, you can
see that the name that is visible inside WASM is `go.parigot.locate_` and that the _implementation_ of that function
is provided by **parigot** via [`rt.syscall.Locate`](https://github.com/iansmith/parigot/blob/master/sys/atlanta.base/syscallrw.go#L81).  

It is critical that you understand the distinction between "module code" which is a user service (or "program") that has
been compiled to WASM and the code that is part of parigot itself, which is _not_ in WASM.  From within any program
in "WASM world" the function `go.parigot.locate_` is visible but when it is called
the user program **stops** and control is transferred to [`rt.syscall.Locate`](https://github.com/iansmith/parigot/blob/master/sys/atlanta.base/syscallrw.go#L81)
which is part of the kernel.  This function
(and all the others you see being "wrapped" in the 
[func.go file](https://github.com/iansmith/parigot/blob/master/sys/atlanta.base/func.go)) are implemented in go and _must 
be compiled for the machine that is running the wasmtime virtual machine_.  So, if you rent an AMD64/Linux server from
Amazon AWS or Microsoft Azure, you'll need to make sure that you build everything that is part of parigot as a _normal, 
local_ binary for an X86 box running Linux.  

The code that is "user code" is what is compiled to WASM with whatever compiler or interpreter the user chooses to use.
Because we "inject" these extra functions like `go.parigot.locate_` into the universe of functions available to
the user program, but they are implementing special and hidden-from-user-code functionality, we call these functions 
system calls.

A couple of other notes about [func.go](https://github.com/iansmith/parigot/blob/master/sys/atlanta.base/func.go):
* All the functions that are suffixed with an underscore such `go.parigot.locate_` are what we call system calls.
These calls are generally not something that a user program would call directly because the generated code (via the
**parigot** plugin for `protoc`) wraps these calls in something that is more type-safe and easier to use for the user level
code.
* If you want to run interpreted code on **parigot** (and WASM more broadly), the simplest way is to compile _the interpreter as well as the user services_ to WASM.  This is the approach used by [pyodide](https://pyodide.org/en/stable/).  
Another approach is the [WASI](https://github.com/singlestore-labs/python-wasi) approach, which runs each request as
a separate instantiation of a python program&mdash;an approach that doesn't seem as conducive to building micro 
services, since the program starts and runs to completion on each incoming request.

## Mixed Mode Programs

We can now define a "mixed mode program" as a program which contains some code that is compiled to WASM and some that
is compiled to the native machine.  The program `build/runner` discussed above is an example of this situation, although
it will load any WASM program you give it and supply the go-based system calls.

A more direct situation of a mixed mode program is something like the log service. This service is a "normal" service
that is compiled to WASM and accepts RPC requests based on [its .proto file](https://github.com/iansmith/parigot/blob/master/api/atlanta.base/proto/log/log.proto).  This would seem normal if the
log service perhaps printed the log messages to the terminal?  However, that's not what it does, it creates a window
on your local workstation... which can't possibly be accessed from WASM!  So the log viewer is partly implemented in
_go compiled for the local machine for the window system code_ and partly implemented in WASM.  
The WASM portion being the "normal **parigot** service" interface.

So how does the program get data it receives through its `Log()` method into a window that is on your local screen? 
Exactly the same way as we implemented system calls!  There is a special go function exposed from the "local binary"
portion of the mixed mode program that takes in the data received by the log service and then puts it in a window on
your local screen.

### Caveats
At the moment, adding a new function that is exposed to WASM code requires modifying the `func.go` file described
above.  A far better version would be one where you write some specification of what you need exposed to the WASM
world and some `make` task then reads all these specifications and generates the wrappers for `func.go`.  However, for
now you have to do this work by hand.





