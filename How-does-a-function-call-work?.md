This content was current as of Dec 12, 2022.

The function call, in particular the RPC call to another service, is the basic primitive of **parigot**.  This document
is going to explain how a function call works at different levels of granularity, with the more complex and complete
versions coming after simplified versions.

```mermaid
sequenceDiagram
    participant your_program
    participant other_program
    your_program->>other_program: request made, name of desired function and parameters passed
    other_program->>your_program: request handled, result computed, and return value passed back to caller
```

Since **parigot** usually talks in terms of services, let's improve the diagram like this:
```mermaid
sequenceDiagram
    participant your_service
    participant other_service
    your_service->>other_service: request made, name of desired function and parameters passed
    other_service->>your_service: request handled, result computed, and return value passed back to calling service
```

As you probably guessed, the reality of what is going on is more complex than this.  Let's add in the third player
in this activity, the **parigot** kernel.  The kernel is going to mediate the interaction with the other service on
your behalf.  It needs to do this for a number of reasons, but a simple one is that the **parigot** kernel knows
if the "other" (often called "remote") service is in the same address space or not.  Your service cannot, at the
present time, access this information and that is by design to prevent creating dependencies on the deployment structure
being some particular arrangement.

Here is an improved version of the previous diagram:

```mermaid
%%{init: { "sequence": { "wrap": true} }}%%
sequenceDiagram
    participant your_service
    participant parigot_kernel
    participant other_service
    your_service->>parigot_kernel: request to Locate() called in the kernel to find the other_service
    parigot_kernel->>your_service: returns an implementation of api defined in other_service.proto
    your_service->>parigot_kernel: request made, with function name and parameters passed to Dispatch() method of the kernel
    parigot_kernel->>other_service: true function called with parameters supplied by original caller
    other_service->>parigot_kernel: return value is passed to ReturnValueEncode() and then to ReturnValue() in the kernel
    parigot_kernel->>your_service: return values are sent back to the calling service as if they were created by `Dispatch()`
```

A few things in this diagram need further explanation.  First, the call to `Locate()`, a kernel api, is either going
to return an error or an implementation (created by generated code) of the api found _other_service.proto_.  All services
are defined by protobuf files such as this.

Once the other service has been located, your service will name the function and give the parameters to `Dispatch()` in
the most obvious way, by "calling" the function.  For a function named `Foo` with a parameter of type `*FooRequest` you would call `Dispatch()` by doing this:
```go
 otherSvc, _:=lib.LocateOtherService()
 result, _:=otherSvc.Foo(&FooRequest{...})
```

The result returned in this snippet would normally be of type `*FooResponse`.  You should note that the call to Dispatch
is hidden by the code generator that creates the `lib.LocateOtherService()` function.  Similarly, the fact that the kernel
is using the `ReturnValue()` method to get the result from the other service is hidden from you in a relatively convenient
way.  In normal operation of just writing a program, you can ignore all the details in this document just think of
the object returned from `LocateBlahBlah()` as if it *is* this implementation of BlahBlah service.

We've been a bit sloppy with the way we described the kernel interactions.  Lets zoom in on the `Dispatch` call because
all the kernel interactions work the same way:
```mermaid
%%{init: { "sequence": { "wrap": true} }}%%
sequenceDiagram
    participant your_service
    participant generated_code
    participant client_side_library
    participant parigot_kernel
    your_service->>generated_code: request made on generated code in the convenient form of a simple function call
    generated_code->>client_side_library: request made by the generated code to the generic version of a call, one that is not specific to any particular type(s)
    client_side_library->>parigot_kernel: client_side prepares all the parameters so they can be used in the system call Dispatch(), client_side_library blocks waiting for result
    parigot_kernel->>client_side_library: the kernel hands the encoded parameters back the client side library which decodes them
    client_side_library->>generated_code: client side library sends the generic (not type specific) results back to the generated code
    generated_code->>your_service: the generated code unpacks the generic results and returns the values as if it was the implementation of the function
```

There are some details that are worth putting in at this point.  The three "left hand" boxes in that diagram are not
language-specific.  If you write a program in Python, you'll need a code generator that can produce the necessary glue
as explained above.  Similarly, you'll need a client side library that is implemented in Python to actually create the
"bundle" that is sent to the kernel.

Keep in mind that the three layers that are mentioned above as being Python would actually be Python compiled down to WASM 
code.  So, its possible to use the kernel with any language that can be compiled to WASM if you are ok writing the code
generator and the client side library for that language.

## System Calls
A system call, from the point of a view of a user program in WASM is just a way to access the kernel's features.  From the
kernel's view it has two purposes: First, to carefully check provided parameters and return an error if the parameters
are not acceptable, thus protecting the kernel from rogue user level code.  Second, to provide _any_ programming language
(see above) with the same set of kernel features.  

If you are wondering, yes, the kernel has a "trap" mechanism a la system calls on a "normal" operating system.  User level
code simply **stops** executing when the trap occurs and is blocked until the kernel finishes its work. User level code
can neither see nor change the kernel's code.

Finally, to make it possible (fingers crossed) to call the kernel from multiple programming languages we had to define the
kernel interface in a way that hopefully any programming language can work with.  The client side library passes a single
pointer (pointer into the WASM memory space) to a "bundle" of values.  This bundle is a sequence of 64 bit integers of a
known number; depending on the kernel system call accessed, different numbers of parameters are needed.  Some of these 
parameters may actually be pointers to memory inside the WASM program. Pointers are how return values work.  The client
side library allocates space on the heap (or whatever it wants, as long as its memory) and this pointer to where to put
the result is passed in the bundle to the kernel.  This approach is much more convenient than having the kernel try to
allocate space in the client's memory, because the kernel has no idea what type of memory allocator, garbage collector,
or anything else is running in the client's memory.

The fact that the kernel is implemented in go should make exactly as much difference as the fact that the linux kernel
is implemented in C: none.